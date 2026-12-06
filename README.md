# Kirubhakaran S — Portfolio

Personal portfolio of **Kirubhakaran S (Kirubha)**, AI & Data Science at Karunya Institute of Technology and Sciences.

A single-page, scroll-driven site in a dark cinematic style:

- **Intro**: a dot becomes "!", letters fly in and scramble into the full name
- **Hero**: portrait that develops out of static, metallic name, flip-calendar roles, pull-chain light/dark switch
- **About**: a card that opens into a halftone particle portrait
- **Journey**: sticky horizontal timeline (2024 → now) over the Rockfort, Trichy horizon
- **Featured work**: LUMI, SOL, Fraud Detection, PureCheck, each with its own WebGL particle object
- **More builds**: a 3D hex drum you can drag
- **Break it if you can**: destructible 5×7 pixel text, reused in the footer

## Stack

Plain HTML, CSS and JavaScript, with:

- [Three.js r128](https://threejs.org) for the particle field
- [GSAP 3.12](https://gsap.com) for the intro and text animations
- [Lenis](https://lenis.darkroom.engineering) for smooth scrolling
- Fonts: Archivo (expanded), Plus Jakarta Sans, Martian Mono (Google Fonts)

All libraries load from CDNs, so there is no build step.

## Run locally

```bash
npx serve .
# or
python3 -m http.server 8000
```

Open http://localhost:8000. Serve it over HTTP rather than opening the file directly, because the particle portrait reads `img/face.png` through a canvas.

## Deploy

Any static host works. On Vercel: import the repo, framework preset **Other**, no build command, output directory `.`.

## Structure

```
index.html      the whole site
img/bust.webp   hero portrait cutout
img/face.png    detail map for the particle portrait
```
