# Dari Nol | Business Management Simulator

**An Indonesian-language adaptation of [Founder's Way](https://github.com/tobeficv/founders-way), a 3D entrepreneurship simulation originally developed by Felipe Callejas.**

Dari Nol explores business education through interactive decision-making. Players start with a small business and manage their resources as they develop a product, attract customers, hire employees and expand operations.

[Play the game (once GitHub Pages is configured)](https://dawgselmo651.github.io/dari-nol/)

## Core simulation features

- Product development, business idea validation and pricing
- Marketing campaigns, sales and customer satisfaction
- Cash flow, revenue, operating costs and financing
- Recruitment, staff productivity and team management
- Interactive 3D office expansion and furniture placement
- Multiple business models and difficulty settings
- Local save progress and educational guidance

## Portfolio focus

This adaptation presents Indonesian localization and a redesigned business-management interface under the name Dari Nol. The original game engine, simulation mechanics and underlying open-source code are credited to their upstream developers. The project connects entrepreneurship, marketing, financial management, human resources and strategic decision-making with interactive digital learning.

## Technology

HTML, CSS, vanilla JavaScript, Three.js (r128), WebGL and browser LocalStorage. Three.js and Google Fonts are loaded over the internet. No backend or account is required. Analytics from the upstream game is disabled in this edition.

## Run locally

Clone or download this repository and serve its root directory with a static HTTP server, for example:

```sh
python -m http.server 8000
```

Open http://localhost:8000 in a WebGL-capable browser. Internet connectivity is needed for the externally loaded dependencies.

## Credits and license

- Dari Nol adaptation / UI edition: **Dawgs.elmo**
- Original game: **Founder's Way**, copyright 2026 Felipe Callejas and upstream contributors.
- Code and modified work: **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE](LICENSE) and the [upstream license](https://github.com/tobeficv/founders-way/blob/main/LICENSE).
- Third-party notices: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- This is an independent adaptation, not an official or endorsed version of Founder's Way.

See [CHANGELOG.md](CHANGELOG.md) for publication-preparation changes. The simulation is an educational approximation, not financial, tax or legal advice. Full browser and gameplay regression testing remains to be completed.
