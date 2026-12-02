# PyCraft ⛏️

A Minecraft-style voxel game in a **single HTML file** — no Python, no installs,
no build steps. Just open `Pycraft.html` in a browser and play. Works on
Windows and Mac (built with the assistance of [Mistral AI](https://mistral.ai)).

## How to play

1. Download `Pycraft.html` (green **Code** button → **Download ZIP**, or right-click the file → Save as)
2. Double-click it — it opens in your browser
3. Click the screen to lock the mouse and start playing

Or play it straight from GitHub with **GitHub Pages**: *Settings → Pages →
Deploy from a branch → `main` / `(root)` → Save*, then visit
`https://<your-username>.github.io/PyCraft/Pycraft.html`.

## Controls

| Input | Action |
|---|---|
| Click | Lock the mouse / start |
| `W A S D` | Move |
| Mouse | Look around |
| Left click (hold) | Mine block |
| Right click | Place block |
| Space | Jump / fly up |
| `Shift` | Descend (flying) |
| `Ctrl` | Sprint |
| Scroll or `1`–`9` | Select hotbar slot |
| `E` | Open / close inventory |
| `G` | Toggle Creative / Survival mode (no dying in Creative) |
| `F` | Toggle flying |
| `H` | Toggle help overlay |
| `Esc` | Close menus / release mouse |

## Features

- Procedurally generated voxel terrain
- **Day/night cycle** — the sky, fog and lighting change; watch for sunrise and sunset
- Animals: pigs, sheep, cows and **chickens** roaming the world (chickens drop raw chicken — cook it in a furnace)
- **Monsters**: zombies and skeletons spawn **only in caves** — zombies chase and hit you, skeletons shoot arrows. Both burn in sunlight, so stay in the light!
- **Deepslate layer** below y=0 with all four deepslate ore variants (coal, iron, gold, diamond)
- **Amethyst geodes** hidden deep underground — hollow crystal caves ringed with calcite
- **Water flows**: dig into a lake and it drains and pours realistically
- **Falling sand and gravel**: remove the block underneath and they come tumbling down
- Mine and place blocks, hotbar with 9 slots
- Inventory system with crafting/furnace UI
- **Creative mode** (`G`): unlimited blocks and you can't die — toggle back to Survival any time
- Survival-style mode plus a flying mode (`F`)
- WebGL rendering — runs entirely client-side, nothing is uploaded anywhere

## Tech

Everything — world generation, rendering (raw WebGL), UI — lives in one
`Pycraft.html` file. Open it in a text editor to see how it works.
