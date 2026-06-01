# OKX Singapore Concept Design Study

An independent, self-initiated design concept exploring a Singapore-first OKX brand and onboarding experience. Hand-built in HTML, CSS, and Three.js.

**🔗 Live:** https://YOUR-USERNAME.github.io/okx-concept/

> ⚠️ **Unofficial concept.** This is portfolio work. It is **not affiliated with, authorized by, or endorsed by OKX.** "OKX" and the OKX logo are trademarks of their respective owner; the wordmark used here is a neutral placeholder. This is a product and marketing exploration, **not a logo redesign or rebrand proposal** (OKX's brand identity is untouched). Reserve figures and any regulatory references are illustrative placeholders, not real data.

## What's inside

| File | What it is |
|------|------------|
| `index.html` | Case study: the brief, design decisions, and links to the demos |
| `landing.html` | Full landing page: loading sequence → animated 3D hero → localized feature sections → Proof of Reserves → FAQ → footer |
| `social.html` | A 9-post Instagram (4:5) social campaign grid in one brand system |

## Concept

OKX launched in Singapore with a bold, near-monochrome "challenger" brand. This study tests how that identity stretches into a market-specific acquisition flow while keeping the global brand's restraint, speaking to local rails (PayNow, Singpass, SGD).

### Design principles
- **Restraint over saturation:** near-black canvas, white type; neon green used only as an accent.
- **The block as a system:** OKX's geometric mark becomes a real-time 3D cube cluster in the hero, and the same motif recurs across social posts.
- **A loading moment with intent:** an entry sequence that sets tone before content.
- **One system, two surfaces:** landing page and social grid share type, color, motif, and voice.

## Tech notes
- Real-time **WebGL** hero via Three.js; iridescence comes from a procedurally-painted environment map the metallic cubes reflect, so recoloring the scene is a one-line palette change.
- CPU-friendly motion: the 3D render **pauses when scrolled offscreen**; scroll reveals use `IntersectionObserver`.
- **Fully self-contained:** no external asset requests, no build step. Open any file in a browser.

## Run locally
Just open `index.html` in a browser. No dependencies, no build.

---
© 2026 Sherwyn Ng. Concept work for portfolio use.
