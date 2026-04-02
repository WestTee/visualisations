# Metal Spikes

White dripping spikes on black. Architectural and aggressive — frozen lightning, razor teeth.
Inspired by hardcore streetwear graphic art.

**Category:** sharp  
**Tech:** WebGL + GLSL / SVG  
**Status:** in progress

## Variants

| Variant | Description |
|---------|-------------|
| `drip` | Slow downward drip from top edge |
| `burst` | Radial spike explosion from centre |
| `collar` | Spike fringe around a circle (logo use) |
| `edge` | Spikes grow from any specified edge |

## Controls

| Input | Effect |
|-------|--------|
| Mouse move | Spikes lean toward cursor |
| Click | Trigger a burst pulse |

## Technique

- Spike geometry generated via procedural vertex shader
- Drip velocity driven by noise + gravity simulation
- High-contrast: pure white (`#fff`) on pure black (`#000`)
- Optional glow/bloom pass for neon variant

## Embed

```html
<canvas id="metal-spikes"></canvas>
<script type="module" src="./src/main.js"></script>
```
