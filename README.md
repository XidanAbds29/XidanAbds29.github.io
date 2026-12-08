# Abdullah Siham Rahman: portfolio

A curious mind who sometimes builds things out of passion.

**Live:** https://xidanabds29.github.io

## What's inside

- `index.html`: the whole site, hand-written HTML, CSS and JS
- `vendor/`: local copies of [p5.js](https://p5js.org) 1.9.4, [GSAP](https://gsap.com) 3.12.5 + ScrollTrigger, and [Three.js](https://threejs.org) r160
- `art/night-table.md`: the idea behind the generative hero background

## How it's made

- **Hero background**: *Night Table*, a seeded p5.js flow field. Move the pointer to light the trails; the seed buttons give you a different night.
- **3D lantern**: a Three.js icosahedron with a noise-displacement shader and a ring of seats (one of them is the liar).
- **Motion**: GSAP hero entrance, a scroll-scrubbed word reveal, and a pinned horizontal project reel.
- **Project panels**: each project is shown as a small live HTML version of its own UI.

Reduced-motion users get a still frame and no scroll effects.

## Run locally

Any static server works. Opening the file directly also works in most browsers, but a server is closer to GitHub Pages:

```bash
npx serve .
# or
python -m http.server 8000
```
