# ⚡ [REBOUND OVERDRIVE]

**Fast-paced physics ricochet arcade — easy to learn, brutal to master. Lightweight.**

A fast-paced, single-file **Synthwave Slingshot & Ricochet Arcade Game** built with pure HTML5 Canvas 2D, Vanilla JavaScript, and a real-time Web Audio API procedural synthesizer.

Drag anywhere to trigger **Bullet-Time Slow Motion**, aim your trajectory off neon arena walls, recharge mid-air jumps on every wall rebound, and smash through energy barriers at overdrive speed.

---

## 🎮 Live Demo & Repository

* **Play Live (GitHub Pages):** https://ahmadjawadtech-netizen.github.io/REBOUND-OVERDRIVE/
* **GitHub Repository:** https://github.com/ahmadjawadtech-netizen/REBOUND-OVERDRIVE
* **Zero Dependencies:** Entire game—physics engine, AI demo bot, procedural wave generator, UI state machine, and synthwave soundtrack—lives inside a single `index.html` file.
* **Run Locally:** Simply open `index.html` in any modern desktop or mobile browser. No build step, bundler, or local server required.

---

## 🕹️ Game Modes

* **Campaign Mode** — structured, multi-level progression across 15 sectors with a rising difficulty curve and clear milestones (`SCORE`, `SMASH BLOCKS`, and `SURVIVE WAVES`).
* **Endless Mode** — pure high-score arcade survival, intensity ramping infinitely until you slip.

Dynamic difficulty scaling across 3 tiers (**Chill** / **Overdrive** / **Nightmare**) balances casual and hardcore players alike:

* **CHILL (EASY):** Relaxed scroll speed, wider safe lanes, lower smash speed threshold, and a starter plasma shield.
* **OVERDRIVE:** Intended arcade balance and pacing.
* **NIGHTMARE:** High-speed vertical climb, dense moving blockers, and `1.5x` score multiplier.

---

## ✨ Key Features

* **Bullet-Time Slingshot Physics:** Touch/drag anywhere to slow time (`12%–22%` speed) with a real-time multi-bounce trajectory preview.
* **Wall-Rebound Jump Recharge:** Your air-jump recharges every time you bank off the left or right arena walls—rewarding high-angle trick shots and wall chains.
* **Speed-Threshold Block Smashing:** Reach overdrive velocity (`SMASH POWER!`) to shatter cyan energy blocks for escalating combo multipliers (`up to x25`), screen shake, and shockwave bursts.
* **Built-In Auto-Play Demo Mode:** Includes an autonomous AI player (`AUTO-PLAY DEMO` on the title screen or `AUTO` toggle in the HUD) for attract-loop showcases and clean screen recordings. Tap/click anywhere during demo mode to seamlessly take over manual control.
* **Neon Garage & Persistent Save:** Spend collected coins in `localStorage` to unlock and equip custom **Ball Cores**, **Plasma Trails**, and **Impact Effects** with a live animated preview.
* **100% Procedural Web Audio Synthwave:** Built-in dynamic synth bassline, arpeggiator, kick/snare drum sequencer, and pitch-scaled sound effects that slow down smoothly during bullet-time aiming.
* **Mobile & Capacitor Ready:** Responsive Device Pixel Ratio (`DPR`) scaling, safe-area inset detection for notched phones, and clean `NativeBridge` hooks for interstitial ads, rewarded ads, and IAP.

---

## 🎯 Controls

| Action | Touch (Mobile / Tablet) | Mouse (Desktop) |
| :--- | :--- | :--- |
| **Aim & Bullet-Time** | Touch and drag anywhere | Click and drag anywhere |
| **Launch Orb** | Release finger | Release mouse button |
| **Recharge Jump** | Bounce off left or right wall | Bounce off left or right wall |
| **Toggle AI Demo** | Tap `AUTO-PLAY DEMO` or `AUTO` HUD button | Click `AUTO-PLAY DEMO` or `AUTO` HUD button |

---

## 📂 Project Structure

```text
REBOUND-OVERDRIVE/
├── index.html   # Complete self-contained game (HTML5 Canvas + Physics + Web Audio Synth)
└── README.md    # Project showcase & documentation
```

---

## 🚀 Deployment

### GitHub Pages
1. Upload `index.html` and `README.md` to the root of [ahmadjawadtech-netizen/REBOUND-OVERDRIVE](https://github.com/ahmadjawadtech-netizen/REBOUND-OVERDRIVE).
2. Open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
4. Access your live game at: `https://ahmadjawadtech-netizen.github.io/REBOUND-OVERDRIVE/`

### Vercel / Netlify
* Import `ahmadjawadtech-netizen/REBOUND-OVERDRIVE` into **Vercel** or drag-and-drop the folder into **Netlify Drop** for instant HTTPS hosting.

### Native Mobile Wrapper (Capacitor)
1. Copy `index.html` into your Capacitor project's `www/` directory.
2. Wire your native SDKs into the `NativeBridge` object (`showInterstitialAd`, `showRewardedAd`, `purchaseProduct`).
3. Run `npx cap sync` and build for Android or iOS.

---

## 🛠️ Tech Stack

* **Rendering:** HTML5 Canvas 2D (`requestAnimationFrame` + fixed-timestep `60Hz` physics accumulator)
* **Audio:** Native Web Audio API (`OscillatorNode`, `BiquadFilterNode`, `GainNode`)
* **Storage:** Browser `localStorage` for coins, unlocked sectors, difficulty preference, and cosmetics
* **Language:** Vanilla ES6+ JavaScript (Zero external libraries or assets)

---

## 📄 License

Distributed under the **MIT License**. Feel free to fork, customize, or wrap for web and mobile platforms.
