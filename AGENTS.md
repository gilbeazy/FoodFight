# Food Fight! development instructions

Read README.md for entry points, GAME_DESIGN.md before changing mechanics, and ART_STYLE.md and CHARACTERS.md before character work. PROJECT_STATUS.md distinguishes shipped work, approved art and proposals.

## Select the source

Use `docs/index.html` in this repository as the playable source. It originated as `Food-Fight!.html` v1.00.015. Read the current inline APP_VERSION and Git commit before editing. Use README.md’s branch and pull-request workflow for both Work and Codex. Reconcile intervening edits before merging. Public deployment and changes to repository visibility require explicit owner approval.

## Editing the game

- Preserve the single playable HTML delivery. Keep changes narrow and readable. Avoid reformatting the entire file, rewriting embedded media or adding framework/build dependencies for isolated changes.
- Reuse the existing model. Look up heroes in `HEROES`, chefs in `CHEFS`, stages in `STAGES`. Use stable internal IDs for saves, art and combat. A display name may differ substantially from its ID.
- Use `getHeroPortrait` and `getChefPortrait` for cards and avatars. Kitchen figures use `fig-*`. The only battlefield design is Illustrated. Preserve its venue canvas and card controls when adjusting visuals.
- Keep calculations in their gameplay functions. Check `openingStats`, `executeCombatStep` and `applyChefUltimate` alongside displayed descriptions whenever a balance change is requested. Preserve touch, keyboard, reduced-motion and pause behavior.
- Preserve old save compatibility, including `foodfight_save_v1` and `FF1_` restore codes. Use the existing save/restore and state normalization paths for new fields. Exercise a fresh game and a preexisting save after progression changes.
- For a new playable release, update `APP_VERSION` and the Settings version badge together. Update affected handoff notes when behavior or approvals change. Keep documentation-only work separate from version bumps.
- Stage proposed art in the gallery. Preserve approved character likeness, costumes and props, and record explicit approval before treating a revision as final. Follow the manual checks in README.md and distinguish code-level checks from visual playtests in the handoff.
