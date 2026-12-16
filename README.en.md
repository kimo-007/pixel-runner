# Pixel Runner · Neon Rooftops

[简体中文](README.md) | **English**

A pixel-art runner across neon rooftops — jump, double jump, dive and slide your way past obstacles. Pure front-end, single file, no dependencies, no build step.

## Preview

![游戏画面预览](docs/preview.gif)

| Start screen | Gameplay |
| --- | --- |
| ![画面](docs/screenshot-1.webp) | ![画面](docs/screenshot-2.webp) |


## How to Run

Double-click `index.html` and open it in Edge or Chrome.

If your browser restricts local files, serve it instead:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Controls

| Action | Default keys |
| --- | --- |
| Jump / double jump | Space / ↑ / W |
| Slide | ↓ / S |
| Pause | Esc / P |

**Keys are remappable** — the in-game settings panel lets you rebind them, or reset to defaults in one click.

On touch devices, "Jump" and "Slide" buttons appear at the bottom-right.

## Technical Notes

- Single-file `index.html`, about 3,000 lines, no third-party dependencies
- Canvas 2D pixel-art rendering; character poses, rooftop scenery and neon lighting are all drawn in code
- Procedural sound effects via WebAudio
- Physics values are centralised (gravity, jump velocity, double jump, slide duration and hitbox height) so the feel is easy to tune
- Both keyboard and touch input, with key bindings saved locally

## License

Source code is released under the MIT License — see [LICENSE](LICENSE).
