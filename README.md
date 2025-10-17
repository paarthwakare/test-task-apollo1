# Normal Water Bottle — Demo Web App

## Overview
This is a single‑file web app that showcases a “Normal Water Bottle” product alongside a lightweight hydration tracker.

Highlights:
- Interactive 3D‑style SVG bottle preview with animated waves and adjustable fill level.
- Size and color selection with dynamic price updates.
- Accent theme synced across the bottle, UI, and progress ring.
- Hydration tracker with daily goal, quick add buttons, undo, and persistence via localStorage.
- Fully responsive and runs with no external libraries or assets.

## Setup
No build tools are required.

1. Download the repository files.
2. Open index.html in any modern browser.

Everything is embedded (HTML/CSS/JS), so it works offline.

## Usage
- Choose a size (500 ml, 750 ml, or 1 L) to update pricing.
- Pick a color swatch or tap “Accents” to cycle themes.
- Adjust the “Preview Fill” slider to visualize water level inside the bottle.
- Click “Add to cart” to see a confirmation toast (demo only).
- Click “Save look” to store your bottle configuration locally.
- Hydration tracker:
  - Set your daily goal.
  - Use quick add buttons to log water; use Undo to revert the last add.
  - The circular ring shows progress, and all values are saved automatically.
  - Reset clears today’s consumption.

If this is Round 2 later, this section will describe improvements.