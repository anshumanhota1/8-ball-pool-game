# 🎱 Pool Club

A mobile-first browser **8-ball pool** game for 2 to 4 players sharing a phone—with optional **robot play**, a **3D/2D table toggle**, **6 selectable cloths**, **6 cue sticks**, **avatars**, potting streaks, and peer-to-peer room lobby UI.

## Highlights

- **Group & Solo Play**
  - **Pass & play group** for **2, 3, or 4 players** on one device.
  - **Online room lobby** flow (`Create online room`, room code display, copy/share, and a fallback option to play with a robot).
- **Visuals & Customization**
  - **6 table cloths/boards:** Midnight, Aqua, Violet, Ruby, Jade, and Graphite.
  - **6 cue sticks:** Maple, Carbon, Gold, Neon, Cherry, and Viper (each with distinct styling and aim-guide characteristics).
  - **6 player avatars:** King, Ace, Blaze, Nova, Luck, and Fox.
  - **2D / 3D toggle** (`2D` / `3D` canvas switch + rotation control) with glassmorphic lobby cards and potting-streak popups.
- **Controls & Audio**
  - Touch/drag aiming, fine **AIM** step/hold buttons (`◀` / `▶`), power slider, and **Shoot** button.
  - Synthesized Web Audio background loop (`♪` / `🔇`) with `localStorage` persistence (`pool_bgm`).

## Project Structure

```text
pool-club/
├── index.html      # Complete single-file game (HTML, CSS, physics, 2D/3D canvas, audio)
└── README.md       # Project documentation
```

## Quick Start

1. Save the game as `index.html` (or keep your filename).
2. Open it in a modern mobile or desktop browser, or serve it locally:

```bash
# Python
python3 -m http.server 8080

# Node (npx)
npx serve .
```

Then open `http://localhost:8080`.

## Hosting on GitHub Pages

1. Push `index.html` and `README.md` to a GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick your branch (for example, `main`) and `/ (root)`.
4. Save and visit `https://<username>.github.io/<repo>/`.

## Controls & Lobby Options

| Control | Where | What It Does |
| :--- | :--- | :--- |
| **Players** | Menu | Select 2, 3, or 4 players |
| **Avatar / Board / Cue** | Menu | Pick your avatar, table cloth theme, and cue stick |
| **Pass & play group** | Menu | Start a local multi-player 8-ball match |
| **Create online room / Join** | Menu & Lobby | Generate/share a room code or fall back to a robot opponent |
| **AIM (`◀` / `▶`)** | Game | Tap for fine angle adjustments; hold to turn continuously |
| **Power slider & Shoot** | Game | Set shot strength and strike the cue ball |
| **2D / 3D & ↻** | Game Header | Switch between 2D and 3D views and toggle table rotation |
| **♪ / 🔇** | Menu & Game | Toggle synthesized background music |

## Customization Notes

Inside the `<script>` section of `index.html`, you can tune:

- **`BOARDS`**: Felt gradients, rail/wood tones, and metal trim colors.
- **`CUES`**: Butt, wrap, shaft, tip, guide colors, and aim multipliers.
- **Physics constants**: `MAX_SPEED`, `FRICTION`, `DRAG`, `STEP`, and `POCKETS`.

## Known Limitations

- **Truncated snippet check:** Your pasted HTML ends mid-function inside `stepPhysics` (`const imp = closing * 0`). Make sure to restore the complete physics loop, turn/foul resolution, 3D renderer, and networking handlers before deploying.
- **External fonts:** Loads `Outfit` and `Unbounded` from Google Fonts, with system fallbacks when offline.

## Roadmap Ideas

- [ ] Add ball-in-hand placement indicator for scratch/foul shots
- [ ] Add shot-clock / break-speed readout
- [ ] Persist selected board, cue, avatar, and player name in `localStorage`

## License

Add a license file (for example, **MIT**) to your repository before publishing.
