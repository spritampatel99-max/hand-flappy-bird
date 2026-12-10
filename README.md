# Hand Flap — Flappy Bird by Hand Gesture (v2)

Play Flappy Bird in the browser using webcam hand tracking (MediaPipe). Move your hand up/down to steer the bird. Show a **peace sign** and hold it briefly to start/restart.

## What's new in v2 (100+ improvements across gameplay, controls, UI, audio, and polish)
- **Gameplay:** 3 difficulty modes (Easy/Normal/Hard), tuned gravity/gap/speed, progressive speed ramp, level system, countdown start, fair collision bounds, game-over delay, restart flow.
- **Controls:** hand steering with adjustable sensitivity, two-finger start gesture with hold progress ring, keyboard (Space/W/Up), mouse/tap input, camera-optional mode.
- **Scoring/progression:** live score, per-mode best score, pipes passed, survival time, level display, milestone toasts, medal awards (Bronze/Silver/Gold/Platinum), new-best detection.
- **UX:** pause/resume (button/P/Esc), auto-pause on hidden tab, main menu/settings, clear status hints, toast messages, responsive canvas sizing.
- **Audio/feel:** WebAudio SFX (flap/score/hit/milestone/start) with mute toggle, screen shake/flash, particles, smooth animation.
- **Visuals:** animated bird, parallax clouds/stars/moon/hills, gradient pipes with caps, scrolling ground, vignette, polished overlays.
- **Tech/quality:** single HTML file, localStorage persistence (settings + bests + stats), safer MediaPipe boot/error handling, no external assets besides CDN libs/fonts.

## Run
Open hand-flappy-bird.html directly, or serve locally:
`ash
python -m http.server 8000
`

## Privacy
Camera frames are processed locally in-browser for hand landmarks; no video is uploaded.

## License
MIT
