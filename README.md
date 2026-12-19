# ✈ Skybound — Flight Game

A single-file browser flight game. Open `index.html` in any modern browser and play — no build step, no dependencies, no assets.

![Menu](screenshot-menu.png)
![Gameplay](screenshot-gameplay-1.png)
![Gameplay](screenshot-gameplay-2.png)

## How to play

- **Take off:** click, tap, or press `Space`
- **Steer:** mouse, touch, or `↑`/`↓` (or `W`/`S`)
- **Boost:** hold `Space` (or hold mouse) — faster, more points, more danger
- **Pause:** `P` · **Mute:** `M`

Thread the golden rings for bonus points, skim past obstacles for near-miss combo bonuses, and don't hit the rocks, hot-air balloons, birds — or the sea. Speed and obstacle density ramp up the longer you survive. Your best score is saved locally.

## Features

- Canvas-rendered sunset sky with parallax mountains, drifting clouds, twinkling stars and a shimmering sea
- Three obstacle types: floating rock pillars with a gap, drifting hot-air balloons, flapping birds
- Golden rings, combo system, near-miss bonuses, particles, screen shake and crash flash
- Procedural WebAudio sound effects (ring chime, near-miss whoosh, crash) — no audio files
- Responsive 16:9 canvas, keyboard / mouse / touch controls
- `index.html?demo=1` runs an autopilot demo

## Tech

Vanilla HTML/CSS/JavaScript in one file (~18 KB). All art is drawn with Canvas 2D paths; all sound is synthesized with WebAudio.

## License

MIT — see [LICENSE](LICENSE).
