# 🐉 My First GitHub Project: DRACARYS — An Open World Dragon Flying Game

![Three.js](https://img.shields.io/badge/Three.js-r128-black?logo=three.js)
![WebGL](https://img.shields.io/badge/WebGL-3D%20Open%20World-orange)
![HTML5](https://img.shields.io/badge/Single%20File-HTML5%20%2F%20JS-blue)
![Status](https://img.shields.io/badge/Playable-In%20Browser-brightgreen)

**Created by Krishna Gautam**

Welcome to my very first GitHub project! **DRACARYS** is a 3D open-world dragon flying and survival game built from scratch in a single self-contained HTML file using **Three.js**, **WebGL**, **custom GLSL shaders**, and the **Web Audio API**. No downloads, no installs—just open it in your browser and take flight!

---

## 🌍 Explore a 4-Direction 3D Open World

The world uses a **49-chunk streaming grid** paired with a permanent **7,200m Macro-LOD terrain** so distant peaks never vanish:

* **⛰️ Center Start — Waterfall River Mountain:** Begin perched high on a flat mountain plateau overlooking a **740m cascading waterfall** and an emerald river canyon.
* **❄️ North — Frozen Ice & Volcanic Peaks:** Soar past snow-capped mountains, glowing magma-veined **Volcanic Lava Mountains**, and rounded fissured limestone monoliths.
* **🏰 East — Medieval Citadel & Town:** Discover a **2.2× scaled Medieval Castle**, a sprawling **260+ building walled town**, and a twin-spire **Gothic Cathedral**.
* **🌲 South — Amazon Rainforest & Ancient Ruins:** Fly through towering **physics-falling & flammable 3D trees**, a **Tulip Meadow**, **Ancient Stone Temple Ruins**, and a **Stepped Table Plateau**.
* **🌊 West — Mirror Open Ocean:** Glide above layered `sin()` ocean waves and coastal sea stacks.

---

## 🔥 Core Gameplay & Features

* **Run-to-Fly & Seamless Landing:** Hold **`W + Shift`** on land (or leap off a mountain cliff) to take off into full 3D flight; descend gently onto any mountain or valley to land automatically.
* **🔥 Random Burn-Zone Missions:** Follow the glowing orange sky-beacon on your live **Radar Mini-Map** and burn trees in the target zone to level up your **Dragon Power**, **Fire Rate**, and **Max Shield HP**.
* **☄️ Space Meteor Wave Protection:** Blazing, jagged space rocks streak down from the front sky—dodge them mid-air or shatter them with **Dracarys Dragonfire (`Space`)** to survive waves and build your **`🏆 Wins`** log.
* **🐉 Living World & Atmosphere:** Cycle between **Sunset, Day, Night, and Dawn (`T`)**, fly alongside **6 autonomous roaming AI dragons**, trigger **spreading wildfires**, and unleash a **2-phase pull-back → forward-lunge** dragonfire blast or **Sonic Apex Roar (`R`)**.
* **🎵 Synthesized Audio Engine:** Energetic drum & bass BGM plays at **100% on the intro screen** and smoothly lowers to **70% in-game**, with separate **`🎵 BGM`** and **`🔊 SFX`** toggles.

---

## 🕹️ Controls

| Key / Input | Action |
| :--- | :--- |
| **`W / A / S / D`** or **Arrow Keys** | Walk/Turn on land • Dive/Climb & Bank in flight |
| **`W + Shift`** | Sprint on land → **Run-to-Fly Takeoff** • Power-Flap in air |
| **`Space`** or **Fire Button** | Breathe **Dragonfire** (ignites trees & shatters meteors) |
| **`R`** | **Apex Roar** + 3D Sonic Air-Blast |
| **`Enter`** | Launch a **Space Meteor Wave** anytime |
| **`T`** | Cycle **Sunset / Day / Night / Dawn** |
| **`C`** | Switch Camera (**Chase POV** ↔ **Over-Back Rider POV**) |
| **`H`** | Warp back to **Waterfall River Mountain** |
| **`X`** | Sit / Stand while grounded |
| **`B` / `M`** | Toggle **BGM Music** • Toggle **Main SFX** |
| **Mouse Drag** | Free-orbit camera *(Double-click to reset)* |

---

## 🛠️ Built With

* **HTML5 & Tailwind CSS** — Responsive glassmorphism HUD & mobile touch controls
* **Three.js (r128) & GLSL Shaders** — Custom triplanar terrain, mirror `sin()` ocean, waterfall, and volumetric fire/smoke/ember particle shaders
* **Web Audio API** — Synthesized BGM, wingbeats, footsteps, timber-cracking trees, explosions, and dragon roar
* **Poly Haven CC0 1K PBR Textures** — Auto-streamed rock, grass, snow, bark, and castle stone maps

---

## 💬 Feedback & Reviews

Since this is my **first GitHub project**, I would love your honest feedback, bug reports, and ideas for future updates!
* Open an **[Issue](../../issues)** on this repository to share a review, report a bug, or suggest a new feature.
* If you enjoyed flying around the world, please leave a **⭐ Star** on this repository!