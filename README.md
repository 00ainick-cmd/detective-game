# Night Line — Subway Zombie FPS

A playable first-person subway shooter in a **single HTML file**. This replaced the unfinished detective-game stub. It is not that prototype.

Open `index.html` in Chrome (double-click it, or drag it onto a window). Three.js loads from a CDN.

If the 3D view is blank (`file://` blocking the CDN in some setups), serve the folder and reload:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Play

- **WASD** move · **mouse** look · **left click** shoot
- **R** reload · **Shift** sprint
- Lighting slider is on the HUD
- Waves of zombies come from the tunnels
- On death you get **one** revive question (placeholder item at the top of `index.html` in `CAET_REVIVE`). Correct answer stands you up. Wrong answer stays dead. Then **Try Again**.
