---
name: web-motion-stack
description: Bobby's default motion stack for any website, landing page, hero, portfolio, web app UI or web animation — Lenis smooth scroll, GSAP (with ScrollTrigger), Vanta 3D backgrounds and React Bits components. Use whenever building, redesigning or animating anything that runs in a browser, unless the user names a different library.
---

# Web motion stack: Lenis + GSAP + Vanta + React Bits

Use these four together by default for web work. Install from npm into the project; never vendor copies.

| Library | Job | Repo |
|---|---|---|
| Lenis | Smooth, velocity-based scrolling | github.com/darkroomengineering/lenis |
| GSAP + ScrollTrigger | Timelines, scroll, text and UI animation | github.com/greensock/GSAP |
| Vanta | WebGL animated hero backgrounds (birds, fog, waves, clouds, net, globe…) | github.com/tengbao/vanta |
| React Bits | Copy-paste animated React components | github.com/DavidHDev/react-bits |

## Rules

- Respect `prefers-reduced-motion`: turn off Lenis smoothing, Vanta and large GSAP motion when it is set.
- Clean up on unmount: `lenis.destroy()`, `effect.destroy()` (Vanta), and GSAP via `useGSAP` / `gsap.context().revert()`.
- One scroll engine: let Lenis drive scroll and feed it to ScrollTrigger (below). Do not add a second smooth-scroll library.
- Check current docs before writing APIs from memory (Motion/GSAP skills, Firecrawl or Context7 if available).

## Lenis

```bash
npm i lenis
```
```js
import Lenis from 'lenis'
import 'lenis/dist/lenis.css'
```
React: `import { ReactLenis } from 'lenis/react'` and wrap the app in `<ReactLenis root>`.

## GSAP (all plugins are free)

```bash
npm i gsap @gsap/react
```
```js
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
gsap.registerPlugin(ScrollTrigger)
```
React: use `useGSAP` from `@gsap/react` for automatic cleanup. Load the gsap-skills plugin for details.

### Lenis + ScrollTrigger together

```js
const lenis = new Lenis({ autoRaf: false })
lenis.on('scroll', ScrollTrigger.update)
gsap.ticker.add((time) => lenis.raf(time * 1000))
gsap.ticker.lagSmoothing(0)
```

## Vanta

```bash
npm i vanta three@0.134.0
```
Vanta is built against three.js r134; pin that version (or load r134 from a CDN) to avoid breakage.
```js
import * as THREE from 'three'
import BIRDS from 'vanta/dist/vanta.birds.min'
const effect = BIRDS({ el: heroEl, THREE })
// on unmount: effect.destroy()
```
Effects: birds, fog, waves, clouds, clouds2, globe, net, cells, trunk, topology, dots, rings, halo. `trunk` and `topology` also need p5.js.

## React Bits (free)

Add components with the shadcn CLI; suffix picks the flavor (`JS`/`TS`, `CSS`/`TW`):
```bash
npx shadcn@latest add @react-bits/SplitText-TS-TW
```
Or with jsrepo: `npx jsrepo@latest add https://reactbits.dev/r/SplitText-TS-TW`.
The shadcn MCP server (if connected) can search and add React Bits components. React Bits Pro is paid; do not use it unless asked.
