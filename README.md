<div align="center">

<img src="./assets/banner.svg" width="100%" alt="NEON FIGHTER — A neon mobile action game in the browser" />

# 🔥 NEON FIGHTER

**A neon mobile action game in the browser**

![JavaScript](https://img.shields.io/badge/JavaScript-Game-F7DF1E?style=for-the-badge&logo=javascript&logoColor=white)
![Canvas](https://img.shields.io/badge/Canvas-Rendering-e879f9?style=for-the-badge)
![Mobile](https://img.shields.io/badge/Mobile-First-7c3aed?style=for-the-badge)
![Web Audio](https://img.shields.io/badge/Web%20Audio-Music-db2777?style=for-the-badge)

**[Features](#features)** · **[Architecture](#architecture)** · **[Quick Start](#quick-start)** · **[Roadmap](#roadmap)** · **[Ecosystem](#ecosystem)**

</div>

---

> بازی اکشن موبایلی نئونی با جوی‌استیک مجازی، موج دشمن، باس غول‌پیکر، سه سلاح و ارتقای روگ‌لایک — مستقیم داخل مرورگر گوشی.

<a id="features"></a>

## ✨ Features

| | |
|---|---|
| 🕹️ Virtual joystick | Touch controls with auto-aim shooting |
| 👾 Six enemy types | Waves that escalate with three difficulty levels |
| 👹 Boss every 5 waves | The Purple Titan and cinematic fights |
| 🔫 Three weapons | Dash, jump, EMP nova and weapon switching |
| 🎲 Roguelike upgrades | Choose your build after every wave |
| 🎵 Music & haptics | Synthesized soundtrack and mobile vibration |

<a id="architecture"></a>

## 🏗️ Architecture

```mermaid
flowchart LR
    J[Joystick + Buttons] --> G[Game Loop]
    G --> E[Enemy Waves & Boss]
    G --> W[Weapons & Upgrades]
    G --> H[HUD · Combo · Minimap]
    G --> A[Web Audio + Vibration]
```

<a id="quick-start"></a>

## 🚀 Quick Start

```bash
git clone https://github.com/reezaya2009k-ui/neon-fighter.git
cd neon-fighter
# open index.html on phone or desktop
```

<a id="roadmap"></a>

## 🗺️ Roadmap

- [ ] New arenas and enemy families
- [ ] Daily challenge mode
- [ ] Unlockable fighters and skins
- [ ] Online leaderboard

<a id="ecosystem"></a>

---

<div align="center">

### Part of one connected ecosystem

[PERSIAN NEXUS AI](https://github.com/reezaya2009k-ui/persian-nexus-ai) ·
[Fighter Empire](https://github.com/reezaya2009k-ui/fighter-empire) ·
[GLOBAL DOMINION](https://github.com/reezaya2009k-ui/global-dominion-rise-of-nations) ·
[CS & AI Platform](https://github.com/reezaya2009k-ui/cs-ai-learning-platform) ·
[AI BUSINESS OS](https://github.com/reezaya2009k-ui/ai-business-os) ·
[Neon Fighter](https://github.com/reezaya2009k-ui/neon-fighter) ·
[Counter: Desert Ops](https://github.com/reezaya2009k-ui/counter-desert-ops)

**Built by Mohammad Javad** · [Stay connected on Telegram: @Mmd_9946](https://t.me/Mmd_9946)

<sub>Real over decorative — working systems, clean interfaces, honest limits.</sub>

</div>

## Protocol constants

Protocol metadata lives in `src/constants.js` and is mirrored inline in the
standalone `index.html` for offline use. The page exposes the frozen
`window.NEON_FIGHTER_CONSTANTS` object and protocol data attributes for save
compatibility checks and diagnostics. `PROTOCOL_UPGRADE_FREQUENCY = 7200`
documents a two-hour review cadence, not an automatic upgrade.
