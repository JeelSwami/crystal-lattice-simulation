# Crystal Lattice Simulator

![HTML5](https://img.shields.io/badge/HTML5-drag%20%26%20drop-e34f26)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla%2C%20zero%20dependencies-f7df1e)
![CSS3](https://img.shields.io/badge/CSS3-grid%20layout-264de4)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)
[![License](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey)](LICENSE)

**Deployed at: [jeelswami.github.io/crystal-lattice-simulation](https://jeelswami.github.io/crystal-lattice-simulation/)**

## What is this?

An interactive single-page simulation of why NaCl ions alternate in the rock-salt structure. You build a 2D cross-section of a sodium chloride (NaCl) crystal by dragging ions onto a lattice grid, and the app scores the stability of your arrangement in real time.

![The simulator with a completed NaCl lattice: alternating Na+ and Cl- ions on the 3x3 grid and a lattice energy readout of -42 eV](screenshot.png)

## Why did I build it?

Ionic crystal structure is usually taught with static diagrams, but the reason NaCl adopts the rock-salt structure is an energy argument, and energy arguments make more sense when you can experiment with them. Placing ions by hand and watching the energy change shows why opposite charges alternate.

## The physics

- Ionic bonding and crystal structure. Solids adopt the arrangement that minimizes total energy. The simulator replicates the cubic rock-salt configuration, where Na+ cations and Cl- anions alternate on the lattice.
- Coulombic lattice energy. Stability is scored with fixed nearest-neighbor terms: -3.5 for each adjacent pair of opposite ions and +2.5 for each adjacent pair of identical ions. The values are illustrative and labeled eV. The dashboard reports the running total as you place each ion and labels the arrangement as unstable (E > 0) or stable (E < 0).

## How do I run it?

Use the live version linked above, or run it locally:

```bash
git clone https://github.com/JeelSwami/crystal-lattice-simulation.git
open crystal-lattice-simulation/index.html
```

It needs no build step or dependencies and runs in any desktop browser.

## Features

- Drag and drop. Drag unlimited ions from the supply bin into grid positions, using native HTML5 drag-and-drop.
- Energy readout. Each placement updates the lattice energy and the stability message.
- Clear and retry. Reset the lattice to test other arrangements, including unstable ones.

## Key technologies

Vanilla JavaScript, HTML5 and CSS3. The drag-and-drop handling and the nearest-neighbor energy calculation are in `index.html`, with no external dependencies.

## Project structure

```text
├── index.html      # Simulator layout, interface, and physics engine
├── style.css       # Grid layout and ion styling
├── screenshot.png  # README preview
└── README.md
```

## License

[CC BY-NC 4.0](LICENSE): free for personal study, teaching and non-commercial use with attribution to [Jeel Swami](https://github.com/JeelSwami).
