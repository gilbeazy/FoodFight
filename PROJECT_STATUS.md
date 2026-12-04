# Project status — 1.00.015

## Shipped

The playable game includes Kitchen navigation, squad formation and roster inspection, lunchbox recruitment, upgrades, daily quests, audio controls, save/restore codes, six Illustrated battlefields, combat reports and the tutorial. Version 1.00.015 removed the 3D toggle, renderer and Three.js loader. Both teams use framed player cards in combat. The Kitchen uses full-body character artwork.

The separate portrait gallery has standard cards, Kitchen figures and special previews for all 36 characters, with six embedded MP4s. It includes a static portrait during loading, a fallback for video errors, and a proposed-card view for Barnaby. Gallery revisions do not automatically update the playable game.

## Known issues and verification gaps

- The owner observed an HTML preview rendering problem in the ChatGPT desktop side panel. Chrome's side panel displayed the file. Use standalone Chrome to distinguish viewer issues from defects in the game.
- The 1.00.015 change passed script checks and a simulated before/after fight with identical turn count, remaining HP, result and stage progress. Repositioning, details and portrait selection were exercised. The new card layout still needs a visual browser playtest, particularly on short screens with ten fighters.
- The game still uses remotely hosted Tailwind and Google Fonts. Offline visual parity has not been verified.
- The gallery contains newer artwork than the playable file. Inclusion in a gallery or presence of a clip alone does not establish final approval. Known character-specific issues are in CHARACTERS.md.

## Suggested order of work

1. Visually check the restored battle cards, touch targets, labels, KO/frozen states and moving backgrounds. Record any reproducible defect with stage, viewport and steps.
2. Review Barnaby's current loop against the accepted still, then advance Pickle Pete's redesign. Confirm the latest trio revisions and Charlie's loop against the approval notes.
3. When the owner requests integration, compare accepted gallery art against the corresponding in-game asset by character ID and surface. Test unlocks, save compatibility, fallbacks and file size after each group.
4. Re-run the README smoke test before handing the shared game file between Work and Codex.

This ordering is a proposed roadmap. Asset acceptance and release timing belong to the project owner.
