# Architecture — Newton's Apple

## 1. Core Architectural Problem

Physics engines mutate body positions and velocities at `60 Hz` (every `16.67 ms`). Passing every rigid-body step through React `setState` to move DOM or SVG nodes forces parent-tree reconciliation on every frame and causes GC/layout jitter when paired with particle effects and drag interaction.

---

## 2. Technology Choices & Trade-offs

| Decision | Choice | Alternative | Trade-off |
| :--- | :--- | :--- | :--- |
| **Physics Integration** | `matter-js` (`^0.20.0`) | Hand-rolled Euler integration | Provides built-in collision events (`collisionStart`), restitution, constraints, and polygon/circle dynamics; introduces `gravity.scale` abstraction over raw SI units. |
| **Rendering Surface** | Single HTML5 `<canvas>` 2D context | React DOM / SVG elements or Three.js WebGL | Eliminates 60 Hz DOM node updates and keeps bundle light (no Three.js geometry overhead for a 2D drop lab); loses WebGL shader lighting and leaves background sky/tree redrawn each frame. |
| **React-to-Canvas Bridge** | `propsRef` mutable ref + `useImperativeHandle` | `useEffect` recreating `Matter.Engine` on prop changes | Changing `windForce`, `airResistance`, or `slowMotion` updates `propsRef.current` synchronously without tearing down the Matter.js world; requires manual sync for `gravityValue` and `dimensions`. |
| **Collision Audio** | Procedural Web Audio API (`OscillatorNode` 200 Hz → 80 Hz ramp) | Static MP3/WAV asset | Zero audio asset network latency and works offline; wrapped in `try/catch` for strict autoplay browser policies. |

---

## 3. Component & Data Flow

```text
src/
├── App.jsx                         # Top-level state (planet, height, wind, drag, slowMotion, quiz)
├── utils/
│   ├── planets.js                  # Planetary g constants (Moon, Mars, Earth, Jupiter)
│   └── physics.js                  # Analytical formula formatting & heuristic reference equations
└── components/
    ├── SimulationCanvas.jsx        # Matter.Engine lifecycle, pointer drag constraints, 2D canvas draw
    ├── DataDashboard.jsx           # Live telemetry cards (velocity, acceleration, force, distance, time)
    ├── FormulaCards.jsx            # Real-time formula substitution display
    ├── PlanetSelector.jsx          # Gravity preset selector
    └── QuizMode.jsx                # Conceptual kinematics quiz
```

---

## 4. Planned Numerical Fixes

1. Unify `applyForces` directly inside the `render()` step immediately preceding `Matter.Engine.update(engine, delta)` so forces execute deterministically once per physics tick.
2. Correct `slowMotion` step delta from `33.34` ms to `16.67 * 0.25` (or fixed-accumulator sub-stepping) so visual speed and `timeRef` remain time-consistent.
3. Cache static sky/sun/ground layers on an offscreen canvas resized via `ResizeObserver` to reduce per-frame 2D draw calls.
