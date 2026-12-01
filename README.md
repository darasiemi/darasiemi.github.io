# darasiemi.github.io

Oluwadara Adedeji's personal academic website — live at [darasi.me](https://darasi.me), hosted through the `darasiemi.github.io` GitHub Pages repository.

**Designed by Oluwadara Adedeji.** Built on top of the [al-folio](https://github.com/alshedivat/al-folio) Jekyll theme by Maruan Al-Shedivat et al., which provides the base layout system, publication rendering (via Jekyll Scholar), responsive image pipeline, and overall academic-site plumbing. The visual direction, custom sections, and interactive elements are my own.

## Design highlights

Custom work layered on top of the base al-folio theme:

- **Hero** — Oversized name + portrait, a live-status strip, and a logo wall of institutions, over a backdrop of grid lines and soft green radial glows (desktop) that redistribute into vertical bands on mobile.
- **Three-part About page** — Research, community work, and engineering each have their own section, with publications and education alongside the research.
- **Photo coverflow** — A Swiper-powered 3D cover-flow carousel of personal and professional moments, with click-and-drag on desktop and touch swipe on mobile.
- **Achievement strip** — Animated counters for publications, modules taught, cloud certifications, and youth impacted.
- **Section-aware backgrounds** — The hero uses grid lines and soft green glows, while the research section has a warm paper tone and the other sections use subtle dividers.
- **Footer signature** — Hand-signed "Darasimi" wordmark credit, with a hand-drawn heart standing in for the dot on the final "i".
- **Dark + light themes** everywhere — every custom treatment themes correctly.

## Local development

The repository is set up for Docker-based local development, which matches the production CI environment and sidesteps native Ruby/ImageMagick setup:

```bash
docker compose pull
docker compose up
```

Then open [http://localhost:8080](http://localhost:8080). Live reload is enabled.

For a native Jekyll setup (unsupported but documented), see [`INSTALL.md`](INSTALL.md).

## Repository guide

A detailed guide for coding agents and future contributors is in [`AGENTS.md`](AGENTS.md) (also referenced by `CLAUDE.md`). It covers architecture, editing conventions, validation, and CI/deployment notes.

## Credits

- **Design & customization** — [Oluwadara Adedeji](https://darasi.me)
- **Base theme** — [al-folio](https://github.com/alshedivat/al-folio) by [Maruan Al-Shedivat](https://maruan.alshedivat.com) and contributors
- **Fonts** — Bricolage Grotesque, Geist Mono, Instrument Sans
- **Icons** — Tabler Icons, Font Awesome
- **Carousel** — [Swiper](https://swiperjs.com)
- **Scroll animations** — [GSAP](https://greensock.com/gsap)

## License

Site content (text, images, publications) is © Oluwadara Adedeji. The theme code remains MIT-licensed, inheriting from al-folio — see [`LICENSE`](LICENSE).
