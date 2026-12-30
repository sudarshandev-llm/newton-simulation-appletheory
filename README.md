# Newton's Apple

Interactive 2D rigid-body gravitational kinematics lab for students using React 18, Matter.js, HTML5 Canvas 2D, and Vite.

**Live Demo:** [https://sudarshandev-llm.github.io/newton-simulation-appletheory/](https://sudarshandev-llm.github.io/newton-simulation-appletheory/)

> **Screenshot:** _Add a screenshot of the live simulation here._

---

## Features

- **4 Planetary Gravity Presets**: Moon (`1.62 m/s²`), Mars (`3.72 m/s²`), Earth (`9.81 m/s²`), and Jupiter (`24.79 m/s²`).
- **2D Rigid-Body Physics**: Uses Matter.js (`0.20`) with pointer drag-and-drop, release constraint, wind force, optional linear air drag, and slow-motion controls.
- **Real-Time Telemetry Dashboard**: Live velocity, acceleration, force, and displacement readouts mapped onto analytical kinematics equations (`F = mg`, `v = u + at`, `s = ut + 1/2 at²`).
- **Ref-Bridged Render Loop**: Keeps `Matter.Engine.update` and Canvas 2D drawing outside React state reconciliation via `useRef` bridges.
- **Impact Effects**: Particle bursts and synthesized Web Audio API feedback.

## Tech Stack

- **UI:** React 18, Framer Motion, Tailwind CSS
- **Physics & Rendering:** Matter.js `0.20`, HTML5 Canvas 2D, Web Audio API
- **Build & Hosting:** Vite, GitHub Pages

## System Architecture

```mermaid
flowchart LR
    UI[App.jsx Controls<br/>Planet g, Height, Wind, Drag, Slow-Mo] -->|propsRef Bridge| LOOP[requestAnimationFrame Loop]
    UI -->|useImperativeHandle| CTRL[dropApple / resetSimulation]
    CTRL --> ENGINE[Matter.Engine 2D]
    LOOP --> ENGINE
    ENGINE -->|collisionStart| IMPACT[Particles + Web Audio]
    LOOP --> CANVAS[HTML5 Canvas 2D]
    LOOP -->|onPhysicsUpdate| DASH[DataDashboard + FormulaCards]
```

*(See [`ARCHITECTURE.md`](ARCHITECTURE.md) for additional notes.)*

## Getting Started

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
npm run preview
```

## What I Learned

_To be added by Sudarshan Hadmode._

## Credits

Created by Sudarshan Hadmode.

## License

Licensed under the [MIT License](LICENSE).
