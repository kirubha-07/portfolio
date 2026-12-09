# Kirubhakaran S — Portfolio

Personal portfolio of **Kirubhakaran S (Kirubha)**, AI & Data Science at Karunya Institute of Technology and Sciences.

A single-page, scroll-driven site in a dark cinematic style, where each section has its own visual language:

- **Intro, particle scatter**: the name forms out of particles, then blows away
- **Hero**: a portrait rebuilt from ~70k of its own pixels on WebGL; it assembles on load and scatters on scroll, over cursor-reactive terrain lines. Flip-calendar roles and a pull-chain light/dark switch
- **About, blueprint reveal**: an engineering drawing of Kirubha with annotated parts; the cursor is an x-ray lens onto the real photo
- **Journey**: sticky horizontal timeline (2024 → now) over the Rockfort, Trichy horizon
- **What I can do, gravity**: services and stack fall in as physical blocks you can grab and throw (Matter.js)
- **Featured work**: LUMI, SOL, Fraud Detection, PureCheck, each with its own WebGL particle object and its own case-study page (`#case-lumi`, …) with a blueprint system diagram
- **More builds**: a 3D hex drum you can drag
- **Break it if you can**: destructible 5×7 pixel text, reused for the name in the footer

## Stack

Plain HTML, CSS and JavaScript, with:

- [Three.js r128](https://threejs.org) for the particle field
- [GSAP 3.12](https://gsap.com) for the intro and text animations
- [Lenis](https://lenis.darkroom.engineering) for smooth scrolling
- [Matter.js 0.19](https://brm.io/matter-js/) for the gravity section
- Fonts: Archivo (expanded), Plus Jakarta Sans, Martian Mono (Google Fonts)

All libraries load from CDNs, so there is no build step.

## Run locally

```bash
npx serve .
# or
python3 -m http.server 8000
```

Open http://localhost:8000. Serve it over HTTP rather than opening the file directly, because the portrait and blueprint read their images through a canvas.

## Deploy

Any static host works. On Vercel: import the repo, framework preset **Other**, no build command, output directory `.`.

## Structure

```
index.html       the whole site
img/bust.webp    hero portrait cutout (source for the pixel portrait)
img/lines.png    line drawing for the blueprint section
img/photo.webp   photo revealed by the blueprint x-ray lens
```
