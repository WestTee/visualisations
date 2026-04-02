# Visualisations

A collection of browser-based visual effects — WebGL shaders, CSS animations, and interactive graphics usable as website backgrounds, icons, and UI accents.

---

## Effect Categories

| Category | Description |
|----------|-------------|
| [`fluid/`](./fluid/) | Liquid, flowing, organic surfaces — molten metal, mercury, oil slick |
| [`sharp/`](./sharp/) | Hard edges, spikes, shards, crystalline forms — aggressive and architectural |
| [`ambient/`](./ambient/) | Subtle backgrounds — noise fields, gradients, particle drifts |
| [`icons/`](./icons/) | Small-format effects for logos, avatars, and UI marks |

---

## Repo Structure

Each effect is self-contained in its own folder with a standalone `index.html`. Open directly in a browser — no build step needed.

```
visualisations/
├── showcase/               ← GitHub Pages index (grid of all effects)
├── fluid/
│   ├── liquid-metal/       ← chrome/gold/iron/rose-gold flowing surface
│   ├── mercury-blob/       ← 3D morphing sphere
│   └── oil-slick/          ← iridescent thin-film effect
├── sharp/
│   ├── metal-spikes/       ← dripping white spikes on black (hardcore)
│   ├── crystal-shards/     ← geometric fragmentation
│   └── lightning-edges/    ← electric edge tracing
├── ambient/
│   ├── noise-field/        ← smooth Perlin noise background
│   └── particle-drift/     ← floating particles
└── icons/
    ├── chrome-orb/         ← reflective sphere icon
    └── spike-mark/         ← spike cluster logo mark
```

Each effect folder contains:

```
liquid-metal/
├── index.html      # standalone demo — open directly in browser
├── src/            # shaders, JS/TS, CSS
├── preview.png     # thumbnail shown in showcase grid
└── README.md       # technique notes, controls, embed instructions
```

---

## Visual Directions

### Fluid — liquid metal
Dark chrome flowing surface, organic pooling, high specular reflections.
Feels like mercury or molten silver caught mid-motion.

### Sharp — hardcore spikes
White dripping spikes on black, architectural and aggressive.
Feels like frozen lightning or razor teeth — high contrast, hard edges.

---

## Embedding

**As a background (standalone):**
```html
<script type="module" src="./liquid-metal/src/main.js"></script>
<canvas id="vis-bg"></canvas>
```

---

## Tech Stack

- **WebGL / GLSL** — GPU-driven effects
- **Three.js** — 3D scenes, materials, lighting
- **SVG Filters** — CSS-only fallbacks
- **Vanilla JS** — zero-dependency standalone builds
- **React + Vite** — packaged component versions (planned)

---

## Roadmap

- [ ] `fluid/liquid-metal` — WebGL flowing chrome surface
- [ ] `sharp/metal-spikes` — dripping white spike effect
- [ ] `fluid/mercury-blob` — 3D morphing sphere
- [ ] `sharp/crystal-shards` — geometric fragmentation
- [ ] `icons/chrome-orb` — reflective sphere icon
- [ ] Showcase index page (GitHub Pages)
