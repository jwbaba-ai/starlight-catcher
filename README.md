# Starlight Catcher

An original casual HTML5 mini-game built as a YouTube Playables candidate and public demo.
Single self-contained `index.html` — no external assets, no network requests, all art drawn
with Canvas, all sound generated with WebAudio.

## How to play

Move your lantern along the bottom of the night sky and catch falling stars before the
60-second timer runs out.

- **Star** — +10 points
- **Golden star** — +50 points
- **Meteor** — dodge it! Catching one costs 30 points and breaks your combo
- **Combo** — consecutive catches raise your multiplier: x2 at combo 5, x3 at combo 10, and so on.
  Missing a star or catching a meteor resets the combo.
- Difficulty escalates over the minute: stars fall faster, spawn more often, and meteors
  become more common.

Your best score is saved between sessions. Tap **PLAY AGAIN** for an instant restart.

## Controls

| Input | Action |
| --- | --- |
| Mouse move / drag | Move lantern |
| Touch drag | Move lantern |
| Left / Right arrows or A / D | Move lantern |
| Space / Enter | Start, pause, resume, restart |
| M or speaker button (top right) | Mute / unmute |

Works in portrait and landscape; the canvas fills the viewport with no scrolling.

## Playables readiness notes

- **SDK abstraction layer** (`Platform` in `index.html`): if `window.ytgame` exists it calls
  `firstFrameReady()` on the first rendered frame and `gameReady()` once interactive, loads the
  best score via `loadData()` (always awaited before any `saveData()`), respects
  `isAudioEnabled` / `onAudioEnabledChange`, pauses on `onPause` and resumes on `onResume`,
  and exposes `getLanguage()` when available.
- **Standalone fallback**: without `ytgame` (public demo), best score uses `localStorage` and
  pause/resume uses `visibilitychange`.
- **SDK script tag**: intentionally not loaded in the demo. A clearly marked comment in the
  `<head>` shows where to insert
  `<script src="https://www.youtube.com/game_api/v1"></script>` before any game code for the
  Playables submission bundle.
- **No outbound requests, no external links, no forms.** Everything ships in one file.
- **Size**: the whole game is a single small HTML file, far under the Playables initial-bundle
  limit (30 MiB max, 15 MiB recommended). Save data is a tiny JSON object (`{"best": n}`),
  far under the 3 MiB save limit.
- **Age suitability**: no violence against characters, no gambling mechanics, no user-generated
  content, no chat — designed to pass IARC questionnaire review cleanly for a general audience.
- **Still needed before submission** (once invited to the Developer Portal): insert the SDK tag,
  run the Playables Test Suite on desktop web / mobile web / Android / iOS, prepare thumbnails
  in the required aspect ratios, complete the IARC age-rating questionnaire, and submit for review.
