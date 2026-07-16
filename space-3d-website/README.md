# Orbitalis — 3D Space Website

An interactive, single-file 3D space experience built with [Three.js](https://threejs.org/).

## What's inside

- **Procedural ringed gas giant** — banded atmosphere texture painted at load time, with an additive atmosphere glow and a radial-gradient ice ring.
- **Two orbiting moons** with cratered procedural textures, offset orbital periods and inclinations.
- **Asteroid belt** — 1,200 tumbling rocks rendered with a single `InstancedMesh` draw call.
- **Deep starfield** — 6,000 color-varied stars plus nebula glow sprites.
- **Interaction** — drag to orbit (OrbitControls with damping + auto-rotate), mouse parallax, and a scroll-driven camera that pulls back as you read through the page.

No build step, no network dependencies: every texture is generated on a canvas in the browser, and Three.js (v0.160) is vendored in `lib/` and loaded via an import map — the site works fully offline.

## Run it

Open `index.html` directly in a browser, or serve the folder:

```sh
npx serve space-3d-website
# or
python3 -m http.server -d space-3d-website 8080
```

Then visit http://localhost:8080.
