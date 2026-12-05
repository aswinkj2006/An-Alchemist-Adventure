<div align="center">
  <img src="assets/readme/hero.svg" alt="An-Alchemist-Adventure banner" width="100%" />

  # An-Alchemist-Adventure

  **The Alchemist's Apprentice — an interactive browser-based chemistry puzzle game**

  [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
  [![HTML5](https://img.shields.io/badge/HTML5-Single%20File-orange.svg)](index.html)
  [![Last Commit](https://img.shields.io/github/last-commit/aswinkj2006/An-Alchemist-Adventure)](https://github.com/aswinkj2006/An-Alchemist-Adventure/commits/main)
</div>

---

## Overview

**An-Alchemist-Adventure** (*The Alchemist's Apprentice - Tower of Elements*) is a self-contained single-file web game that turns balancing chemical equations into a fantasy alchemy puzzle. Players climb five themed tower floors by dragging or clicking the exact stoichiometric ratio of reagents into a cauldron to brew solutions.

<!-- TODO: add screenshot of main cauldron gameplay screen -->

## Features

- **Five Tower Floors**:
  1. **Chamber of Rust** — Acid-base rust removal (`Fe₂O₃ + 6HCl → 2FeCl₃ + 3H₂O`)
  2. **Hall of Neutralization** — pH balancing (`HCl + NaOH → NaCl + H₂O`)
  3. **Crystalline Cavern** — Precipitation (`AgNO₃ + NaCl → AgCl + NaNO₃`)
  4. **Furnace of Combustion** — Hydrocarbon combustion (`CH₄ + 2O₂ → CO₂ + 2H₂O`)
  5. **Synthesis Sanctum** — Gas synthesis (`2H₂ + O₂ → 2H₂O`)
- **Ten Chemical Reagents**: `Fe₂O₃`, `HCl`, `NaOH`, `NaCl`, `AgNO₃`, `CH₄`, `O₂`, `H₂`, `H₂O`, and `CO₂`.
- **Interactive Cauldron**: Drag-and-drop or click ingredients, view the live formula, and brew or reset.
- **Built-in Guide & HUD**: Tracks player level, essence, crystals, achievements, floor unlocks, and contextual hints.
- **Keyboard Shortcuts**: `Enter` to brew, `Esc` or `Ctrl+C` (or double-click the cauldron) to clear.

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| Markup & Layout | HTML5 (`index.html`) |
| Styling & Typography | Vanilla CSS3 + Google Fonts (`Cinzel`, `Crimson Text`) |
| Game Logic | Vanilla JavaScript (DOM, HTML5 Drag & Drop) |

## Getting Started

No build tools or package manager are required.

```bash
git clone https://github.com/aswinkj2006/An-Alchemist-Adventure.git
cd An-Alchemist-Adventure
```

Open `index.html` directly in any modern web browser, or serve it locally:

```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

## Project Structure

```text
An-Alchemist-Adventure/
├── index.html          # Complete game UI, CSS animations, and JS logic
├── LICENSE             # MIT License
└── assets/readme/      # README banner SVG
```

## License

This project is licensed under the [MIT License](LICENSE).

## Author

**Aswin K J** — [@aswinkj2006](https://github.com/aswinkj2006)
