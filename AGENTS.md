# AI project handoff

This file records public project context, durable preferences, and working instructions. Read it first, then open the project’s own `AGENTS.md` or contributor guide if it has one. Check the current branch, open work, and latest deployment before relying on the dated snapshot below. The owner’s latest request takes precedence. This file is not permission to deploy or share private information.

## How to work

- Use GPT-6.3 Astra when available and be upfront if it isn’t. For implementation requests, work in the relevant repository. Show actual before-and-after previews for visual changes, ideally in phone and desktop layouts. Keep unapproved visual work on a preview branch. When shipping is approved, deploy the reviewed commit and verify the live site before saying it shipped.
- Keep experiences accessible and child-friendly: short copy, obvious controls, readable art, and sensible mobile performance. Test through the real game entry point, not just a standalone mockup. Use original, purpose-made art and respect reduced-motion preferences.
- For MiniSTEP, never remove, truncate, overwrite, or silently reduce question-bank content or associated media without explicit permission. Before edits, inventory the banks, record counts by bank/category/level and capture stable IDs, exact content, required fields, and media references. Afterward, compare every original entry, field, and asset, not just totals. Keep quiz art, access gates, and save data untouched during village-only changes. Avoid unnecessary Firestore reads and writes.
- Keep future handoff updates to meaningful public project decisions, confirmed releases, and useful next steps. Do not commit credentials, private repository details, student records, personal history, or private conversations here.

## Public projects

### MiniSTEP / Foxwood Village

- [Repository](https://github.com/tanjbmath/kids) · [Live MiniSTEP](https://ministep.web.app/)
- MiniSTEP is a multi-subject learning game. Foxwood Village is its exploration and reward hub. Its current art direction is an original 2D pixel overworld inspired by Pokémon Emerald: a quiet clearing, distinct building silhouettes, directional animal sprites, and cohesive trees and props. Do not copy Pokémon sprites. Keep the learning activities’ artwork separate from village art.
- The approved map is 64×56. The east and south meadows add open buildable space without moving the original cottage, bridge, or saved placements. The former tree borders now frame the new perimeter; previously cleared trees stay cleared. Keep the far south reachable with the phone storage tray open.
- Deployment: GitHub Actions workflow `deploy-ministep.yml` to Firebase Hosting. The Lumvee quiz embed should not load the village renderer. Keep the legacy 3D assets available for rollback while the active village stays 2D.

### Lumvee: Epochs

- [Repository](https://github.com/tanjbmath/lumvee2) · [Live Lumvee](https://tanjbmath.github.io/lumvee2/)
- A long-running, child-friendly idle civilization game across forest, medieval, modern, and futuristic eras, with modern progression intended to last longest. Favor tactile world interactions, visually distinct eras, polished playful 3D art, and no daily-pressure rewards. Loading-screen illustration can be made separately from game assets.
- Seasons should change gradually. Broadleaf trees turn gold and shed at different times, evergreens keep their needles, and spring leaves return before blossoms. Keep the in-game season clock, rewards, and saved progress unchanged. Weather events layer on top of the season rather than replacing it.
- Deployment: GitHub Actions workflow `pages.yml` to GitHub Pages.

## Handoff snapshot · 2026-12-15 (Malaysia)

- **MiniSTEP:** The map and sprite update is live from [`798b1b5`](https://github.com/tanjbmath/kids/commit/798b1b5fe0109f8c2549789ee805d4b2f272e3df). All 280 tests passed and the question banks were unchanged. Next preview: an unobtrusive map control to find Fox Cottage when it is offscreen; do not confuse it with the existing button that exits to the learning screen.
- **Lumvee:** The approved gradual-seasons release is [`ad56183`](https://github.com/tanjbmath/lumvee2/commit/ad561836116b2df393729acf311c1b63b1c53713). All 422 runnable tests passed, with one emulator-only skip. Check the [Pages workflow run](https://github.com/tanjbmath/lumvee2/actions/runs/49573866852) and the live site before treating a pushed revision as deployed.
