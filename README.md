# Hyrdabattle
# 🐉 Hydra Battle

An action-packed HTML5 browser boss-battle game where you face off against a regenerating, multi-headed Hydra in a stone ritual arena. Built as a single, self-contained HTML file with no external dependencies required.

## 🎮 Features
- **Multi-Headed Hydra Boss**: Dodge incoming venom orbs while taking down Hydra heads one by one.
- **Regeneration & Cauterization Mechanic**: Defeated heads will regrow unless you seal the stump with a **Fire Bolt**!
- **Hero Combat Kit**:
  - **Slash** (`Space` / Click): Fast close-range sword arc to knock down Hydra heads.
  - **Fire Bolt** (`F`): Long-range fire projectile that seals stumps and stops regeneration.
  - **Dash** (`Shift`): Quick burst of speed with brief invulnerability frames to dodge venom orbs.
- **Home Page & HUD**: Clean, responsive home card with a custom SVG Hydra emblem, **How to Play** modal, persistent **High Score** (`localStorage`), **Boss HP bar**, **Head Count**, and live **Fire Bolt cooldown bar**.
- **Light & Dark Modes**: Toggle anytime between Dark Arena Mode and warm marble/parchment Light Mode (saved automatically).
- **Pause / Resume**: Hit `P`, `Esc`, or the HUD Pause button to pause, restart, or return home.
- **Desktop & Mobile Support**: Full keyboard/mouse support plus on-screen touch drag and action buttons for mobile devices.
- **Wave Progression**: Each cleared wave spawns a tougher Hydra with more heads and faster attacks.

## 🕹️ Controls
| Action | Desktop | Mobile |
| :--- | :--- | :--- |
| **Move** | `W`, `A`, `S`, `D` or Arrow Keys | Drag on screen |
| **Slash** | `Space` or Left Click | `Slash` button |
| **Fire Bolt** | `F` | `Fire Bolt` button |
| **Dash** | `Shift` | `Dash` button |
| **Pause** | `P` or `Esc` | Pause icon |

## 🚀 How to Run Locally
1. Download or clone this repository.
2. Open `hydra_battle.html` in any modern web browser (Chrome, Firefox, Edge, Safari).
3. Click **Play Battle** and survive as many waves as you can!

## 🛠️ Tech Stack
- **HTML5 Canvas** (with DPR scaling and clamped delta-time game loop)
- **CSS3** (with CSS variables for Light/Dark theming)
- **Vanilla JavaScript** (`localStorage` for High Score & theme persistence)

## 📦 Version History
- **v1.3.1** – Polish patch: improved mobile button responsiveness, wave-clear celebration particles, crisp damage-number readability, and minor input bug fixes.
- **v1.3** – Full release with Light/Dark mode, Pause menu, upgraded Hero silhouette, and polished Home Page.
- **v1.2** – Clean rebuild with DPR scaling, boss HUD bug fixes, radial-gradient arena, and hit-flash effects.
- **v1.1** – Added Dash ability, screen shake,
