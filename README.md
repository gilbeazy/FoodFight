# Food Fight! — Kitchen Hero Battler

Current playable build **1.00.015**. Open **docs/index.html** in Chrome to play. This is the original Food-Fight!.html with the Pages entry-point filename. No package installation, bundler, or build command is required.

## Files and dependencies

| File or location | Purpose |
|---|---|
| `docs/index.html` | Playable game. Custom CSS, JavaScript, roster, venue art, card portraits, Kitchen figures, audio samples and lunchbox video are embedded. |
| `Food-Fight-Portrait-Gallery.html` | Independent art-review tool. It can be placed beside the game when transferring the project. Each HTML opens independently. Select a character and switch among card, Kitchen and special views. |
| `AGENTS.md` | Instructions for anyone editing the project. |
| `GAME_DESIGN.md`, `CHARACTERS.md` | Rules, progression, roster, ability descriptions and character-specific art decisions. |
| `ART_STYLE.md`, `PROJECT_STATUS.md` | Art direction, review workflow, shipped features and next work. |

The repository includes source PNGs under `generated_images/`, uploaded PNG/WebP references under `upload/`, GIF studies under `outputs/art-preview/` and `outputs/brigade/Food-Fight-Stats.xlsx`. These are development materials outside the Pages publishing directory. The HTML loads its game data directly. Preserve originals you want to edit and the separate gallery when moving between machines.

The game loads Tailwind CSS from `cdn.tailwindcss.com` and Fredoka/Nunito from Google Fonts. Network access matters for the intended layout and typography. Battles use HTML cards and a 2D venue canvas. The gallery embeds its assets and has no external script or stylesheet dependencies.

## Run and smoke-test

Open the game directly, or run the following from the repository root for a consistent browser origin.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/docs/`. Use the same address and port across sessions. Save progress via **Settings → Save & Restore → Copy Code** before testing progression or switching computers. Paste the code and use **Restore** on the destination. Syncing the HTML only transfers game code and assets.

1. Start a fresh browser profile. Complete or dismiss the tutorial and visit Kitchen, Squad, Lunchbox and Battle. Check console errors and mobile-width navigation.
2. Inspect a Kitchen figure, then a fighter in Battle. Expect full-body art in Kitchen and framed portrait cards on both sides in Battle. Change stages and inspect the venue art.
3. Before starting, choose Reposition and swap two allies. Tap a fighter for their card and hold for status. Start a fight, change speed, exercise chef ultimates, and check HP, status, turn queue, results and rewards.
4. Open a lunchbox, reveal all three cards, inspect a pull and reload. Verify currency, collection and squad persist. Test a copied save in a separate profile.
5. For art changes, open the gallery separately. Compare card, figure and animated modes, toggle Play/Pause, switch characters, and test reduced motion. The desktop app side preview has shown rendering differences; standalone Chrome is the reference for a manual check.

## Work and Codex workflow

Treat the default branch in gilbeazy/FoodFight as the accepted baseline. Start each task from the latest main in its own branch. Record the starting commit when exporting files to Work. Return Work edits to that branch, review the diff, run the smoke tests and open a pull request. In Codex use the same branch-per-task workflow. Avoid editing the large embedded HTML in two branches at once. If main advances, merge or rebase it locally and reconcile the actual edits before merging the pull request. Avoid force pushes and replacing main with an exported folder. Use a separate clone per machine.

## GitHub Pages

The publishable directory is `docs/`. It contains only the game entry point. Publication requires explicit owner approval. After approval, the owner can select a supported Pages configuration using main and /docs. No deployment workflow is included. The review gallery and original development assets live outside this directory.
