# Newton's Apple — 2D Physics Simulation & Telemetry Lab

An interactive 2D rigid-body gravitational kinematics simulator built with React 18, Matter.js (`0.20.0`), and HTML5 Canvas 2D. It separates continuous physics integration and canvas drawing from React reconciliation via mutable `useRef` bridges, rendering live velocity, acceleration, force, and displacement telemetry across planetary gravity presets.

---

## System Architecture

```mermaid
flowchart LR
    UI[App.jsx Controls<br/>Planet g, Height, Wind, Drag, Slow-Mo] -->|propsRef Mutable Bridge| LOOP[requestAnimationFrame Render Loop]
    UI -->|useImperativeHandle| CTRL[dropApple / resetSimulation]
    CTRL --> ENGINE[Matter.Engine<br/>gravity.scale = 0.001]
    LOOP --> ENGINE
    ENGINE -->|collisionStart| IMPACT[Impact Particles + Web Audio Oscillator]
    LOOP --> CANVAS[HTML5 Canvas 2D<br/>Sky, Tree Sway, Apple, Motion Trail]
    LOOP -->|onPhysicsUpdate| DASH[DataDashboard + FormulaCards]
```

---

## Physics & Mathematical Model

1. **Planetary Gravitational Presets (`src/utils/planets.js`)**:
   - Four configurable environments drive `engine.gravity.y` (`scale: 0.001` in Matter.js):
     - Moon: $g = 1.62\text{ m/s}^2$
     - Mars: $g = 3.72\text{ m/s}^2$
     - Earth: $g = 9.81\text{ m/s}^2$
     - Jupiter: $g = 24.79\text{ m/s}^2$
2. **Rigid-Body Integration & Forces (`src/components/SimulationCanvas.jsx`)**:
   - The apple (`mass ≈ 0.2 kg` in telemetry, `density: 0.002`, `restitution: 0.3`) is initially pinned by a `Matter.Constraint` (`stiffness: 0.8`) and released on `dropApple()` or pointer drag-and-drop.
   - Distance conversion uses a fixed screen scale of $100\text{ px} = 1\text{ m}$ relative to ground (`h - 30`).
   - Horizontal wind force $w$ injects lateral impulse $F_x = 0.0005\,w$, and toggling air resistance applies linear Stokes-like damping:
     $$\mathbf{F}_{\text{drag}} = -k\,\mathbf{v}, \quad k = 0.01$$
3. **Analytical Reference Equations (`src/utils/physics.js`)**:
   - Displays live numerical substitutions for $F = mg_{\text{eff}}$, $v = u + at$, and $s = ut + \frac{1}{2}at^2$, where analytical air resistance models exponential effective gravity convergence $g_{\text{eff}}(t) = g(1 - e^{-0.5t})$.

---

## Benchmarks

| Metric | Value | Notes |
| :--- | :--- | :--- |
| Gravitational Environments | `4` presets (`1.62` to `24.79 m/s²`) | Verified in `planets.js` |
| Normal Physics Timestep | `16.67 ms` (`60 Hz` target) | `Matter.Engine.update(engine, delta)` |
| Sustained Render FPS / Frame Time | `60.0 FPS` (`16.67 ms` mean, `16.70 ms` p95) | Measured across 120 `requestAnimationFrame` frames in headless Chromium during active drop |
| Production Bundle Size (Gzipped) | `123.5 KB` JS + `5.4 KB` CSS (`130.2 KB` total assets) | Measured via Chromium resource `transferSize` on `github.io` |
| Initial Paint & Layout Stability | `1,172 ms` FCP/LCP (`TTFB: 488 ms`, `DCL: 939 ms`, `CLS: 0`) | Measured via headless Chromium on `sudarshandev-llm.github.io/newton-simulation-appletheory/` |

---

## Known Limitations & Failure Modes

1. **Slow-Motion Timestep Inversion (`SimulationCanvas.jsx:210`)**: When `slowMotion` is enabled, `render()` passes `delta = 33.34` ms instead of `16.67` ms to `Matter.Engine.update(engine, delta)` while advancing `timeRef` by `0.008` s (`0.5×`). This causes Matter.js rigid-body motion to step at `2×` delta per frame rather than `0.5×` (`8.33` ms).
2. **Detached Force-Application Loop (`SimulationCanvas.jsx:305-332`)**: Wind and drag `Matter.Body.applyForce()` calls run in a secondary `requestAnimationFrame` callback (`applyForces`) separate from the `render` loop, making net impulse sensitive to browser frame-timing jitter.
3. **Linear vs. Quadratic Aerodynamic Drag**: `SimulationCanvas.jsx` applies linear damping ($-k\mathbf{v}$) rather than physical quadratic aerodynamic drag ($F_d = \frac{1}{2}\rho C_d A v^2$), and `physics.js` uses a simplified heuristic rather than integrating the exact Matter.js velocity vector.
4. **Full Canvas Redraw**: Background elements (sky gradient, clouds, sun rays, swaying tree canopy) are redrawn every frame rather than cached on an offscreen static canvas layer.

---

## Local Setup (Under 3 Commands)

```bash
git clone https://github.com/sudarshandev-llm/newton-simulation-appletheory.git && cd newton-simulation-appletheory
npm install
npm run dev
```

Open `http://localhost:5173`.

---

## Credits

Built by **Sudarshan Sunil Hadmode** (Pune, India). See [ARCHITECTURE.md](ARCHITECTURE.md) for rendering and state-bridge design decisions.
