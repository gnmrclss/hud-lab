---
name: hud-motion-kit
description: Dependency-free motion kit for sci-fi, HUD and dashboard interfaces - real springs, scan-line materialize, decoding text, rolling numbers, pointer parallax and FLIP. Use when the user wants an interface to feel futuristic, holographic, "Tony Stark", cinematic or alive, or asks for UI micro-animations in a plain HTML or vanilla JS page.
license: MIT
---

# HUD Motion Kit

Copy `references/motion-kit.js` into the page (about 6 KB, no dependencies, global `Mo`). It runs on the Web Animations API, so transforms, opacity and clip-path stay off the main thread. It honours `prefers-reduced-motion` by itself.

## Decide before animating

1. Animate only in answer to an action (open, select, confirm, load finished) or to show a live state. No fade-up on every section at page load.
2. One hero effect per screen. Everything else is under 250 ms and barely noticed.
3. Things used dozens of times per session get no animation or under 120 ms.
4. Exits are faster than entrances.

## API

| Call | Use |
|---|---|
| `Mo.to(els, {transform:['scale(.96)','none'], opacity:[0,1]}, {spring:'snappy', stagger:32})` | General tween. Arrays are from/to; a single value starts from the current one. A new call on the same element takes over from where it is |
| `Mo.enter(els, {y:10})` | Group entrance, capped at 8 elements |
| `Mo.count(el, value, format, ms)` | Number rolls from its last value |
| `Mo.decode(el, text, ms)` | Glyph scramble that resolves into the text; sets `aria-label` |
| `Mo.materialize(box, ghostEl, realEl, ms)` | Hologram wipes in, then the real object follows behind a light beam |
| `Mo.parallax(box, [[el, 16], [back, -9]])` | Layers follow the pointer with inertia; opposite signs give depth |
| `Mo.flip(els, change)` | Runs `change()` and glides elements to their new place |
| `Mo.spring({stiffness, damping, mass})` | `{easing, duration}` with a CSS `linear()` curve, usable in stylesheets |

Presets: `snappy` for controls, `soft` for panels, `heavy` for large objects, `pop` for a rare overshoot.

`materialize` needs this CSS, with `box` positioned and both layers stacked in it:

```css
.mo-beam{position:absolute;top:-6%;bottom:-6%;width:2px;background:#d9f2ff;box-shadow:0 0 22px 5px rgba(124,203,255,.8),0 0 90px 24px rgba(60,150,255,.35);pointer-events:none}
```

## Holographic look without the clichés

- Dials, not grids: concentric SVG circles with `stroke-dasharray`, each group rotating at its own speed (40 to 160 s per turn). Lay a dial on the floor with `perspective` on the parent and `rotateX(71deg)`.
- One cool light colour plus one warm accent used only for warnings or the current choice.
- Glow belongs to light sources and the selected item. Glow on everything reads as noise.
- Corner brackets drawn with eight small background gradients replace boxed borders.
- Labels point at something real and can be clicked. No fake telemetry.
- Body text stays at 13 px or more with at least 4.5:1 contrast.

## Checks

Record one interaction in DevTools Performance: no long tasks, no layout during motion. Interrupt every animation halfway. Turn on reduced motion: content must appear at once, complete.
