# Animation Starter 🎬

A starter project with all the essential **free (open-source)** libraries for 2D and 3D web animations.

## Libraries Included

| Library | Purpose | License |
|---|---|---|
| [Three.js](https://github.com/mrdoob/three.js) (r187) | 3D scenes, models, WebGL rendering | MIT |
| [GSAP](https://github.com/greensock/GSAP) (3.15) | Professional timeline animations | Standard 'no charge' license |
| [Anime.js](https://github.com/juliangarnier/anime) (v5) | Lightweight SVG/DOM animations | MIT |
| [Animate.css](https://github.com/animate-css/animate.css) | Ready-made CSS animations | MIT (Hippocratic 2.1) |
| [dotLottie-web](https://github.com/LottieFiles/dotlottie-web) | Play Lottie/After Effects animations | MIT |

## Quick Start

```bash
npm install
npx serve .        # or: python3 -m http.server
```

Then open:
- `2d-demo.html` — GSAP bounce, Anime.js rotation, Animate.css entrances
- `3d-demo.html` — Three.js spinning 3D cube with lighting

> Open the demos via a local server (not `file://`) so ES module imports work.

## Files

```
animation-starter/
├── 2d-demo.html      # 2D animations demo (GSAP + Anime.js + Animate.css)
├── 3d-demo.html      # 3D animation demo (Three.js)
├── package.json      # Dependencies
├── package-lock.json
├── .gitignore
└── README.md
```
