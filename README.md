# OpenRCT2 RGB Chroma

A real-time **60 FPS Rainbow RGB Chroma FX** plugin for [OpenRCT2](https://openrct2.io) that synchronizes roller coaster trains, track structures, water palettes, shop stalls, guest items, and staff uniforms with minimal performance overhead.

---

## 🌟 Credits & Acknowledgements

* **Author & Project:** Created by **[ReaLFoxy](https://github.com/ReaLFoxy)**.
* **AI Coding Assistance:** Developed with **Google Gemini 3.8 Flash (High)**.

---

## ⚙️ How It Works

**RGB Chroma** animates park color palettes in real time at **60 FPS** while automatically capturing a pre-RGB snapshot so you can step, pause, commit colors permanently, or restore original ride and water schemes.

### Animation & Control Pipeline

1. **Dual Animation FX Modes:**
   * **Smooth Breathing RGB:** 32-step serpentine traversal across OpenRCT2's native color palette grid for organic transitions without harsh jumps.
   * **Classic Rainbow Spectrum:** 9-step high-contrast spectrum rotation.
2. **Intelligent Vehicle Styling:**
   * **Per Car (Rainbow Cars):** Colors shift dynamically backward along the train from car to car across any train length (`1` to `N` cars).
   * **Per Train (Distinct Trains):** Each train cycles with a harmonized phase offset.
   * **All Same (Synchronized):** Applies a unified color cycle across the entire ride.
   * **Automatic In-Game Sync:** Synchronizes OpenRCT2's internal `vehicleColourSettings` (`type: 6`) to match the selected mode.
3. **Multi-Target Coverage:**
   * **Vehicles:** Roller coaster trains, tracked rides, and flat rides (Carousel, Ferris Wheel, Enterprise, Top Spin, Launched Freefall, etc.).
   * **Tracks & Ride Structures:** Synchronized Main and Alt 1–3 schemes across coaster tracks, towers, and ride frames, with a 2-step staggered phase delay per alt slot.
   * **Water Bodies (RGB Chroma Cycle):** 1:1 lockstep water palette cycling across all 32 steps in Breathing mode or 9 spectrum colors in Classic mode.
   * **Balloons & Shops:** Real-time transitions for guest balloons, umbrellas, and stall merchandise sprites (Balloon, Souvenir, Hat, T-Shirt Stalls, Information Kiosks, and facilities).
   * **Guests & Staff Clothes:** Synchronized guest shirts and hats alongside Handyman, Mechanic, and Security Guard uniforms.
4. **Direct In-Memory Updates & Controls:**
   * **Direct `car.colours` Updates:** Bypasses game action queue bottlenecks for moving coaster cars and guest items.
   * **`< Prev Step` / `Next Step >` Navigation:** Automatically pauses animation and steps one palette tick backward or forward for color inspection.
   * **Apply Current as Permanent:** Commits the current RGB palette combination (including multi-car/train vehicle schemes and water color) into the park save permanently.
   * **Stop RGB (Keep Colors) / Restart RGB:** Freezes or resumes the animation without reverting colors.
   * **Stop RGB & Restore Colors:** Restores rides, tracks, and water back to their captured baseline snapshot.
   * **Speed Presets:** `Slow (Chill Wave)`, `Normal (Classic Chroma)`, and `Fast (Hyper Gamer RGB)`.

---

## 🚀 Features in v1.1.0

* **Synchronized 32-Step Water RGB Cycle:** Added lockstep palette cycling with 32 bundled custom water JSON objects (`openrct2.water.chroma_00` ~ `_31`), graceful vanilla fallback, and automatic `.park` save embedding.
* **Frame-by-Frame Step Navigation:** Added `< Prev Step` and `Next Step >` buttons with automatic pause on manual stepping.
* **Enhanced Permanent Apply & Bug Fixes:** Fixed multi-car `Per Car` and `Per Train` color collapse in `applyCurrentPermanent`, removed high-frequency storage writes from the animation loop, and improved FlexUI reactivity.

---

## 📝 TODO

- [x] **First Release (`v1.0.0`) & Water RGB Update (`v1.1.0`)**
- [ ] **Scenery & Architecture Color Synchronization**
  - Synchronize recolorable scenery elements (walls, roofs, fences, geometric blocks, path banners, and decorative objects) with ride and water color waves.
- [ ] **Enhanced Snapshot & Restore Engine**
  - Add persistent restoration tracking for transient entities (guest clothing and stall merchandise) when stopping RGB mode.

---

## 📥 Installation

1. Download **`openrct2-rgb-chroma-v1.1.0.zip`** (recommended, includes water objects) or standalone **`rgb-chroma.js`** from [GitHub Releases](https://github.com/ReaLFoxy/openrct2-rgb-chroma/releases). Repository copies are also available in [`dist/`](./dist/rgb-chroma.js) and [`objects/`](./objects/).
2. Place the files into your OpenRCT2 user directory:
   * **Plugin script (`dist/rgb-chroma.js`)** → OpenRCT2 `plugin` folder:
     * **Windows:** `Documents\OpenRCT2\plugin\`
     * **macOS:** `~/Library/Application Support/OpenRCT2/plugin/`
     * **Linux:** `~/.config/OpenRCT2/plugin/`
   * **Custom water objects (`objects/*.json`)** → OpenRCT2 `object` folder:
     * **Windows:** `Documents\OpenRCT2\object\`
     * **macOS:** `~/Library/Application Support/OpenRCT2/object/`
     * **Linux:** `~/.config/OpenRCT2/object/`
   *(If you download the release ZIP, extract its `plugin/` and `object/` folders directly into your `OpenRCT2/` user directory.)*
3. Launch OpenRCT2 and open **RGB Chroma** from the top map menu dropdown.

---

## 🛠️ Development & Building from Source

### Prerequisites

* [OpenRCT2](https://openrct2.io) v0.4.0 or newer.
* [Node.js](https://nodejs.org/) (v18+) and `npm`.

### Build & Run

```powershell
# Clone the repository
git clone https://github.com/ReaLFoxy/openrct2-rgb-chroma.git
cd openrct2-rgb-chroma

# Install dependencies
npm install

# Build production bundle (outputs to dist/rgb-chroma.js)
npm run build

# Build development bundle directly to your OpenRCT2 plugin folder
npm run build:dev

# Watch mode for active development
npm start
```

---

## 🔧 Troubleshooting

| Symptom / Question | Explanation / Action |
| --- | --- |
| Custom water objects not installed | Core 60 FPS RGB effects (rides, tracks, guests, stalls, staff) work normally with zero crashes; water stays on its vanilla palette. |
| Sharing `.park` saves with other players | OpenRCT2 embeds loaded custom water objects inside `.park` files when locked via **Apply Current as Permanent**, so other players see them without separate installation. |
| Guest/staff clothes do not fully revert on restore | Known entity lifecycle and in-memory palette limitation for transient entities; tracks, ride vehicles, and water palettes restore normally. |

---

## 📄 License

This project is licensed under the [MIT License](./LICENSE).  
Copyright (c) 2026 ReaLFoxy & Contributors.
