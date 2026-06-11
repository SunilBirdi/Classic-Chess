# ⚡ CYBER CHESS 2-PLAYER ⚡

An immersive, neomorphic cyberpunk arcade chess matrix built purely using vanilla web technologies. This application features high-fidelity glassmorphism aesthetics, reactive neon particle fields, and a custom rule validation engine supporting international tournament standards.

[![HTML5 Badge](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3 Badge](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript Badge](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-39ff14?style=for-the-badge)](https://opensource.org/licenses/MIT)

---

## 🕹️ Core Game Features

* **Tournament Standard Rules Engine:** Fully integrated verification logic for specialized moves:
    * **Castling:** Kingside and Queenside validation (safeguarded by piece movement history trackers).
    * **En Passant:** Real-time adjacent pawn leap interception mapping.
    * **Pawn Promotion:** Automatic transformation vectors into Queens upon crossing the grid threshold.
* **Premium Visual Assets:** * **Dynamic Dual-Halo Engine:** Light pieces glow with radiant ice-blue rays (`#00f2fe`), while dark pieces emit neon-magenta auras (`#ff4757`).
    * **Glassmorphic Geometry:** Ultra-smooth 3D transform lifting vectors applied to cursor hover matrices.
    * **Atmospheric Drift:** Layered CSS ambient gas animations operating dynamically in the background layer.

---

## 📂 Repository File Tree

```text
chess-game/
│
├── public/                 # Client-facing deployment files
│   ├── css/
│   │   └── styles.css       # Neomorphic theme sheets, animations & grid layouts
│   ├── js/
│   │   └── script.js        # Matrix rules engine and UI renderer
│   └── index.html           # Document DOM skeleton framework
│
└── README.md               # Project documentation data
