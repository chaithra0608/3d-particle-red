# 3D Particle Hand Interaction System

A browser-based 3D particle playground you control with your webcam and one hand. Particles morph between shapes (Christmas tree, Saturn, heart, spiral galaxy) and respond to hand gestures in real time — make a fist and move closer/further from the camera to scale the particle system, or move your hand to rotate it.

## Features

- **Real-time hand tracking** via MediaPipe Hands — no controllers or extra hardware needed, just a webcam.
- **Gesture-based scaling** — closing your hand into a fist and moving it closer to or further from the camera shrinks or grows the particle formation.
- **Hand-position rotation** — moving your hand around the frame rotates the particle system on both axes.
- **Multiple particle shapes** — switch between a sparkling Christmas tree, Saturn (with rings), a heart, and a spiral galaxy from the dropdown.
- **Live color picker** — change the particle color on the fly.
- **Mouse/orbit controls** — drag to rotate and scroll to zoom even without a webcam.
- **Fullscreen mode** toggle.

## Tech Stack

- [Three.js](https://threejs.org/) (r128) — WebGL rendering and the particle system
- [MediaPipe Hands](https://developers.google.com/mediapipe) — hand landmark detection
- Vanilla HTML/CSS/JS — no build step required

## Getting Started

This project needs camera access, which browsers only allow on secure contexts (`https://` or `localhost`/`127.0.0.1`) — you can't just double-click the file and open it as `file://`.

1. Clone or download this repo.
2. Serve the folder locally, for example:
   ```bash
   # Python 3
   python -m http.server 8000

   # or Node
   npx serve .
   ```
3. Open `http://localhost:8000` in your browser.
4. Allow camera access when prompted.

## Controls

| Action | How |
|---|---|
| Rotate particles | Move your hand around in the camera view |
| Scale particles up/down | Make a fist, then move your hand closer to / further from the camera |
| Switch shape | Use the dropdown in the top-left panel |
| Change color | Use the color picker in the top-left panel |
| Manual rotate/zoom | Click-drag / scroll on the canvas (works without a webcam too) |
| Fullscreen | Click the button in the top-right corner |

## Notes

- If MediaPipe fails to load or the camera permission is denied, the particle system still runs — you just lose gesture control and fall back to mouse orbit controls.
- Particle count is set to 35,000 for a balance of visual density and performance; lower it in the script if it's too heavy for your machine.

## Credits

This project is adapted from [zwang-JS/3D-](https://github.com/zwang-JS/3D-) on GitHub, a 3D particle hand-tracking system originally generated with Gemini 3.0. The original author's README explicitly welcomes modification and sharing in the spirit of open source, and permits self-directed changes (including for commercial use), asking only that people not resell/repost it unmodified purely to profit off the free share.

This fork adds: a red color theme, English UI translation (originally Chinese), and a new spiral galaxy particle shape.

## License

No formal license file was published by the original author, but their README grants broad permission to modify and redistribute. If you plan to use this commercially or distribute it widely, consider reaching out to the original author or keeping a link back to the source repo, out of courtesy.
