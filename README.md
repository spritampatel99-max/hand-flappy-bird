# 🐦 Hand Flappy Bird

A Flappy Bird demo controlled entirely by your hand — no keyboard, no mouse. The bird follows your hand's height in real time using webcam hand tracking (MediaPipe Hands), all in a single HTML file.

![type](https://img.shields.io/badge/type-single--file%20HTML-33375c) ![tracking](https://img.shields.io/badge/tracking-MediaPipe%20Hands-9be564) ![build](https://img.shields.io/badge/build-none%20required-c3dc4e)

## How to play

- **Start / restart:** hold up **two fingers** (peace sign) steady for a moment
- **Steer:** move your hand **up and down** — the bird follows your hand's height directly
- Landmark tracking is drawn on the small camera overlay so you can see what the model sees

## Run it

Camera access requires a secure origin (`https://` or `localhost`), so serve the folder locally instead of opening the file directly:

```bash
git clone https://github.com/spritampatel99-max/hand-flappy-bird.git
cd hand-flappy-bird
python -m http.server 8000
# open http://localhost:8000/hand-flappy-bird.html and allow camera access
```

Then click **Turn on camera**, hold up two fingers, and fly.

## Tech

- Vanilla HTML/CSS/JavaScript in one file (`hand-flappy-bird.html`) — no build step, no dependencies to install
- [MediaPipe Hands](https://google.github.io/mediapipe/solutions/hands.html) loaded from CDN for real-time hand-landmark tracking
- HTML5 Canvas rendering for the game and camera overlay

## License

Released under the [MIT License](LICENSE).
