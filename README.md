<div align="center">

# glassatelier

**Apple iOS 26 / macOS Tahoe Liquid Glass Component Playground & Code Exporter.**

Tune real refractive glass physics over lush wallpapers, interact with 12 iconic components live, and copy production-ready **CSS**, **Tailwind v4**, **React + Framer Motion**, or **SwiftUI `.glassEffect()`** in one click.

[![CI](https://github.com/yokelyaooooo/glassatelier/actions/workflows/ci.yml/badge.svg)](https://github.com/yokelyaooooo/glassatelier/actions/workflows/ci.yml)
[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0a84ff.svg)](https://yokelyaooooo.github.io/glassatelier/)
[![License: MIT](https://img.shields.io/badge/license-MIT-2dd4bf.svg)](./LICENSE)
[![Zero Build](https://img.shields.io/badge/runtime%20deps-0-34d399.svg)](./package.json)

**[🚀 Open Live Studio](https://yokelyaooooo.github.io/glassatelier/)** · **English** · [简体中文](./README.zh-CN.md)

</div>

---

<div align="center">
  <img src="./assets/hero-tahoe.png" alt="glassatelier Stage Showcase over Tahoe Dusk" width="100%" />
</div>

<br />

## Live Demo & Motion

<div align="center">
  <img src="./assets/demo.gif" alt="glassatelier interactive wallpaper switching, refraction tuning, and SwiftUI export" width="100%" />
</div>

---

## Highlights

- **Real Optical Liquid Glass Physics** — multi-layer `backdrop-filter: blur() saturate()`, specular top-edge rims, chromatic edge sheen, dual ambient/contact shadows, and a toggleable **SVG `<feTurbulence>` + `<feDisplacementMap>` edge-refraction filter**.
- **6 Swappable Procedural Wallpapers** — *Tahoe Dusk*, *Cupertino Daylight*, *Coastal Aurora*, *Kyoto Maple*, *Gallery Marble*, and *Prismatic Studio* (zero external image downloads).
- **12 Interactive Components + Stage Showcase** — Floating Dock (with magnification hover), Dynamic Media Player (working equalizer & scrub bar), Spotlight Search, Weather Widget, Notification Stack, Segmented Control, Chat Composer, Bento Profile Card, Liquid Range Slider, Nav Bar, Context Menu, and Action Sheet.
- **1-Click Code Exporter (6 Targets)** — live-generated **Pure CSS**, **Tailwind v4** (`@theme` / `@utility`), **React + Framer Motion**, **SwiftUI (`.glassEffect()`)**, **Flutter (`BackdropFilter`)**, and **Jetpack Compose (`Surface` + blur)**.
- **Custom Photo Upload & Shareable Recipe Links *(v1.1)*** — drop any local wallpaper photo (never uploaded!) to test glass over your own desktop/iPhone background, and click **Share** to copy a URL hash encoding your exact material physics.
- **5 Curated Material Presets** — *Clear Ice*, *Frosted Tahoe*, *Smoked Obsidian*, *Rose Quartz*, and *Ultra Subtle*.
- **Zero Build, Zero Runtime Deps** — pure ES modules, CSS, and HTML5. Open `index.html` offline or launch on GitHub Pages.

## Screenshots

<table>
  <tr>
    <td width="50%">
      <img src="./assets/light-cupertino.png" alt="Cupertino Daylight Light Liquid Glass" width="100%" />
      <p align="center"><sub><strong>Cupertino Daylight</strong> — luminous light-mode Liquid Glass</sub></p>
    </td>
    <td width="50%">
      <img src="./assets/exporter-aurora.png" alt="SwiftUI glassEffect exporter over Coastal Aurora" width="100%" />
      <p align="center"><sub><strong>Code Exporter</strong> — live SwiftUI <code>.glassEffect()</code> output</sub></p>
    </td>
  </tr>
</table>

## Run Locally

```bash
git clone https://github.com/yokelyaooooo/glassatelier.git
cd glassatelier
# Serve locally (ES modules require HTTP)
python -m http.server 8080
# Run unit tests (Node >= 20)
npm test
```

## Contributing & License

Contributions welcome — new wallpapers, components, presets, and export targets (Flutter / Jetpack Compose / CSS Houdini) are great PR ideas. See [CONTRIBUTING.md](./CONTRIBUTING.md).

[MIT](./LICENSE) © 2026 [yokelyaooooo](https://github.com/yokelyaooooo)
