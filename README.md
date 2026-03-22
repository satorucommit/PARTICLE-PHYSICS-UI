# Particle Physics Interface — Neural Reactor V4.0

A browser-based particle physics simulation styled as a sci-fi reactor control interface. Features real-time matter/antimatter particle dynamics, interactive physics, and a fully animated HUD — all in a single HTML file with zero dependencies.

---

## What It Does

- Spawns **180 particles** split randomly between matter (cyan) and antimatter (magenta)
- Draws **magnetic connection lines** between nearby matter/antimatter pairs within 130px
- Triggers **annihilation events** (white flash + particle respawn) when opposing particles collide within 8px
- **Mouse gravity well** — matter particles are attracted to the cursor, antimatter is repelled
- **Kinetic shockwaves** — clicking anywhere fires an expanding shockwave that pushes particles outward
- **3D parallax HUD tilt** — the entire UI tilts in 3D as you move the mouse
- **Live data feeds** — Baryonic Field and Positron Matrix panels update with randomized telemetry every second
- **CRT scanline overlay** for a retro terminal aesthetic
- **Motion blur trail** effect on the canvas for smooth particle trails

---

## Controls

| Action | Effect |
|---|---|
| Move mouse | Gravity well (attracts matter, repels antimatter) + HUD tilt |
| Click | Deploy kinetic shockwave at cursor position |
| Move mouse out of window | Resets HUD tilt |

---

## HUD Panels

- **Title Bar** — Live matter/antimatter particle counts
- **Baryonic Field (left)** — Flux variance, vector trajectory, core temperature, resonance shield bar
- **Positron Matrix (right)** — Containment pressure, annihilation rate, core temperature, magnetic integrity bar
- **Bottom Console** — Scrolling system event log, mouse coordinates, active shockwave count

---

## Running It

Just open `index.html` directly in any modern browser — no build step, no dependencies.

For a local server (needed if you extend it with `fetch` or module scripts):

```bash
# Python 3
python -m http.server 8000

# Node.js
npx http-server
```

Then visit `http://localhost:8000`.

---

## File Structure

```
Particle physics interface/
├── index.html   # Entire app — HTML, CSS, and JS in one file
└── README.md    # This file
```

---

## Tech Stack

- Vanilla JavaScript (ES6 classes)
- HTML5 Canvas API for particle rendering
- CSS3 — grid layout, 3D transforms, keyframe animations, backdrop-filter
- Google Fonts — `Share Tech Mono` (loaded via `@import`)

---

## Customization

All key constants are at the top of the `<script>` block in `index.html`:

| Constant | Default | Description |
|---|---|---|
| `PARTICLE_COUNT` | `180` | Total number of particles |
| `CONNECTION_DIST` | `130` | Max distance to draw connection lines |
| `ANNIHILATION_DIST` | `8` | Collision distance that triggers annihilation |

---

## License

No license specified. Change or add one as desired.
