# StarGame
AI-Generated Notice & Legal Disclaimer
• AI-Generated Notice: This project and its source files are AI-generated (no manual coding or line-by-line review by the uploader).
• Legal Disclaimer: Provided "as is" without warranty of any kind, express or implied. Use at your own risk. The uploader, maintainers, and AI are not liable for any misuse, bugs, service-worker caching issues, or data loss (including localStorage data).
# Red Star Glass

A fast-paced arcade reflex game with Easy, Medium, and Hard modes, raised squircle glassmorphic UI, Web Audio synth music/SFX, and pure offline PWA support.

## Features
- **3 Difficulty Modes:** Easy, Medium, and Hard with per-mode high scores saved locally in `localStorage` (`red_star_glass_best_easy`, `red_star_glass_best_medium`, `red_star_glass_best_hard`).
- **Targets, Hazards & Pickups:**
  - Regular tinted red glassy stars (`+1` point).
  - Bonus glassy stars (`+3` points).
  - Smoked glassy bombs (cost 1 heart on tap).
  - Translucent glassy heart pickups (restore 1 heart up to 3).
  - Round shrink rings around stars, bombs, and heart pickups.
- **Bot Assist:**
  - Unlocks after every 100 human points earned in a block (capped at 100 bot points per turn).
  - Updates score, best score, HUD, and floating `+n` indicators in real time.
  - Prioritizes missing hearts (`lives < 3`) before urgent stars and avoids bombs.
  - Runs extra slowly for the first 10 seconds after activation.
  - Triggers a 60-second slower star spawn cooldown after deactivation.
- **Milestones & Speed Callouts:** Toast callouts for score milestones (`100`, `150`, `200`, `500+`) and rapid hit streaks.
- **Controls & Navigation:**
  - Home screen with mode selector, score/high-score boxes, `Play`, and GitHub repository link.
  - Game Over screen with `Home` and `Play Again` buttons.
  - Top HUD with mode/score/best pill, 3 glassy hearts, synth music toggle, and compact drawer menu (`Play`, `Resume`, `Replay`, `Exit`, and GitHub repository link) with swipe-to-close and back-navigation guard.
- **Pure Offline PWA:** Pre-caches local assets via `sw.js` with no external runtime dependencies.

## Project Structure
```text
.
├── index.html
├── manifest.webmanifest
├── sw.js
└── icon.png
