# Task 2 — Top-Down Shooter with Fog of War

A single-file HTML5 Canvas game: a top-down room-based shooter featuring
ricocheting bullets, two enemy archetypes (grunt and turret), pickups,
scoring, and a fog-of-war visibility system based on raycasting.

## How to run

No build step or dependencies required — it's a single static HTML file.

- **Option A:** Open `index.html` directly in your browser (double-click it).
- **Option B:** Serve it locally, e.g.:
  ```bash
  python3 -m http.server 8000
  ```
  then visit `http://localhost:8000` in your browser.

## Controls

| Input        | Action                          |
|--------------|----------------------------------|
| `W A S D`    | Move                             |
| Mouse        | Aim                               |
| Click        | Fire                              |
| `P`          | Pause / resume                    |
| `V`          | Toggle vision mode (fog of war / full map) |
| `R`          | Restart (after game over / win)   |

## Features

- Procedurally connected rooms with a deterministic seeded layout
- Bullet physics with wall bounces and a bounce limit
- Two enemy types with distinct behavior (chase vs. stationary turret)
- Coin and speed-boost pickups
- Fog-of-war rendered via a raycast visibility polygon
- Score, timer, health, and currency HUD

## Project structure

```
.
├── index.html   # Game source (HTML/CSS/JS in a single file)
└── README.md
```

## License

MIT — see [LICENSE](LICENSE).
