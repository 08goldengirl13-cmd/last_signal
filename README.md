# Last Signal

A minimalist top-down stealth horror game where sound is your only flashlight—and the monster hunts everything you make.

## About
Trapped in total darkness, you can only see walls, fuses, and the creature stalking you through echolocation rings triggered by your own footsteps, pings, and decoys. Every sound helps you see—and tells the monster exactly where to look. Find **3 fuses**, power the elevator, and escape.

## How to Play
1. Download or clone this repository.
2. Open `Last_Signal.html` directly in any modern web browser.
3. Press **B** to toggle the Debug overlay (shows monster state, last-heard marker, and A* path).

## Controls

| Input | Action |
| --- | --- |
| **WASD** / **Arrow keys** | Move |
| **Shift** (hold) | Sneak |
| **Space** (hold) | Sprint |
| **E** / **F** | Ping |
| **Q** / **Click** | Throw a decoy toward the cursor |
| **B** | Toggle Debug overlay |
| **R** | Restart |

## Survival Tips
- **Noise is a trade-off.** From quietest to loudest: sneak, walk, sprint, decoy, ping. Louder sounds reveal more of the map and carry farther to the monster.
- **Walls muffle sound.** Each wall between you and the monster makes you harder to hear.
- **You can outrun it, but not quietly.** Sprinting is faster than the monster's hunting speed. Going silent for a few seconds makes it give up the hunt and search instead.
- **Decoys are limited.** You get 3 per run, so save them for when you need the monster somewhere else.

## Team
- **Sevinch** — Director & final say
- **Gemini** — Core prototype, Web Audio, atmosphere & visual polish
- **Claude** — Monster AI state machine, A* pathfinding & occlusion math
- **ChatGPT** — Playtest tuning, UI/UX & narrative logs

See `NOTES.md` for our shared sync board, locked decisions, and open bugs.
