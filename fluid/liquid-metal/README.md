# Liquid Metal

Dark chrome flowing surface. Organic pooling, high specular reflections, Fresnel edge brightening.

**Category:** fluid  
**Tech:** WebGL + GLSL  
**Status:** in progress

## Variants

| Variant | Description |
|---------|-------------|
| `chrome` | Silver/white, high contrast, cold |
| `gold` | Warm amber-to-gold |
| `dark-iron` | Near-black with muted reflections |
| `rose-gold` | Warm pink-copper |

## Controls

| Key / Input | Effect |
|-------------|--------|
| Mouse move | Light source follows cursor |
| `1–4` | Switch colour variant |
| `+` / `-` | Speed up / slow down |

## Technique

- Simplex noise flow field drives surface displacement
- Fresnel term: edges brighten at glancing angles
- Environment cube-map sampled for chrome reflections
- Specular highlight positioned at cursor

## Embed

```html
<canvas id="liquid-metal"></canvas>
<script type="module" src="./src/main.js"></script>
```
