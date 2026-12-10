# Exhibition Audio Player

Static, responsive audio player (plain HTML/CSS/JS, no build step, no dependencies).
Flow: a visitor scans a QR code → lands on this page → audio player on the smartphone.

## Files

- `index.html` – page structure
- `style.css` – styling (mobile-first, dark gallery look, touch-optimized)
- `app.js` – logic and `CONFIG` (audio, cover, title, artist) – at the very top of the file
- `analytics.php` – optional analytics endpoint for play-button clicks and listening time (PHP)
- `assets/audio.wav` – demo audio (placeholder, please replace!)
- `assets/cover.svg` – demo cover (placeholder, please replace!)
- `loudness-lab.html` – standalone interactive lab page for teaching loudness (LUFS), designed for user-supplied examples (no dependencies, all analysis runs locally in the browser per ITU-R BS.1770), with a DE/EN language switch (persisted in localStorage): (1) A/B upload of a dynamic vs. compressed mix with sample/true peak and integrated LUFS, plus optional loudness normalization of B to A, (2) equal-loudness sine tones, (3) upload any mix and analyze loudness over time (momentary 400 ms, short-term 3 s, integrated, LRA per EBU Tech 3342, sample-peak envelope) with a live meter and graph, (4) compression demo on your own file: slider re-renders compressed vs. original (LUFS up, LRA down at equal sample peak), (5) upload a video: playback in a video window with the audio track analyzed and visualized over time, (6) target values (EBU R128, ATSC, Netflix, streaming, podcast) and a normalizer calculator. Every play button toggles play/stop. Optional fixed example files via `CONFIG` at the top of the script (`dynSrc`, `compSrc`, `mixSrc`, `videoSrc`)
- `analytics-logs/` – log directory for analytics (must be writable by the web server)

## Customize

In `app.js` at the very top:

```js
const CONFIG = {
  audioSrc: 'assets/my-audio.mp3',
  coverSrc: 'assets/cover.jpg',
  title: 'Title of the work',
  artist: 'Artist name',
  analyticsEndpoint: 'analytics.php', // '' disables analytics
  credits: ['Line 1', 'Line 2', 'Line 3'], // leave empty: []
};
```

- Copy the audio file (mp3/ogg/wav) into `assets/` and set `CONFIG.audioSrc`.
- Copy the cover image (jpg/png/svg) into `assets/` and set `CONFIG.coverSrc`.
  The cover is automatically cropped to a square (`aspect-ratio: 1/1` + `object-fit: cover`).

## Test locally

```bash
cd audioplayer
python3 -m http.server 8000
# Browser: http://localhost:8000
```

## Deploy + QR code

1. Deploy the folder to any static host (e.g. GitHub Pages, Netlify, your own webspace). HTTPS is recommended. If the server supports PHP, upload `analytics.php` as well (see below).
2. Enter the public URL (e.g. `https://exhibition.example.org/audioplayer/`) into any QR-code generator, download the image and print/place it.

## Features

- Play/Pause button (icon toggles), stop button (pause + back to 0:00)
- Volume slider starts at 100% on first visit; the chosen volume is stored locally; subtle design (thin gray track, small thumb, dimmed icon); runs through a GainNode of the Web Audio API so it also works on iOS, where `audio.volume` is ignored
- Progress bar with seek and time display (gain ducking suppresses the click/pop when seeking)
- Animated waveform during playback (Web Audio API, `AnalyserNode`)
- Square cover, mobile-optimized (safe-area top/bottom, large touch targets, works from ~320 px width; centered via `margin: auto` so nothing is clipped at the top on short viewports)
- Optional credits block at the bottom of the card (one line per entry in `CONFIG.credits`; an empty array hides the block)

## Click analytics (play button)

The player reports events via `navigator.sendBeacon` (POST) to `analytics.php` in the same folder as the page. Events are appended to `analytics-logs/events.csv`.

- Events: `play_click` (every click on play/pause, with `action=play|pause`), `play_started` (actual playback start) and `listening_time` (listening duration in `duration_ms` — accumulated and flushed every 30 s during playback as well as on track end, tab switch or page close via `sendBeacon`; if playback continues in the background, e.g. after screen lock, it keeps counting)
- Open the stats in the browser: `analytics.php?stats=1` (total, per event, total/average listening time, events per day)
- `analytics-logs/` must be writable by the web server (e.g. `chmod 777 analytics-logs`); it is created automatically if possible
- Can be disabled in `app.js` (`CONFIG.analyticsEndpoint: ''`); if the endpoint fails, nothing happens — the player keeps working
- Anonymous: no cookies, no IP, no personal data — only timestamp, event, action, page path
- Optionally set `$STATS_KEY` at the top of `analytics.php` and only view the stats via `analytics.php?stats=1&key=...`

### Troubleshooting: "No data yet"

- In the deployed `app.js`, `CONFIG` must contain `analyticsEndpoint: 'analytics.php'` (if the line is missing, the default `analytics.php` applies; `''` disables)
- Press play once, then reload `analytics.php?stats=1`
- `analytics-logs/` next to `analytics.php` must be writable (`chmod 777 analytics-logs`); otherwise the endpoint responds with **500** (visible in the Network tab of the browser dev tools)
- In the Network tab, check that the POST to `analytics.php` returns **204**
- `analytics.php?debug=1` shows whether `analytics-logs/` is writable, how many rows the CSV has and the last 5 entries
- Stats are served with `Cache-Control: no-store` — if the page looks stale in the browser: hard reload or append a cache buster (`?stats=1&v=2`)

## Notes

- On iOS, audio only starts after the first tap (play button) — that is a browser restriction and is handled automatically.
- If the audio file is missing, the page shows a visible notice instead of failing silently.
