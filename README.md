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

## Rhythm mode (added 2026-12-16)

- Title screen mode select: **CLASSIC** / **RHYTHM ♪** (keys `1` / `2`; Space starts the highlighted mode; `Esc` returns to menu).
- Synthesized backing track (WebAudio, no audio files): 120 BPM, Am–F–C–G, kick/hat/bass/arp/pad via lookahead scheduling on `AudioContext.currentTime`. Placeholder until a licensed YUSIMHI track replaces the `Music` module (keep BPM/start-time semantics).
- Stars spawn 4 beats before their target beat and cross the catch line exactly on the beat; position is a pure function of the audio clock. Approach ring shrinks onto each star on its beat; dashed catch line + lantern pulse ring show the beat.
- Judgments: in place on the beat = PERFECT (+20), sliding in within ±140 ms = GREAT (+10), within ±250 ms = GOOD; later = MISS (combo lost). Meteors still cost −30 if caught. Judgment counts shown on the game-over screen.
- Pause (Space / platform onPause) suspends the AudioContext, freezing music, chart, and judgments in sync. Mute / platform audio-off silences via master gain while timing continues.
- Best scores stored separately per mode through the Platform abstraction (`{classic, rhythm}`; legacy single best migrates to classic).

## Rhythm song (2026-12-16)
Rhythm mode plays "경로 재탐색" by YUSIMHI (`reroute-excerpt.mp3`, 92 BPM, 75-second excerpt file):
a 75-second excerpt starting at 52.30 s (bar line; first beat 0.12558 s),
fading out over the last 3 seconds. Chart beats align to the 92 BPM grid.
If the mp3 fails to load/decode, the synthesized 120 BPM track is the
fallback (60 s session). For the Playables bundle, ship `reroute-excerpt.mp3`
alongside `index.html` in the ZIP (relative path).

## Rhythm feel update (2026-12-16)
- Fair charts: simultaneous stars spawn within 0.10 screen width (one
  lantern catches both); consecutive notes limited by conservative
  lantern speed (0.85 widths/s) + judgment-window slack.
- Wider rhythm catch radius (64u), magnet drift inside judgment window.
- PERFECT flare ring; FEVER at 20 combo (x2 score, pink glow) until MISS.
- Difficulty select EASY/NORMAL/HARD (persisted, per-difficulty bests).
- Song select: data-driven SONGS list of 6 YUSIMHI upcoming tracks with
  release dates; only 경로 재탐색 playable until src/bpm/chart data is
  added per song (others locked "Coming soon").

## Difficulty rebalance (2026-12-16)
All tuning in the DIFFS table (density, windows, fallBeats, catchHalf, magnet, pairs, meteors).
HARD: off-beats + late 16th bursts, windows 45/90/150ms, fall 2.5 beats, weaker magnet, more pairs/meteors (~209 notes/75s).
NORMAL: occasional off-beats in second half (~104 notes). EASY unchanged (~53 notes).

## Tap catch + EXPERT + score sharing (2026-12-16)
- Rhythm stars are caught only by tapping (touch / click / Space) on the
  beat while within catch radius; tap timing sets PERFECT/GREAT/GOOD by
  per-difficulty windows. Positioning alone never catches; uncaught =
  MISS. One tap catches a simultaneous pair. Empty tap = small pulse, no
  penalty. Judged at press time; drag still moves the lantern. P pauses.
- EXPERT difficulty: windows 35/75/130ms, fall 2 beats, catchHalf 48,
  no magnet, denser 16ths/pairs/meteors (~275 notes/75s at 92 BPM).
  Per-difficulty bests now include expert.
- Game over shows grade S/A/B/C/D from weighted accuracy
  (PERFECT 1, GREAT 0.7, GOOD 0.4; S>=95%, A>=85%, B>=70%, C>=50%).
- SHARE SCORE button: shares a generated score-card image + text where
  supported (navigator.share/canShare files), else text share, else
  clipboard copy with "Copied!" feedback.

## Piano-Tiles lane redesign (2026-12-16)
- Rhythm mode is now 4 vertical lanes (Piano Tiles style): tap/click the
  lane or press D F J K / 1-4 as a star crosses the judgment line. No
  lantern dragging in rhythm mode; the lantern sits at the line and
  glides to the most recently tapped lane, flaring on PERFECT.
- Mobile portrait: lane field fills the width. Desktop: centered lane
  column with D F J K hints under the receptors.
- Chart fairness: simultaneous notes max 2 lanes (EASY none, NORMAL
  second half only, HARD/EXPERT throughout); same-lane notes at least
  0.5 beats apart on NORMAL+ (16th bursts alternate lanes); rapid
  (<=1/4 beat) transitions move at most 2 lanes from any lane tapped
  at the previous beat, including both lanes of a double.
- Meteors fall in a lane with a red danger ring: tapping that lane
  while the meteor is in the judgment window costs combo/-30; letting
  it pass is safe.
- Hold notes (NORMAL+): long star trails — tap the head on the beat
  and keep the lane held until the tail for a HOLD bonus (+30, x2 in
  FEVER) and +1 combo; releasing early breaks the hold (combo lost).
  Hold lane is reserved in chart generation until tail + 0.5 beat.
- Retained: song select, difficulties incl. EXPERT, judgment windows,
  FEVER, grade, score sharing, per-difficulty bests. Classic mode
  unchanged (lantern drag catching). Space/P pauses in rhythm mode.
- Avg chart size at 92 BPM / 75 s (300 generations): EASY ~50 notes
  (41 stars), NORMAL ~100 (85 stars, ~4 doubles, ~5 holds), HARD ~207
  (174 stars, ~16 doubles, ~7 holds), EXPERT ~271 (219 stars,
  ~21 doubles, ~9 holds); meteors 9/15/34/52 respectively.
- Rhythm tap SFX softened (playtester feedback: chimes clashed with the
  song): judgments are now short high-passed noise ticks (peak gain
  PERFECT 0.05 / GREAT 0.04 / GOOD 0.03 vs music bus 0.9; PERFECT adds
  a 0.015 sparkle), MISS is a 0.03 low thud, rhythm meteor hit a muted
  0.05 dull tone. Title-screen SFX ON/OFF toggle, persisted in save
  data (`sfx`, default on); master mute still applies. Classic sounds
  unchanged.

## Offset calibration + tutorial + daily chart (2026-12-17)
- OFFSET setting on the title screen: -100..+100 ms in 10 ms steps
  (- / + buttons or Left/Right arrows), persisted in save data
  (`offsetMs`). Positive offset = you tap late (device latency); the
  effective tap time is shifted earlier by that amount for judgment,
  and notes stay catchable until window + offset. Adjusting plays a
  soft preview tick.
- Tutorial overlay before the first rhythm game (and via the
  "? HOW TO" title button): tap lane on the line (D F J K), PERFECT
  timing, hold long trails, don't tap meteors, daily chart. Dismiss
  with tap/button/Space; `tutorialSeen` persisted in save data.
- DAILY mode (title ★ DAILY button): 경로 재탐색 with a date-seeded
  chart (mulberry32 seeded RNG, seed "daily-YYYY-MM-DD", local date)
  at fixed NORMAL density, so everyone gets the same chart that day;
  existing chart fairness rules apply. Daily best stored per date in
  save data (`daily`, pruned to the last 30 days); today's best shows
  on the title screen; share text/card include "DAILY YYYY-MM-DD".
  Note: the chart is built from the loaded session (song 92 BPM/75 s);
  the synth fallback (120 BPM/60 s) would produce a different chart.
