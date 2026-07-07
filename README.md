# VOLTA — EV Landing Page

A cinematic, single-page concept site for a fictional electric vehicle: the **Volta One**. Built with pure HTML, CSS, and JavaScript. No frameworks. No build tools. Just a fast, interactive experience.

![Status](https://img.shields.io/badge/status-live-brightgreen)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

---

## ✨ Overview

VOLTA is a demo landing page for an electric car brand. It blends bold design with real interactivity: a rotating 3D hologram car, a live range calculator, a drag-to-rotate configurator, and a working reservation form.

The look is dark, futuristic, and precise. Graphite background. Ionized-violet and charge-amber accents. Monospace data readouts, like something out of a spec sheet.

## 🎯 Features

- **3D holographic car** — A CSS/SVG car model that rotates in 3D space, built from stacked faces (front, back, top, sides)
- **Scroll-scrub animation** — The car spins as you scroll through the features section, syncing rotation to scroll progress
- **Live range calculator** — Adjust daily distance and battery %, get instant range, trip, and day estimates
- **Interactive configurator** — Pick a color, wheels, and trim. Drag the car to rotate it. Price updates live
- **Trim comparison table** — Side-by-side specs for all three trims: Volt, Volt Pro, Volt Max
- **Charging network map** — SVG map with pulsing station markers and a live station list
- **Reserve form with validation** — Name, email, and ZIP checks, deposit selector, and a success state — all client-side
- **Scroll-aware navigation** — Nav bar background shifts as you scroll
- **Fully responsive** — Works cleanly across desktop, tablet, and mobile
- **Zero dependencies** — No React, no jQuery, no build step. Open the file and it runs

## 🛠️ Built With

| Layer | Technology |
|-------|-----------|
| Structure | HTML5 |
| Styling | CSS3 (custom properties, 3D transforms, gradients, animations) |
| Interactivity | Vanilla JavaScript (Pointer Events, scroll listeners, DOM generation) |
| Fonts | Google Fonts — Space Grotesk, Inter, JetBrains Mono |

## 📂 Project Structure

```
├── volta-ev-landing.html   # Everything lives here — markup, styles, and script
└── README.md               # You're reading it
```

## 🚀 Getting Started

No installation needed. This project runs anywhere.

1. Clone the repo:
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```
2. Open the folder:
   ```bash
   cd your-repo-name
   ```
3. Open `volta-ev-landing.html` in your browser. That's it.

## 🖥️ Sections

- **Hero** — Brand intro with the rotating hologram car
- **Features** — Scroll-driven storytelling, car rotates as you read
- **Configurator** — Build your own Volta One: color, wheels, trim
- **Compare** — Volt vs. Volt Pro vs. Volt Max, spec by spec
- **Charging** — Supercharge network map and nearby stations
- **Reserve** — Live order summary and a validated reservation form

## 🧮 How the Range Calculator Works

The calculator estimates usable range from a fixed EPA baseline (420 mi), then adjusts it by:

- **Battery %** — scales range linearly with charge level
- **Driving style** — Efficient, Balanced, or Spirited, each with its own multiplier
- **Climate** — Mild vs. extreme weather, since cold and heat both eat into range

It then works out how many daily trips you'd get per full charge.

## 🎨 Design Notes

The palette runs on near-black graphite (`#0A0C0E`), ionized violet (`#B98CFF`), and charge amber (`#FFB86B`). Space Grotesk carries the big display type, Inter handles body copy, and JetBrains Mono adds a technical, data-sheet feel to labels and numbers.

## ⚠️ Note

This is a **concept/demo project**. The reserve form does not send data anywhere — it's a front-end-only simulation, and no payment is processed.

---

<p align="center">Designed to feel like the future, built with today's web ⚡</p>
