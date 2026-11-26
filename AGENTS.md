# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, Cursor, Copilot, etc.) when working with code in this repository.

## Project Overview

Home Assistant app (formerly "add-on") that displays the HA dashboard in an iframe and switches to a photo slideshow with clock overlay after user inactivity. When a configured media player is playing music, the screensaver switches to a "now playing" view with album art, track info, and playback/volume controls. Backend is a single-file Flask app (`ha-screensaver/app.py`), frontend is a single ES6 class (`ha-screensaver/static/app.js`). No build step, no bundler, no framework.

## Development Commands

```bash
cd ha-screensaver
./test_local.sh          # writes a test config.json, installs deps, runs the server
# or: pip3 install -r requirements.txt && python3 app.py   → http://localhost:8080
```

Open `http://localhost:8080/?demo` to exercise the UI without Home Assistant: the
frontend switches to `/api/demo/*` (mock config, weather, media; placeholder photo).
`?demo&night=1` forces the night window open.

Run `python -m unittest discover -s tests -v` for backend regression checks.
`node tests/browser.cjs` runs silent demo-mode browser checks with Playwright
against a local server at port 18080 (`SCREENSAVER_TEST_URL` overrides it).
`CHROMIUM_EXECUTABLE` selects an installed Chromium. There is no formatter or linter.

## Releasing

The production install on the user's HA Green is app `34eab35b_ha-screensaver`, installed
from this GitHub repo — not a local copy. To ship: bump `version` in
`ha-screensaver/config.yaml`, add a `ha-screensaver/CHANGELOG.md` entry, merge to
`master`, then update the app in HA (Settings → Apps). For a throwaway test build, scp
the app folder to `/local_apps/` in the Terminal & SSH app (formerly `/addons/`); it
shows up as a separate local app that can be rebuilt in place.

Production options reference HA entities (`weather_entity: weather.forecast_home`,
`media_player_entity: media_player.stue_receiver`, `media_player_sources: Spotify`) —
update them if those entities are renamed.

## Architecture

### Doorbell camera override

`doorbell_entity` names an `input_datetime` helper stamped by the HA doorbell
automation. `/api/doorbell` reads its numeric timestamp through Supervisor and
returns a normalized ring ID, absolute expiry, and server clock. Polling starts
before photo scanning and runs in every UI mode. A separate camera iframe above
the main screen preserves its location; dismiss/expiry unloads the stream and
recomputes the prior mode. A monotonic frontend deadline handles tablet clock
skew; unchanged polls never renew a ring. Session storage preserves dismissal.
Demo mode has a silent camera preview at `?demo&doorbell=1`.

The screensaver only reads the ring helper. Chimes and phone notifications belong
to HA automations; test camera switching with demo mode or a standalone helper
update to avoid ringing the bell.

### Data flow: Config

1. The HA app Configuration tab writes options per `config.yaml` schema
2. `run.sh` reads them via `bashio::config`, writes `/app/config.json`
3. `app.py` reads `/app/config.json` on each API request (falls back to `./config.json` for local dev)
4. Frontend fetches `/api/config` on page load

### Data flow: Photos

1. `run.sh` maps `photos_source` option → filesystem path (`/media`, `/share`, or `/app/photos`)
2. `/api/photos` scans that directory (non-recursive, single level only), extracts EXIF via Pillow
3. GPS coordinates are reverse-geocoded via Nominatim (rate-limited 1 req/sec, cached to `/app/geocache.json`)
4. Frontend receives `[{url, exif: {date, location}, motion_url?}]`, creates DOM slides, picks random order

### Data flow: HEIC/HEIF

No browser renders HEIC, so `/photos/<name>.heic` decodes to JPEG via `heif-convert`
(`libheif-tools`) and serves the cached result. The scan deliberately does **not**
decode — it calls `heif_jpeg(decode=False)` and only reads EXIF from an already-decoded
copy, so a folder of iPhone photos doesn't hold the loading screen open for minutes.
The consequence is that a HEIC photo's date and location appear from the *second*
scan onwards. `heif-convert` preserves the EXIF block, so the decoded JPEG is what
`extract_exif` is pointed at. A HEIF file with a motion clip appended has to be
trimmed to its still before decoding, or libheif rejects the whole file.

### Data flow: Motion photos

Two formats, both handled in `app.py`:
- **Sidecar** (iOS Live Photo): `IMG_0001.HEIC` next to `IMG_0001.MOV`, matched by stem
- **Embedded** (Android Motion Photo): an MP4 appended to the still, located from
  Google's XMP marker (`MicroVideoOffset` / `Container:Directory`) or by finding the
  appended `ftyp` box and walking the box chain to EOF

The scan only records *whether* a photo has motion; `/api/motion/<name>` does the work
on first request and caches the result. Clips are usually HEVC, which most non-Apple
browsers refuse, so ffmpeg re-encodes those to H.264 (H.264 sources are remuxed with
`-c:v copy`). Embedded-clip detection reads the file, so results are cached per file
version in `/app/motioncache.json`; the cheap gates are a JPEG's `FFD9` end marker and
a HEIF's box chain, both of which rule out an appended clip without reading the file.

Derived files live in `/app/cache` under content-hash names, capped by
`CACHE_MAX_BYTES` with the oldest evicted first. Nothing is ever written back into the
user's photo folder.

### Data flow: Weather

