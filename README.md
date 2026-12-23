# Bonsai Micrometer: Terrace Marble Arcade

A precision browser arcade game where you calibrate brass micrometer bridges, time cycling phase barriers, and prune overgrowing bonsai branch knots to guide marbles safely into the Zen Basin.

## Features

- **3 handcrafted levels**:
  - **Level 1**: Guided single micrometer calibration
  - **Level 2**: Dual micrometer bridges, cycling phase barriers, and branch knots
  - **Level 3**: Simultaneous two-marble synchronization across three micrometer arrays
- **Responsive controls**: Mouse drag, scroll wheel, touch drag/tap, and keyboard shortcuts
- **Phase barrier system**:
  - **Cyan**: Safe to pass
  - **Amber**: Caution (slows marbles)
  - **Red**: Blocked (bounces marbles and reduces integrity)

## Controls

| Action | Input |
| --- | --- |
| Adjust Node 1 | Drag / Scroll Thimble A or press `Q` / `E` |
| Adjust Node 2 | Drag / Scroll Thimble B or press `A` / `D` |
| Adjust Node 3 | Drag / Scroll Thimble C or press `Z` / `C` |
| Prune branch knot | Click or tap the knot |
| Start / Continue | Click button or press `Space` |
| Reset current level | Click `Reset` or press `R` |

## Running Locally

Open [index.html](index.html) directly in any modern web browser, or serve the folder with a local static server.

## Files

- `index.html` — Page structure and HUD layout
- `style.css` — Dark bonsai/zen theme styling and responsive layout
- `game.js` — Game loop, physics, level definitions, input handling, and canvas rendering