`/api/weather` proxies to HA Supervisor API using `SUPERVISOR_TOKEN` env var. Polled every 60 seconds while screensaver is active. Only available when running as an HA app.

### Data flow: Media Player

`/api/media` proxies the configured `media_player` entity state from HA. Returns track title, artist, album, album art URL, volume level, and playback state. Polled every 10 seconds while screensaver is active. Album art from HA's internal proxy is served through `/api/media/image` which handles Supervisor auth. Control endpoints (`/api/media/play_pause`, `/api/media/next`, `/api/media/previous`, `/api/media/volume`) call HA's `media_player` service API.

### Startup sequence

`init()` shows the `#loading` overlay (present in `index.html` so it paints before JS runs) and walks through: load config → set the iframe `src` → scan photos → wait for the iframe → hide the overlay. The iframe `src` is set *before* the photo scan deliberately: `/api/photos` reverse-geocodes new GPS coordinates at 1 request/sec, so a first run can take minutes and the dashboard should not wait on it. Every exit path hides the overlay (`try/finally`) — never leave it up, it covers the whole screen at `z-index: 2000`.

### Frontend state machine

`ScreensaverApp` has four modes:
- **Dashboard mode**: HA iframe visible, idle timer counting down
- **Photo slideshow mode**: Random photo slides with clock, photo info (top-left), and weather (top-right) overlays. Tap anywhere to exit, tap left 10% to go back one photo.
- **Now playing mode**: Activated when the configured media player is playing/paused. Shows album art (blurred background + centered sharp art), track info, transport controls (top center: ⏮ ⏯ ⏭), and volume slider (bottom, 90% width). Photo slideshow pauses; resumes when playback stops.
- **Night mode**: Active inside the configured night window (`night_mode_start`/`night_mode_end`, 21:00-05:00 by default). Everything except the clock is hidden via the `night` class on `#slideshow`, and the clock renders greyscale at `night_mode_brightness` percent opacity. Overrides now playing mode. Requires no photos, so the screensaver still starts with an empty photo folder.

**Motion playback** is not a mode: a photo with a `motion_url` plays its clip over the
still each time it becomes the active slide, then cross-fades back. The `<video>` is
built in `playMotion()` and destroyed in `removeMotion()` so a display left running for
weeks never holds more than one decoder. Night mode, now playing mode, and leaving the
screensaver all call `stopMotion()`. Like motion playback, the **doorbell camera override**
(above) is an overlay that sits on top of all four modes rather than a fifth mode.

Night mode is evaluated in the clock tick, so crossing either boundary switches modes in place while the screensaver runs. `setNightMode()` is the single entry point and no-ops when the state is unchanged. `isNightTime()` handles windows that wrap past midnight; a zero-length window (start == end) disables it. Weather and media polling short-circuit on `isNightActive`.

Clock text color adapts to image brightness by sampling the bottom-center region via canvas. In media mode, clock is forced to white (blurred background is always dark).

### Iframe memory management

The HA frontend leaks memory when left open for extended periods (a known community issue). The screensaver reloads the iframe hourly while active, using a timestamp-based check in the clock tick. The timer is not reset when exiting/re-entering the screensaver — it tracks wall-clock time since the last refresh.

## Key Constraints

- **Single-file architecture is intentional** — don't split `app.py` or `app.js` into modules
- **No recursive directory scanning** — photos are only read from the top level of the configured folder
- **Don't validate config in app.py** — HA's `config.yaml` schema handles validation
- **Nominatim rate limit** — 1 request/sec max; the geocode cache (`geocache.json`) is critical
- **`send_from_directory` for photo serving** — never replace this, it prevents path traversal
- **Photo list is not cached** — `/api/photos` rescans on every request so new photos appear immediately
- **Gunicorn in production** — `run.sh` starts Gunicorn (2 workers, 4 threads); `app.py` `__main__` is for local dev only
- **`/api/media/image` only proxies media-player/image endpoints and refuses redirects** — its Supervisor token must never reach arbitrary HA APIs or another host
- **Media controls require same-origin JSON POSTs** — don't re-enable wildcard CORS or let demo controls call real HA services
- **Asset URLs must stay ingress-relative and percent-encoded** — absolute `/photos` and `/api` paths escape the ingress prefix
- **Conversion locks and geocoding limits span all Gunicorn workers** — per-process globals cannot enforce them; never prune scratch files or unlink live lock inodes
- **`resolve_photo` guards the paths `send_from_directory` can't** — HEIC decoding and motion clips need the source path before serving, so they go through `safe_join` plus an extension whitelist; the response itself is still served with `send_from_directory` from the cache directory
- **Photo scanning must stay cheap** — the scan runs behind the loading overlay on every page load, so anything that reads whole files (HEIC decoding, embedded-clip detection) is either deferred to the serving path or cached to disk
- **External decoders are optional at runtime** — missing `heif-convert` skips HEIC files, missing `ffmpeg` serves clips untranscoded; neither should break the scan

## Adding a Configuration Option

Must be updated in 5 places:
1. `config.yaml` — add to both `options` (default) and `schema` (validation)
2. `run.sh` — validated options are serialized from `/data/options.json`; add logging there only if useful
3. `app.py` — add to `DEFAULT_CONFIG` dict, use via `load_config()`
4. `app.js` — access from `this.config`
5. Docs — an `### Option:` section in `ha-screensaver/README.md`, the config block in the root `README.md`, and the CHANGELOG
