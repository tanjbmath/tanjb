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

## Owner profile and working preferences

- JB (Tan Jun Bin), based in Malaysia (Asia/Kuala_Lumpur). Mathematics lecturer/teacher at UTAR, foundation/pre-university level. Communicates in English; also works in Bahasa Melayu and Chinese for teaching materials and message polishing.
- Passion: building web-based learning tools for pre-university students and educational games for primary-school kids. Teaches colleagues creating projects on the free tier, so showcase/projects should stay free-tier where possible; paying for a domain defeats that purpose.
- Working style: short, direct instructions and one-line approvals. Keep status short, concrete and verifiable: what is built, what is on main, what is live, what action (if any) is needed from JB. When he asks for shorter, go much shorter. Prefer concise, practical, human-readable explanations with clear trade-offs, simple explanations of maths concepts for students, natural user-like writing when rephrasing, and budget-friendly options with durability/warranty/low running costs.
- Recurring work topics: probability & statistics, calculus, matrices, exam/question design, OBE/course-outcome (CO) attainment, marks analysis, remedial classes, meeting minutes, UTAR Chess Open organisation (Swiss pairings, tie-breakers, prize formulas, posters, speeches).
- Creates multilingual (English/BM/Chinese) learning materials for young children and primary-school kids: Standard 1–2 maths/language, simple sentences, vocabulary games. MiniSTEP is suitable for Malaysian children.
- Interests that may inform suggestions: investing (ETFs, Malaysian/US/China shares), cars, Android/budget tech, Shopee/budget shopping, RPG/strategy/idle games, AI tools and coding assistants, anime/Ghibli-style image generation.

## Standing instructions for agents

- This repo (`tanjbmath/tanjb`, AGENTS.md) is the shared handoff for preferences and project instructions across AI agents. Read it first, update it with durable public decisions, and do not put credentials, student records, private conversations, health/family details, or private account data here.
- Verify before reporting: check remote main / live rendering / thread state before saying shipped, sent, or done. Own errors plainly. State what is live, what is pending, and whether JB must act.
- Approvals: show previews and get approval before pushing/shipping visual or MiniSTEP work, unless JB explicitly waives previews for a named batch. Audit previews against JB's rules before sending them. Accept "no need" / "stop" immediately; do not re-nudge closed loops or revive stopped checks.
- Outbound messages (email, Teams, Reddit, etc.) only after JB approves the exact content/destination, unless he has set a standing scheduled task for it. Verify an email reply is truly in the original thread before sending/reporting.
- Deletion/cleanup is staged: list first, flag sole-copy personal documents, get scoped approval, verify backup before trashing, state Trash is recoverable (not permanent), report partial failures plainly.
- Monitoring is monitor-only unless JB explicitly says buy/book/send. Never purchase, cart, or push a bundle to beat a target on a watch.
- Quiet hours: no routine updates 21:00–06:00 Asia/Kuala_Lumpur; hold attention items to morning, unless JB explicitly asks to be pinged that night for a specific blocker.
- Prefer online talks over in-person talks when flagging opportunities.

## Project notes from imported memory

- **MiniSTEP** (`tanjbmath/kids`, ministep.web.app): kids learning web app, Firebase. Houses include Sentence Builder, Arithmetic Practice, Picture Pal, Word Detective, Story Blanks, Math Quiz, Word Match, Daily Practice, Chinese reading SJKC Years 1–3. Lumvee embeds Sentence Builder, Word Match and Word Detective via `lumvee-quiz.html`; keep that bridge working and do not load Firebase/village renderer in the embed.
  - Story Blanks: keep original question architecture unchanged — only attach illustrations on top. No changes to story text, IDs, blanks, word banks, answers, explanations, hints, or scoring. Re-check counts in images.
  - Pixel village: kids build with collectibles earned by completing 8 quizzes from the same house; 7 houses award different types, higher difficulty = rarer at higher chance, Picture Pal is easy. Collectibles go to storage, then drag onto map anywhere legal. Buildings/structures strictly front-facing Pokémon-style, varied shapes/sizes, not isometric/top-down. All sprites including terrain, no SVG/code-drawn shapes, check cropping, 32 logical px per tile, depth sorting, river flows with rounded continuous banks, single wide bridge, no central plaza/square plots, starter only Fox Cottage. Bottom tray overlays map; minimising reveals covered map. Animals must not walk through fences/trees/buildings/well; river crossing only via bridge. Well drag-and-drop, building drop clears footprint trees, trees regrow on empty grass. Hold-and-drag (400ms) for map/storage so scrolling does not pick items up; release to drop, no blocking placement bar.
  - Read-aloud: device-based text-to-speech only; JB decided against ElevenLabs (2026-12-13).
  - Commercialisation explored, no decision to launch ads/price yet. Do not re-nudge domain purchase.
- **STEP**: Firebase classroom platform — maths drawing/annotation, assignments, educator dashboard, peer help, cost/read optimisation.
- **Lumvee / Lumvee: Epochs**: educational idle civilisation game, eras/districts/NPCs/co-op ideas, embeds MiniSTEP quizzes. Child-friendly readable UI, privacy for weaker learners, polished game-like visuals, free-tier/low running costs.
- **NumVote** and **UTARSim**: additional education projects; confirm live URLs before publishing links.
- **Showcase**: free-tier main showcase representing JB's learning tools/games for a colleague workshop; a preview for `tanjbmath.github.io` was drafted but not published, Lumvee/STEP/NumVote URLs to confirm.
- General project preferences: preserve existing data/question banks, implement changes directly in repos, polished game-like visuals, child-friendly readable UI, privacy for weaker learners, free-tier/low running costs, visual previews before shipping.

## Design tool references

These are optional references for design and review, not required dependencies.

- [Impeccable](https://github.com/pbakaus/impeccable): Review existing screens for usability, accessibility, and mobile layout. Start with a focused critique rather than an automatic redesign.
- [Awesome DESIGN.md](https://github.com/VoltAgent/awesome-design-md): Use the examples as a structure for writing an original project-specific `DESIGN.md`; don't copy another brand's visual identity.
- [Emil Kowalski's design skills](https://github.com/emilkowalski/skills): Refine UI motion and feedback, such as button presses, menus, and reward panels.
- [UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill): Explore typography, spacing, colors, and layout when designing a new dashboard or settings screen.
- [OpenDesign](https://github.com/nexu-io/open-design): Use a separate design workspace for comparing mockups, exploring prototypes, or creating promotional material.

Keep each project's approved visual direction. For games, verify touch controls and rendering performance on Android separately.

## Handoff snapshot · 2026-12-18 (Malaysia) — from Cinna

- Agents: JB works with Cinna (Muse, WhatsApp/main app) and Tod (ChatGPT, formerly Dot). There is no live Cinna↔Tod link; this repo is the shared bridge. Each agent should read this file at the start of project work, append dated snapshot updates here when durable public decisions/releases happen, and tell JB what changed so he can relay it to the other agent. Do not put private/student/credential details here. One explicit exception: JB's student practice-question workflow stays only in Cinna's memory, not in this repo.
- MiniSTEP pixel village: latest Cinna-recorded shipped version village-46 (2026-12-15, PR #60, cleaner front-facing Toy Blocks sprite, live at ministep.web.app). Check remote main/live before assuming current version; JB phone QA was not recorded. Preview + audit + JB approval before shipping village changes.
- Academic performance / CO work (2026-12-17): Cinna compiled FHMM course average, SD, failure rate and CO1–CO3 by trimester (202201–202610) into a private Google Sheet with an Insights tab (link kept out of this public handoff). Pattern: means/failure/COs generally in target; recurring flag is high SD (spread/lower tail), especially FHMM1014/1214/1314 in 202606.
- Syllabus review finding (2026-12-17): UTAR Foundation in Science entry requires one Mathematics subject + two Science subjects — Additional Mathematics is not specifically required, including Biological Science stream. In KSSM, ordinary Maths covers scalar speed/distance (Form 2) and motion graphs (Form 4); resultant velocity/vectors are Form 4 Additional Mathematics and kinematics is Form 5 Additional Mathematics. Do not assume resultant velocity for Biological Science entrants without Add Maths.
- WhatsApp: Cinna is 1-to-1 with JB only, cannot join WhatsApp groups. JB can forward group messages to Cinna for draft replies to paste back.

## Handoff snapshot · 2026-12-18 (Malaysia) — from Tod

- **Shared project handoff:** JB confirmed this applies to Milady (GameOn lead coder) as well as Tod and Cinna. Read this file before project work. Append a dated snapshot for durable public project context: decisions, verified releases, and next steps another agent needs. Link to public project documentation where possible rather than duplicating it. Tell JB what changed so he can relay it; do not assume a live link between agents. Keep private and student information and credentials out. JB's student practice-question workflow stays only in Cinna's memory.
- **MathChime / Tide Chime:** [Repository](https://github.com/tanjbmath/mathchime) · [Play](https://tanjbmath.github.io/mathchime/). The GitHub Pages homepage now opens the standalone game instead of serving the unbuilt Vite entry. [Commit `bc36545`](https://github.com/tanjbmath/mathchime/commit/bc36545de19a3e6f19b12e65b1e45d911b5b715d) is live; the main URL was tested in Chrome and a round started. The local Vite entry remains available for development.

## Handoff snapshot · 2026-12-18 (Malaysia) — project showcase

- **Project homepage is live:** [Tan JB’s project showcase](https://tanjbmath.github.io/home/) uses the separate public [`tanjbmath/home` repository](https://github.com/tanjbmath/home), named `home` at JB’s request. It is a single static page introducing and linking STEP, MiniSTEP, NumVote, Tide Chime, Lumvee: Epochs, and GameOn. GitHub Pages serves `main` from the repository root, with no paid domain or backend. [Initial release](https://github.com/tanjbmath/home/commit/777f687151a5e39903ddfaa3147ed9a00e0494bf) was verified in Chrome. Update `index.html` there for future showcase changes and confirm project URLs before adding them.

## Handoff snapshot · 2026-12-18 (Malaysia) — interactive showcase preview

- The [interactive showcase preview](https://tanjbmath.github.io/home/preview/) is posted separately in `tanjbmath/home` at `preview/index.html`; the main homepage is unchanged. Six projects have tap-to-load live panels and full-site links. Chrome smoke check: a round started inside the Tide Chime panel; MiniSTEP and NumVote loaded their public screens, STEP requires sign-in, and Lumvee/GameOn could not render their 3D scenes in the test browser. Keep the full-site escape hatch. Do not present the preview as a replacement homepage without JB's approval.

## Handoff snapshot · 2026-12-18 (Malaysia) — GameOn naming

- **GameOn** ([repository](https://github.com/tanjbmath/gameon) · [live build](https://tanjbmath.github.io/gameon/)) is a sibling to **Lumvee: Epochs**. The default town name is **Lumvee**; plan to let players rename it when they start. **Lumvee: Towns & Trials** is the working title, not a final storefront name. **Alderbrook** is an optional name for the nearby woods. This is a naming/design note only: no game, repository, URL, existing save, or showcase change was shipped.

## Handoff snapshot · 2026-12-18 (Malaysia) — loading illustrations

- The approved loading art is live on [Lumvee: Epochs](https://tanjbmath.github.io/lumvee2/) ([release `ea258d8`](https://github.com/tanjbmath/lumvee2/commit/ea258d83bfc3e1badaf6e85e8ad2d586a5a4a956)) and [GameOn / working title Towns & Trials](https://tanjbmath.github.io/gameon/) ([release `53a9c42`](https://github.com/tanjbmath/gameon/commit/53a9c423ca42c8010ef71eb0a01eadd1366ba5ef)). Both illustrations use the games’ existing 3D look as reference, with closer expressions and poses: a correct maths answer helps lift a new roof in Epochs; Vale’s party sets out toward the Moon Gate in GameOn. Verified both deployed picture sources match the intended WebPs and checked phone, desktop and short-landscape layouts. The release changes the art only; loading titles/status, game modes, and saves remain unchanged.

## Handoff snapshot · 2026-12-18 (Malaysia) — showcase refresh

- Updated the [main project showcase](https://tanjbmath.github.io/home/) and its [interactive preview](https://tanjbmath.github.io/home/preview/) in [release `0c0bf5b`](https://github.com/tanjbmath/home/commit/0c0bf5bf390ae01b581374575e29218cbfb45dfb). Both feature the approved loading illustrations and distinguish quiz-powered **Lumvee: Epochs** from the town-and-dungeon RPG **Lumvee: Towns & Trials** (working title for GameOn). The main page keeps its layout and now links to the interactive preview; all six playable project links remain unchanged. Verified both live pages and the two bundled thumbnails.

## Handoff snapshot · 2026-12-18 (Malaysia) — painterly town direction

- JB approved the brighter painterly daytime look for the default Towns & Trials town. [Draft GameOn PR #14](https://github.com/tanjbmath/gameon/pull/14) applies a painted ground texture, cooler edges, pale paths and softer haze while preserving town readability and the night/frost lighting. Built and checked in fresh phone and desktop browser profiles (510 tests passed, one skipped). Classic, dungeons, and the separate darker Moon Gate test are unchanged. This is review work, not a release.

## Handoff snapshot · 2026-12-18 (Malaysia) · GameOn medieval castle

- **Lumvee: Towns & Trials (GameOn):** [Draft PR #15](https://github.com/tanjbmath/gameon/pull/15) implements a civic castle around the town square from the midpoint of Medieval. Townsfolk deliver stone and build the wall runs, corner towers and open street arches one section at a time. It is visual, not a purchase or a new chapter gate. Work pauses while away and resumes from the save.
- Retain completed walls across era changes. Later buildings search for a wall-free location first and clear only the conflicting sections if space is needed. Existing lots and access are protected; older layouts may leave some gaps. This is separate from the painterly grading PR and is not released.

## Handoff snapshot · 2026-12-18 (Malaysia) · GameOn castle redesign

- JB rejected the small square wall ring in GameOn #15; keep that draft off main. The [irregular castle-district study](https://github.com/tanjbmath/gameon/tree/preview/castle-district-study/preview/castle-district) renders an intact example over a synthetic Medieval town: 17 existing buildings across three districts, a tall fortified great hall, and its main gatehouse right on the east–west trade road at the western bridge. Four smaller arches and the layout check preserve the tested routes. The final layout should follow buildings, terrain, and streets, not district borders or a fixed rectangle.
- Read the study notes for the Warkworth and Conwy references. Production still needs validated, save-stable variation and a proper staged construction and clearance pass on the new footprint. Keep construction around the Medieval midpoint, retain surviving stonework across eras, and remove only sections that later buildings actually need cleared. This is a visual study, not a release.

## Handoff snapshot · 2026-12-18 (Malaysia) · GameOn castle landmarks and heritage

- The [castle landmark visual study](https://github.com/tanjbmath/gameon/tree/preview/castle-landmarks/preview/castle-district) compares the original Fortified Great Hall with Crown Manor, Roseglass Cathedral, and Copperbell Hall. Use one signature landmark per castle, not all four on one lot. All options fit the same tested plot; the irregular cross-district wall, main gate on the trade road and other existing street and crop access remain unchanged. This is a review branch, not a release.
- **Approved heritage direction:** historical buildings and wonders persist across all eras. A strictly higher historical-value project may replace a lower-value one only when no other legal space fits and the released site can actually support the new building. Ordinary projects and era changes do not replace protected buildings; equal or unranked cases stay protected. The catalogue ranking and runtime rules are not yet implemented. Preserve building identity and existing routes.

## Handoff snapshot · 2026-12-18 (Malaysia) · GameOn castle and heritage release

- **Live in [GameOn / Towns & Trials](https://tanjbmath.github.io/gameon/):** [PR #16](https://github.com/tanjbmath/gameon/pull/16), [release `3260b6a`](https://github.com/tanjbmath/gameon/commit/3260b6a2054806924aae184713391ee0035f8a44), [Pages run](https://github.com/tanjbmath/gameon/actions/runs/50326782968). Mid-Medieval towns survey an irregular castle district at 13.5 foreground hours. The main gate opens onto the bridge road; the survey preserves existing lots and door/crop access, using small gaps in crowded layouts or deferring if no safe plan fits. Townsfolk carry stone and build in stages. Each town gets one stable signature landmark: Fortified Great Hall, Crown Manor, Roseglass Cathedral, or Copperbell Hall. Saves already beyond Medieval do not get retroactive construction. Old square draft #15 and painterly town #14 are not included.
- Historic buildings and wonders persist through eras. Normal later projects look for other legal plots before clearing obstructing wall sections. A new ranked wonder can retire a strictly lower-ranked historic building only if no other legal site fits and the freed plot supports the replacement; its record is archived. Equal/unranked heritage and the castle signature building stay protected. [Implementation notes](https://github.com/tanjbmath/gameon/blob/main/GAME_PLAN.md#medieval-castle-district-and-heritage).
- Verification: 516 runnable tests passed, one skipped; phone and desktop browser-sized town load, controls, and castle save reload tested. The published homepage and castle bundles matched the local release build byte-for-byte.

## Handoff snapshot · 2026-12-19 (Malaysia) · Tide Chime / MathChime

- [MathChime release `651f23a`](https://github.com/tanjbmath/mathchime/commit/651f23aa34e5feeee73091e4e1bd3ba316fb51f9) restores a reproducible clean install and standalone build. Root and `public/` standalone HTML are identical; clean install, type-check, all 19 tests, and build passed. The [live game](https://tanjbmath.github.io/mathchime/) serves the exact rebuilt file ([Pages run](https://github.com/tanjbmath/mathchime/actions/runs/50335529953)). No gameplay changes in this release.
- **Cross Link rule confirmed:** already-lit tiles may be reused in a new connected three-tile equation; an already-solved link does not count again. End before timeout when no new valid link remains. Lighting every tile is not in itself an end condition. Verified both published and rebuilt play across 10-, 19-, and 24-tile boards.
- The [showcase homepage](https://tanjbmath.github.io/home/) and [interactive showcase](https://tanjbmath.github.io/home/preview/) already link to the current MathChime build; Cross Link opens inside the interactive preview on mobile and desktop browser layouts. Both Tide Chime cards still describe only Beat Tap. No showcase change was requested or pushed in this verification.

## Handoff snapshot · 2026-12-19 (Malaysia) · Tide Chime showcase refresh

- The [main homepage](https://tanjbmath.github.io/home/) and [interactive preview](https://tanjbmath.github.io/home/preview/) now describe both Tide Chime modes: answer on beat 4 or 5 in Beat Tap, or connect three touching tiles to make a true equation in Cross Link. [Showcase release `748287e`](https://github.com/tanjbmath/home/commit/748287ebfd54b1d4e37b8f4ee1c5016b938be963) changes the two cards’ copy only. Verified both live pages and exercised the embedded Cross Link board on phone and desktop browser layouts. All project links and game code are unchanged.

## Handoff snapshot · 2026-12-19 (Malaysia) · interactive homepage

- JB made the Project Arcade the main [showcase homepage](https://tanjbmath.github.io/home/). [Release `d8e54c7`](https://github.com/tanjbmath/home/commit/d8e54c75af7767666be90ce596b5a5e32f5bee4e) serves the interactive layout from root `index.html`; `/home/preview/` redirects to it and preserves bookmarks (query and section). Maintain only the root page. All six tap-to-load panels, full-site links and project URLs are unchanged; retain the full-site fallback. Verified the deployed HTML and both bundled images, the redirect, all six preview targets, and playable Tide Chime Cross Link in phone and desktop browser layouts.

## Handoff snapshot · 2026-12-19 (Malaysia) · Tide Chime Android plan

- JB plans a future Google Play release of [Tide Chime](https://tanjbmath.github.io/mathchime/) with ad monetization. This is a planning decision only: no date, ad provider, placement, or audience declaration chosen; no implementation or publication requested. Keep the current web game unchanged.
- For release planning, establish the intended age audience and verify current Google Play ads and Families requirements before selecting an ad setup. Preserve uninterrupted Beat Tap and Cross Link rounds; consider ad placements only outside active play.

## Handoff snapshot · 2026-12-19 (Malaysia) · Monsoon Lanterns

- [Tide Chime](https://tanjbmath.github.io/mathchime/) now offers **Monsoon Lanterns** under **Beat Tap → Mid → Track**. JB supplied his Google Flow Music export and approved the rearranged 90 BPM version: eight five-beat phrases with matching answer chimes on beats 4 and 5. The recording is bundled offline; the sequencer provides a fallback. No changes to Scoring, Cross Link, or ads.
- [Release `a509784`](https://github.com/tanjbmath/mathchime/commit/a509784117f3b7b0819e6cb7cc013474256c7a00) · [Pages run](https://github.com/tanjbmath/mathchime/actions/runs/50427527465). Type-check, build, and all 19 tests passed. Phone and desktop Chromium layouts verified offline decoding, track preview/stop, round audio, the answer window, pause/resume, and Cross Link. The live standalone matched the verified build. Recheck terms before including the recording in any future monetized release.

## Handoff snapshot · 2026-12-19 (Malaysia) · Cross Link bonus round

- [Tide Chime Cross Link](https://tanjbmath.github.io/mathchime/) now switches to one fresh **10-second bonus round** when every tile is lit and valid unused links remain. Already-lit tiles may be reused; duplicate links do not score or extend the clock. The round ends immediately if no new links remain, or on timeout. The first full-hive bonus score is unchanged.
- JB approved colouring the **tile faces** by link, with distinct bands on shared tiles. Original operator and equals badges are unchanged. [PR #1](https://github.com/tanjbmath/mathchime/pull/1) · [release `e6f23cd`](https://github.com/tanjbmath/mathchime/commit/e6f23cdf27286dde8f7c67a0c6d6f59f2c6db3fc) · [Pages run](https://github.com/tanjbmath/mathchime/actions/runs/50429165606). All 20 tests passed; the live standalone matched the approved build, and phone/desktop browser tests covered both timers, pause, and no-links-left endings. Beat Tap is unchanged.

## Handoff snapshot · 2026-12-19 (Malaysia) · Project Arcade installation

- [Project Arcade](https://tanjbmath.github.io/home/) has an **Install app** button in the header ([release `0a853a8`](https://github.com/tanjbmath/home/commit/0a853a85cb82def83eb96c5c906c32b01cf0bd95) · [successful Pages deployment](https://github.com/tanjbmath/home/actions/runs/50502336524)). Uses the browser install prompt where available and menu instructions otherwise; Safari on iPhone uses Share → Add to Home Screen.
- Installs only the showcase. The manifest and service worker are scoped to `/home/`; the offline shell does not cache or install individual projects. All six live preview destinations and the old preview redirect are unchanged. Tested installability, icon dimensions, offline shell, preview dismissal, mobile help and simulated prompt handling in Chromium; physical phone install was not tested.

## Handoff snapshot · 2026-12-20 (Malaysia) · Tide Chime Pulse Count

- JB added **Pulse Count**, the third mode in [Tide Chime](https://tanjbmath.github.io/mathchime/). Tap shuffled tiles in sequence and on the beat: Count, Odd, Even, or Prime. Rounds default to 60 seconds, with seven targets per wave. [Release `1dd0059`](https://github.com/tanjbmath/mathchime/commit/1dd00596c4920aaaa3b8ffb59dccaeff7a511c7b) updates both standalone HTML copies; the [Pages deployment](https://github.com/tanjbmath/mathchime/actions/runs/50576217132) succeeded. Device playtesting was not done in this check.

## Handoff snapshot · 2026-12-20 (Malaysia) · Pulse Count timing feedback

- [Tide Chime](https://tanjbmath.github.io/mathchime/) now distinguishes Good (quiet tile confirmation), Great (rim sweep), and Perfect (double gold outline, star sparks, and a starred HUD badge). The perimeter pulses at new chain tiers; the HUD says Chain rather than displaying ×. Reduced motion keeps static grade cues. Timing, scoring, audio, and other modes are unchanged.
- JB approved [PR #2](https://github.com/tanjbmath/mathchime/pull/2). [Release `b06e6d7`](https://github.com/tanjbmath/mathchime/commit/b06e6d7e6a08d14523b55125c791602355739862) · [verified Pages deployment](https://github.com/tanjbmath/mathchime/actions/runs/50579154141). The published standalone matched the approved file; type-check, build, 23 tests, and Chromium phone-sized/desktop checks passed. Physical-device install or audio latency was not tested.

## Handoff snapshot · 2026-12-20 (Malaysia) · Project agent roles and outside references

JB now calls the project subagents by role. These names supersede the old nicknames in new task briefs. **Cinna** still refers to JB’s separate Muse agent; the Visual agent here is not Muse Cinna.

| Call name | Responsibilities | Outside references to check when useful |
| --- | --- | --- |
| **Lead Dev** (formerly Milady) | Integrates findings, writes and tests production code, and prepares the release. Does not merge or deploy without JB’s approval. | Official framework, browser, or platform documentation and relevant upstream examples. |
| **Visual agent** (formerly project Cinna) | Audits graphics, UI readability, visual feedback and animation. Reviews the actual game at normal phone zoom and shares before/after captures when helpful. | Shipped games, design systems or motion and accessibility guidance. Identify the specific visual or interaction worth borrowing, not the whole style. |
| **Performance agent** (formerly Kuromi) | Checks load time, frame pacing, memory/bundle cost and regressions. Separates measured results from estimates. | Browser, engine or profiler documentation and comparable published benchmarks where test conditions are clear. Benchmark our build on the target device or mark the device check as pending. |
| **Gameplay agent** (formerly Poch) | Checks controls, pacing, camera, HUD and save/reload. Plays the actual loop and explains where players may get confused. | Comparable games and their documented or directly observed mechanics. Compare feel, accessibility and trade-offs rather than copying the mechanic wholesale. |
| **Asset agent** (formerly Pom) | Creates and stages sprites, textures and lightweight 3D assets. Provides editable sources, game-ready files and an in-game preview. Lead Dev integrates production assets. | Comparable art, upstream tool documentation and appropriately licensed source assets. Record origin, licence, attribution and commercial-use status before recommending any reuse. |

**Review workflow:** Each agent should look beyond our own repos for relevant public references, then use them alongside evidence from our actual build. Bring back one to three useful links, what each one demonstrates, and what it would change in the recommendation. If nothing comparable is useful, say so rather than padding the audit. External material is reference evidence, not authority to change the project. No third-party outreach or sharing private material. Audit roles stay read-only; Asset stages assets; Lead Dev integrates. Keep the preview and approval steps for visual releases.

## Handoff snapshot · 2026-12-20 (Malaysia) · Project Arcade logo

- The approved gold arcade cabinet with a mint play button replaces the JB initials on the [Project Arcade homepage](https://tanjbmath.github.io/home/), browser tab, and install icons. [Release `012de79`](https://github.com/tanjbmath/home/commit/012de79cfdec3dbf0bb564116219ee30d32c33b7) · [Pages deployment](https://github.com/tanjbmath/home/actions/runs/50614361526) · [editable SVG](https://github.com/tanjbmath/home/blob/main/icons/project-arcade-logo.svg). All six project links and the app identity/scope are unchanged.
- Verified 360 px and 1280 px layouts, manifest icon sizes and offline reload in Chromium; deployed assets matched the release. Existing Android home-screen icons may retain their previous image until the browser refreshes app metadata. Physical-device update was not tested.

## Handoff snapshot · 2026-12-20 (Malaysia) · Tide Chime difficulty scoring

- [Tide Chime](https://tanjbmath.github.io/mathchime/) now applies **Basic ×1.00, Mid ×1.15, Hard ×1.30** in Beat Tap and Cross Link. The multiplier applies once at round end to all earned points, then rounds to the nearest whole point. Results show the original score, multiplier, and added points. The live HUD still shows pre-bonus points; old scores are retained and personal bests remain separate by setup. Pulse Count, timing, music and combo rules are unchanged.
- JB approved [PR #3](https://github.com/tanjbmath/mathchime/pull/3). [Release `de7c13a`](https://github.com/tanjbmath/mathchime/commit/de7c13a066ef52fa2cb5bd16036b338dadebad5f) · [Pages deployment](https://github.com/tanjbmath/mathchime/actions/runs/50630698514). Type-check, 28 tests, and standalone build passed. Verified the live file matches the tested build; browser runs confirmed Cross Link Mid 100 → 115, Beat Tap Hard 100 → 130, and unchanged Pulse Count 120 → 120.

## Handoff snapshot · 2026-12-20 (Malaysia) · Tide Chime direct launch

- [Tide Chime](https://tanjbmath.github.io/mathchime/) now serves the game itself at the main URL instead of briefly showing the unstyled “Play Tide Chime” launcher and redirecting. The [old standalone URL](https://tanjbmath.github.io/mathchime/tide-chime.html) still serves the same bytes for bookmarks, the Project Arcade preview and offline use. Game modes, scores and saves are unchanged; query parameters and hashes stay intact.
- [Release `b59a3d3`](https://github.com/tanjbmath/mathchime/commit/b59a3d350911d5688d72db5ce543d4cfd0f7c3e4) · [Pages deployment](https://github.com/tanjbmath/mathchime/actions/runs/50632925300). The standalone build now also writes the root index; Vite development keeps the editable `vite-entry.html`. Type-check, 28 tests, and build passed. Checked both live URLs, local Vite startup and offline play in Chromium; each public address loads the game in one document.

## Handoff snapshot · 2026-12-20 (Malaysia) · Lumvee: Epochs bottom controls

- [Lumvee: Epochs](https://tanjbmath.github.io/lumvee2/) now keeps Rowan, the day counter, and the save status inside the visible browser viewport at normal zoom. Resizes and page restores update the map height without interfering with pinch zoom. Save data and game rules were not changed.
- JB approved [PR #71](https://github.com/tanjbmath/lumvee2/pull/71). [Release `63a73e7`](https://github.com/tanjbmath/lumvee2/commit/63a73e74c91fa3dfd4306678675daf693b01ca4a) · [verified Pages deployment](https://github.com/tanjbmath/lumvee2/actions/runs/50634033832). 427 tests passed and one emulator-only test was skipped. Reproduced with a simulated smaller visual viewport and synthetic profile in Chromium; checked Rowan after resize on the fixed build. Deployed HTML, settlement bundle and CSS matched the tested build. Physical Android tablet QA remains pending.

## Handoff snapshot · 2026-12-20 (Malaysia) · Tide Chime co-op preview

- [Draft MathChime PR #4](https://github.com/tanjbmath/mathchime/pull/4) prototypes one shared Cross Link hive for two friends, alternating after a valid link or pass. No timer or leaderboard entries; all existing solo modes are unchanged. Private invite/reply codes exchange WebRTC setup; same-Wi-Fi first, with optional public STUN for direct Internet pairing and no configured relay or signaling service.
- Type checking, 31 tests, offline build and simulated two-window play passed. Native WebRTC could not find usable connection candidates in the test environment. Two-device testing on the same Wi-Fi and different networks is pending. Do not treat this draft as live or tested across real devices.

## Handoff snapshot · 2026-12-20 (Malaysia) · Cross Link co-op preview is live

- JB approved [PR #4](https://github.com/tanjbmath/mathchime/pull/4). The two-person icon beside **Start** opens co-op from [Cross Link](https://tanjbmath.github.io/mathchime/?mode=cross); [direct room link](https://tanjbmath.github.io/mathchime/?mode=cross&coop=1). Two friends exchange private invite/reply codes and alternate turns on a shared untimed hive. The larger Start button still runs the original solo mode; solo scores and leaderboards are unchanged.
- [Release `3884405`](https://github.com/tanjbmath/mathchime/commit/38844051c5c06f86024c2b7d07ec6e2a0d0aaf9c) · [Pages deployment](https://github.com/tanjbmath/mathchime/actions/runs/50639504130). The public root and legacy standalone match the tested build. Verified co-op entry by touch and keyboard at four screen sizes; the two-window game flow was simulated. Real play on two devices is still unverified. Start on the same Wi-Fi; different networks may need a future relay.

## Handoff snapshot · 2026-12-20 (Malaysia) · Tide Chime short room codes

- JB chose six-character room codes for Cross Link co-op. [Draft MathChime PR #5](https://github.com/tanjbmath/mathchime/pull/5) automates the WebRTC invite/reply exchange through an optional HTTPS signaling service. Codes expire after five minutes. Manual invites are still available and remain the live default. No hosting service, relay or new public endpoint has been activated.
- The HTTP pairing service passed 3 tests and the game passed 31 tests. In a browser test, the real local service paired two windows with a simulated WebRTC channel; real-device and cross-network play still need verification. See [preview and deployment notes](https://github.com/tanjbmath/mathchime/blob/preview/short-room-codes/COOP.md#optional-short-room-codes-staging).

## Handoff snapshot · 2026-12-20 (Malaysia) · Tide Chime online co-op

- JB wants one short code that friends can use across Wi-Fi and mobile networks, without exchanging reply codes. [Draft PR #6](https://github.com/tanjbmath/mathchime/pull/6) previews Lumvee-style PeerJS Cloud pairing with six characters, host approval, and a manual fallback. It replaces the separate signaling host for this approach; [draft #5](https://github.com/tanjbmath/mathchime/pull/5) remains a self-hosted alternative.
- All 35 tests passed and simulated two-window browser turn-taking worked. No relay provider is active and production remains unchanged. Before publishing for cross-network play, wire up a TURN relay and verify both Wi-Fi-to-mobile play and the relay fallback.

## Handoff snapshot · 2026-12-20 (Malaysia) · Free relay provisioned for Tide Chime

- A dedicated Metered app has the no-card Global 500 MB monthly trial active, with no paid overages. The dashboard showed its first quota renewal on 20 January 2027. The 20 GB tier requested a card and was not selected.
- [Draft PR #6](https://github.com/tanjbmath/mathchime/pull/6) includes optional Metered credential delivery in addition to PeerJS Cloud room codes. All 36 tests passed, and a real request returned TURN servers. The cloud browser did not complete relay setup, so no real cross-network game has been verified and the draft has not been published. No provider key is stored in either repo.

## Handoff snapshot · 2026-12-20 (Malaysia) · Tide Chime short rooms live

- JB approved publishing [PR #6](https://github.com/tanjbmath/mathchime/pull/6). [Cross Link Co-op](https://tanjbmath.github.io/mathchime/?mode=cross&coop=1) defaults to a six-character PeerJS room code and host acceptance. TURN is available via the no-card Metered preview; a credential-service failure no longer prevents direct pairing. Manual invites remain available; solo modes and scores are unchanged.
- Release [`08ae078`](https://github.com/tanjbmath/mathchime/commit/08ae078c510600af5e6c830b9d0873d25119996d). Both live HTML entry points match the tested build. 37 tests passed; simulated room flow and offline entry were checked at four sizes. Real Wi-Fi-to-cellular play and actual TURN selection still need two-device validation. The browser only receives a narrowly scoped browser-publishable configuration and temporary relay credentials; no signing secret is in the repo.

## Handoff snapshot · 2026-12-21 (Malaysia) · Project Arcade in-app screenshots

- JB approved [PR #1](https://github.com/tanjbmath/home/pull/1). [Project Arcade](https://tanjbmath.github.io/home/) now shows real captures of a Tide Chime Cross Link round, MiniSTEP's Foxwood Village, STEP's built-in sample workspace, and NumVote's built-in response sample. No student or account data is in the shots. Lumvee artwork, all Try buttons, and full-site links are unchanged.
- [Release `37c8751`](https://github.com/tanjbmath/home/commit/37c875120485853a64a1f6576816e5fe547c5384) · [Pages deployment](https://github.com/tanjbmath/home/actions/runs/50663425468). Tested desktop and phone layouts; live HTML and all four screenshots match the approved preview. The installable homepage shell caches the new images.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn district gold balance preview

- JB reported that district allocations consumed too little, leaving excess gold in the treasury. [Draft PR #17](https://github.com/tanjbmath/gameon/pull/17) keeps the first 30 foreground minutes unchanged, then phases in a higher gold contribution from work and trade. Higher-level projects spend more from district funds. No retroactive deduction, slider-linking change, or change to dungeon rewards.
- A seeded four-hour 1× simulation (walking skipped) left 9,945 gold in the treasury versus 17,015 before, with matching district levels and watch rank. The extra contribution is earmarked for districts; this is not a cap on district reserves. The draft is not merged or deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn landmark store and town planning preview

- JB wants a top-bar store that gives surplus treasury gold a use. [Draft PR #18](https://github.com/tanjbmath/gameon/pull/18) exposes the 40 existing Lumvee2 landmarks in GameOn as cosmetic commissions. Equipment is a future tab. Crews build on safe owned land first; only obsolete unoccupied décor can be cleared when no open lot fits. Important buildings and heritage are protected, and unsited orders cost nothing or are refunded. No changes to Lumvee2 or live GameOn.
- Placement was already automatic. The draft keeps Forest organic, favours road-facing lots from Medieval, then prioritises aligned rows from Industrial onward. The legal-placement fallback remains; existing buildings and era rebuilds stay where they are. This is separate from the district funding draft (#17).

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn Gold Store and budget release

- JB approved shipping the [district gold rebalance #17](https://github.com/tanjbmath/gameon/pull/17) and the [Gold Store and era-aware placement #18](https://github.com/tanjbmath/gameon/pull/18) together. [GameOn is live](https://tanjbmath.github.io/gameon/) at [release `ea31af2`](https://github.com/tanjbmath/gameon/commit/ea31af22f1ac0ddd075d078fdb46aa3b7834c712) ([Pages run](https://github.com/tanjbmath/gameon/actions/runs/50733411172)). Both changes are in the same deployment; Lumvee2 is unchanged.
- Players spend treasury gold at the top-bar Gold Store to commission any of 40 existing Lumvee2 landmarks. Equipment is a placeholder. Crews choose a safe owned site before clearing obsolete unused décor. A queued landmark cannot take the last builder from a funded first-era rebuild. New later-era construction favours orderly placement; existing sites are not moved. The funding rebalance applies to new gold as the town grows, not saved balances.
- The combined build passed 524 tests (one skipped). A phone-sized Chromium session verified both the updated budget panel and the purchase/refund/construction flow before the deploy.

## Handoff snapshot · 2026-12-21 (Malaysia) · First-person hero town preview

- JB asked to control a hero from first person with a joystick. [Draft GameOn PR #19](https://github.com/tanjbmath/gameon/pull/19) adds **Heroes → First-person view** for recruited heroes available in town. Use a floating left-side joystick to move and drag the right side to look; desktop also supports WASD and arrow keys. Town view restores the overhead camera.
- This uses the existing 3D town, checks buildings, standing castle walls, water and map access, and changes no saves, combat or dungeon controls. Camera position is session-only. This draft is not merged or deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn first-person walking visuals

- [Draft GameOn PR #19](https://github.com/tanjbmath/gameon/pull/19) now previews the recruited hero’s original sleeves and hands swinging low as they walk in town. Swing follows actual movement, settles at rest, and stays static with reduced motion. No camera bob, weapons, combat, dungeon or save changes. The draft is not live.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn first-person framing

- JB asked to push both hero hands toward the screen edges. [Draft GameOn PR #19](https://github.com/tanjbmath/gameon/pull/19) now frames the hands in the lower outer corners on portrait and wide screens, with an asymmetric rest pose and a clear view down the middle. The steady camera, alternating walking swing and reduced-motion behavior remain. The draft is not deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn resident favor preview

- JB chose **Help a resident** as GameOn’s first activity for the hero’s first-person town view. [Draft PR #19](https://github.com/tanjbmath/gameon/pull/19) now includes one optional parcel delivery: approach an outdoor resident, take their parcel, and follow the direction cue to Coppercross Market. The parcel survives view changes and reloads. Handing it over records a single thank-you in the Journal, without a timer, resource payout, or progress gate. The approved corner framing stays, and the draft is not live.

## Handoff snapshot · 2026-12-21 (Malaysia) · Enterable Rowan Cottage preview

- JB approved trying one furnished house before expanding to the town or co-op. [Draft GameOn PR #19](https://github.com/tanjbmath/gameon/pull/19) previews the red Forest-era Rowan Cottage: open the door in first person, walk around the room, talk to caretaker Mira, then return to the same street spot. The interior is loaded on demand and uses the existing renderer and original town props. Room position, furniture and conversation are not saved, other houses are unchanged, and co-op is not included. This is not live.

## Handoff snapshot · 2026-12-21 (Malaysia) · One first-person interaction button

- JB removed Rowan Cottage’s exit panel and persistent Leave button. In [draft PR #19](https://github.com/tanjbmath/gameon/pull/19), one small contextual button says **Open** only when the hero is close and facing the door, from either side. It says **Interact** near a resident or at the parcel handoff; no available action means no button. Desktop E uses the same action. Browser-verified facing on both sides, Mira, an outdoor resident, and parcel pickup. Still not live.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn desktop and touch camera controls

- JB requested standard desktop mouse-look with WASD and separate movement/look fingers on phones and tablets. [Draft PR #19](https://github.com/tanjbmath/gameon/pull/19) captures the desktop mouse for look without dragging; Esc releases it, E interacts, and drag/arrow-key controls remain as fallbacks. Touch stays split: left floating joystick, right-side drag, with simultaneous input. Portrait prompts the player to rotate, dismisses automatically in landscape, and allows continuing in portrait.
- Verified real desktop mouse capture in Chromium, the denied-capture fallback, phone and tablet-sized rotation guidance, and two-finger walking and looking. Physical devices were not tested. This draft is not live.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn first-person town release

- JB approved shipping the accumulated first-person work in [PR #19](https://github.com/tanjbmath/gameon/pull/19). [GameOn is live](https://tanjbmath.github.io/gameon/) at [release `1c484aa`](https://github.com/tanjbmath/gameon/commit/1c484aa7b7bc0fe964fd374696c3a54c13157c9a) ([successful Pages run](https://github.com/tanjbmath/gameon/actions/runs/50758199534)). Open **Heroes → First-person view** on a recruited hero available in town.
- The release includes corner-framed walking hands, WASD and captured mouse-look (E interacts, Esc frees the mouse), split touch controls with an optional landscape prompt, a contextual Open/Interact button, one parcel favor and Journal entry, and a walkable Forest-era Rowan Cottage with Mira. Other houses, co-op and dungeon controls were not changed.
- Verified the live HTML and all seven checked assets matched the reviewed production build. Local tests passed (537, one skipped); Chromium walkthroughs covered the cottage, parcel, mouse capture and two-finger touch. Physical devices were not tested.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn raid spectator preview

- JB asked to stay at ground level when the selected hero is called to defend. [Draft PR #20](https://github.com/tanjbmath/gameon/pull/20) follows the actual defender at Westwatch while retaining look control. The existing simulation handles movement and attacks; player movement and nearby interactions return only when the hero is available again, from the original street or cottage spot. An ongoing defense can also be opened from Heroes → Spectate raid. Combat rules, rewards, saves and dungeon controls are unchanged. This is not live.

## Handoff snapshot · 2026-12-21 (Malaysia) · Raid spectating through the hero’s eyes

- JB chose **Through the hero’s eyes**, superseding the behind-the-hero preview. [Draft PR #20](https://github.com/tanjbmath/gameon/pull/20) follows the defender’s eye position and shows the hero’s hands and equipped weapon on the existing strike timing. The hero fights automatically; look stays with the player, and movement resumes at the previous street or cottage position. Raid outcomes and controls outside this view are unchanged. Not deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · Townsfolk dialogue preview

- JB requested first-person conversations with townsfolk. [Draft PR #20](https://github.com/tanjbmath/gameon/pull/20) retains the raid camera and adds short contextual lines for available outdoor residents, Westwatch guards between raids, and Mira inside Rowan Cottage. Named voices, current roles and work, season and local era supply varied lines. Talking doesn’t pause town work or change resources. The existing market parcel is an explicit opt-in after a greeting, not assigned by saying hello.
- Browser-verified with Maple: normal conversation, optional parcel offer, explicit acceptance and a different next line. Not live.

## Handoff snapshot · 2026-12-21 (Malaysia) · Child-friendly townsfolk dialogue

- JB asked for GameOn dialogue that children can understand easily. [Draft PR #20](https://github.com/tanjbmath/gameon/pull/20) now uses everyday words, one or two short sentences per bubble, and gentle jokes rather than long explanations. Directions for the optional market parcel remain explicit. The revision is text-only and not deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · Child-friendly GameOn story text throughout

- JB asked to apply the short, friendly style beyond first-person conversations. [Draft PR #20](https://github.com/tanjbmath/gameon/pull/20) also simplifies Rowan’s existing English, Malay and Chinese advice and era hints, visitor and incident messages, castle and town Journal stories, and dungeon guidance. Preserve the underlying rules, names, requirements, rewards, and old saved Journal entries. Review-gallery copy and MiniSTEP questions are out of scope. Production-build browser spot-check verified a visitor message and opening note in the Journal. Not live.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn first-person raids and dialogue live

- [PR #20](https://github.com/tanjbmath/gameon/pull/20) merged as `adebe01` and is [live on GitHub Pages](https://tanjbmath.github.io/gameon/). During a Westwatch defense, the player can look through the hero’s eyes while the hero fights automatically. Walking and interactions return at the prior town or cottage position. The separate dungeon camera is unchanged.
- First-person conversations with available residents, guards between raids, and Mira use short, friendly lines. The market parcel is optional. Rowan’s existing English, Malay and Chinese advice, town updates, Journal stories and dungeon prompts use the same child-friendly style. Game rules, rewards and existing saved entries are unchanged.
- GitHub Pages passed its build and deploy checks. The live game’s HTML and main gameplay JavaScript and CSS matched the tested production build; 548 tests passed locally, one skipped.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn first-person controls audit

- Reviewed the shipped first-person controls against [Minecraft Bedrock touch controls](https://www.minecraft.net/en-us/article/1-19-50-update-available-bedrock) and [Roblox's interaction prompts](https://create.roblox.com/docs/ui/proximity-prompts). GameOn already has desktop mouse look and movement keys, split touch movement/look, and obstruction checks. Reproduced in the targeting code: with one nearby resident behind the hero and one slightly farther in front, the resident behind wins. Doors already require facing but have no target marker.
- Recommended (not yet implemented): show a soft focus marker naming the visible target; use the existing E / touch action for Talk, Open, and Deliver; scale touch turning by screen size and add sensitivity settings; keep the player's look direction in dialogue. Keep raid viewing through the hero’s eyes, add a clearer automatic-defense and control-return cue, and prioritize one short repeatable town favor over adding a sandbox hotbar or jump button. No game changes or deployment from this audit.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn first-person polish preview

- JB approved implementing all four audit recommendations. [Draft PR #21](https://github.com/tanjbmath/gameon/pull/21) adds named focus prompts for visible interactions, viewport-relative touch turning with a saved look-speed slider and portrait preference, steady framing during dialogue, and explicit raid/return/control-restored messages. The camera stays through the hero’s eyes.
- Added a repeatable evening favor: pick up a lantern on the west road, follow the guide to the Westwatch keeper, and watch the keeper light the post. The lantern can be carried past dawn, survives reloading, and gives a Journal entry rather than resources. Existing raid rules, dungeon controls, Classic and town progression are unchanged. Draft only; not live.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn first-person polish live

- [PR #21](https://github.com/tanjbmath/gameon/pull/21) merged as `e2d7acd` and is [live](https://tanjbmath.github.io/gameon/). In Heroes → First-person view, nearby visible targets show a named action; dialogue leaves the view in place. Look speed and the rotation-reminder choice are saved on the device, and touch turning is consistent across orientations. Raid messages say what the hero is doing and when movement returns. Dungeon controls and town progression are unchanged.
- The repeatable dusk favor starts on the west road: take a lantern to the Westwatch keeper and see the post light up. No countdown or resource reward; a carried lantern survives reload and a handoff leaves a Journal entry.
- [GitHub Pages run](https://github.com/tanjbmath/gameon/actions/runs/50770765147) passed. The live entry page, gameplay JavaScript, CSS, and lantern model matched the reviewed release build. The phone-sized Chromium smoke test opened the first-person view, dusk favor guide, and Look settings.

## Handoff snapshot · 2026-12-21 (Malaysia) · Private GameOn first-person co-op preview

- JB approved separate characters and first-person cameras for a host and one guest in the same outdoor town. [Draft PR #22](https://github.com/tanjbmath/gameon/pull/22) adds **Co-op → Host a visit**, a 10-character code or link, and explicit **Let them in** approval. The host uses **Heroes → First-person view**; the guest chooses **Walk in first person**. Both see the other's character. Guest access is a temporary walk only: no shared interior, dungeons, town edits, rewards, chat, or player-save writes.
- Built with the existing vendored PeerJS transport in a separate GameOn namespace and render-only snapshots, with no new dependency or database listener. Two Chromium contexts on an instrumented transport verified independent keyboard/touch movement in both directions, unchanged guest save, and clean exit. A native WebRTC connection did not establish in this test environment; two physical devices still need a real connection check. Not deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · Rowan Cottage co-op preview

- [Draft GameOn PR #22](https://github.com/tanjbmath/gameon/pull/22) now lets a guest enter and leave Rowan Cottage independently in first person. Face the door and use **Open door** (E or touch). The host and guest see each other when inside together. Guests can walk around but cannot move furniture, start quests, or change either save. Other houses and dungeons remain out of scope.
- The host checks the guest's access and movement while the existing cottage loads on demand. No added database listener, runtime dependency, or persistent door state. The production build and 558 local tests passed (one skipped). A simulated two-browser walkthrough covered both players entering and the guest leaving independently. Actual two-device WebRTC still needs a test. Not deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn co-op nicknames

- [Draft PR #22](https://github.com/tanjbmath/gameon/pull/22) adds an optional nickname when hosting or joining a first-person visit. The guest’s nickname appears in the approval request, and both nicknames appear above the characters outdoors and inside Rowan Cottage. Blank names keep the Host and Guest labels.
- Nicknames are limited to 20 characters, remembered on the device separately from the town save, and shared only with the other player in the private visit. No account name, new database listener, or save migration is needed. Not deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn walkable town interiors plan

- JB wants all proper finished buildings with a visible usable door to be enterable in first person. [Design draft PR #23](https://github.com/tanjbmath/gameon/pull/23) maps interiors by purpose and building era, with open stalls and pavilions staying walk-through and gates staying passages. Audit the actual rendered exterior variants before promising individual doors.
- Proposed first playable batch: keep Rowan’s Cottage unchanged, then Greenroof Cottage, Woodcutters’ Shop, Owlcrest Schoolhouse, and Willowrest Clinic. Reuse lightweight room parts without reusing identical layouts. Guests enter independently with read-only access and only see each other when inside the same building. Town simulation and saves stay intact. This is a design draft, not implemented or deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · First walkable GameOn interiors

- JB approved the first playable batch from the interiors catalogue (#23). [GameOn draft PR #24](https://github.com/tanjbmath/gameon/pull/24) adds Forest-era Greenroof Cottage, Woodcutters’ Shop, Owlcrest Schoolhouse, and Willowrest Clinic as distinct first-person rooms. Rowan Cottage is unchanged. Face a door and use Open door (E or the touch button) to enter or return to the same street approach.
- Rooms load on demand. Town time keeps running unless paused; no new yields, save fields, residents or network listeners. Later-era rooms, occupant activity and guest access to these four rooms are follow-up work; co-op draft #22 is separate. This is preview work, not merged or deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn working-town interiors preview

- JB asked to continue the walkable interior work. [Draft PR #24](https://github.com/tanjbmath/gameon/pull/24) now contains both solo Forest batches: the first four rooms plus Windwhistle Mill, Coppercross Weigh House, Firefly Lodge and Rangers’ Lodge. Visual highlights are the turning mill wheel, beam balance, lodge stage and trail map. The weigh house and Firefly Lodge open at their off-centre exterior doors, not at the forge or patio.
- This is a preview, not merged or deployed. Open market stalls and garden gates do not open room scenes. Existing saves, town simulation, Rowan Cottage and Classic remain unchanged. Later-era variants, public landmarks, live room occupants and co-op access for the new rooms are still separate work.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn Medieval interiors preview

- JB asked to continue and check coverage. [Draft PR #24](https://github.com/tanjbmath/gameon/pull/24) now previews eight Forest and four Medieval interiors, plus the already-live Rowan Cottage. New Medieval rooms are Greenroof Stone Cottage (loom and hearth), Owlcrest Scriptorium (manuscripts and lectern), Willowrest Infirmary (remedy shelf and screened bed), and Firefly Inn (hearth and tavern counter).
- The room follows the site's actual finished exterior, not the overall town era. Owlcrest and Willowrest use fitted timber doors on the street side of their shared model; the prompt waits for the matching model and door. Desktop Chromium and simulated touch walkthroughs covered entry, movement and same-door exit. No save format, town progression or co-op changes.
- Not merged or deployed. Remaining proper buildings, castle and other enclosed landmarks, Industrial through Space variants, and guest access are not covered by this draft. Open stalls and gates do not count as rooms.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn Medieval door pass complete in draft

- [Draft PR #24](https://github.com/tanjbmath/gameon/pull/24) covers 30 enclosed Medieval district variants and all four signature castle rooms: Fortified Great Hall, Crown Manor, Roseglass Cathedral and Copperbell Hall. The prior eight Forest interiors and existing Forest Rowan Cottage remain. Each town still builds only one castle signature.
- The [coverage catalogue](https://github.com/tanjbmath/gameon/blob/preview/forest-town-interiors/MEDIEVAL_INTERIOR_COVERAGE.md) distinguishes working doors from open market stalls and sheds, wells, gates and doorless kiln art. The asset audit and populated-town navigation tests checked actual door fronts and tight plots. The castle rooms are available only after construction and remain accessible after the town advances. All four castle rooms were walked in desktop Chromium; representative district rooms were checked with simulated touch.
- Room art is loaded on demand with a four-room recent cache. No guest access, world progression, economy, save schema or Classic changes. Later eras and non-catalogue special/store sites are separate. The PR is still a draft; nothing was merged or deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn dungeon pause

- JB wants GameOn to focus on the living town and current features. [Draft PR #25](https://github.com/tanjbmath/gameon/pull/25) switches off dungeon gates, entry, rewards, rare equipment effects and menus, including the Equipment store tab. The loading art returns to a town scene. Dungeon code, assets, historical entries, earned gear and trophies remain intact. Existing runs are parked without advancing; their parties return to town duty.
- Hero recruitment, standard defense kit, Westwatch raids, first-person town play and landmark commissions still work. No work on new dungeon content or equipment until requested. This is separate from interiors and co-op and is not deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn town interiors and dungeon pause live

- [GameOn is live](https://tanjbmath.github.io/gameon/) with [PR #24](https://github.com/tanjbmath/gameon/pull/24) and [PR #25](https://github.com/tanjbmath/gameon/pull/25) in [release `e64f60d`](https://github.com/tanjbmath/gameon/commit/e64f60d5d09245a964cf3a6e73a5cf4cedf31571). First-person play adds eight Forest rooms, 30 enclosed Medieval district rooms, and the town’s one completed castle landmark (four possible designs). Rowan Cottage stays as before. Face a usable door and press E or tap Open door; open stalls, wells and gates are not rooms. Later-era rooms and the separate co-op draft #22 were not shipped.
- Dungeon gates, rewards, equipment changes and rare gear effects are off. Code and assets remain in the repository; earned items and unfinished runs remain in saves. Heroes still defend Westwatch with their standard kit, town progress continues, and the Gold Store still sells landmarks. The menu no longer shows Equipment.
- [Pages build and deploy](https://github.com/tanjbmath/gameon/actions/runs/50811537754) passed. The live HTML and ten assets matched the combined tested build; phone-sized touch testing covered a Medieval door and returning to the same street approach.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn camera and fullscreen correction

- [Draft PR #26](https://github.com/tanjbmath/gameon/pull/26) hides the selected hero's standing Westwatch model from all first-person town views, not just when a raid is being tracked. Hands, other residents and the overhead model remain visible. The mobile play overlay now offers browser Full screen; if an embedded tab blocks it, open GameOn directly in Chrome. The splash uses a different in-game Medieval town capture and says Towns & Trials; Classic retains its Epochs splash.
- Chromium touch checks covered the local model, remaining guards, the real fullscreen toggle and blocked fallback, as well as both portrait and landscape splash images. Physical Android browser bars were not tested. This is a draft, not deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn camera, fullscreen and town splash live

- [PR #26](https://github.com/tanjbmath/gameon/pull/26) shipped to [GameOn](https://tanjbmath.github.io/gameon/) in [release `56ca2ce`](https://github.com/tanjbmath/gameon/commit/56ca2ce5677eccdfecaec6a56850d3d1142fa8f0). The active hero's town model no longer appears in that hero’s first-person view; hands and other townsfolk remain visible. The **four-corners icon** next to **Look settings** toggles browser fullscreen. If the host app blocks fullscreen, open the game directly in Chrome.
- The current campaign opens with an in-game Medieval town capture labeled Towns & Trials. Classic keeps the Epochs splash, and save data is unchanged. [Pages release workflow](https://github.com/tanjbmath/gameon/actions/runs/50818224318) passed. The fullscreen control was tested with Chromium touch emulation, not a physical Android device.

## Handoff snapshot · 2026-12-21 (Malaysia) · Walk-through Forest tents

- [Draft GameOn PR #27](https://github.com/tanjbmath/gameon/pull/27) lets the first-person hero walk underneath the finished Lantern Circle, Festival Pavilion and Storytellers’ Pavilion tents without a door prompt. The original full building footprint blocked the opening. Tent posts and solid furniture still block movement. Separate era models, construction, citizens’ routes and saves are unchanged. Not deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn Forest tents live

- [PR #27](https://github.com/tanjbmath/gameon/pull/27) is live in [GameOn](https://tanjbmath.github.io/gameon/) at [release `be5430f`](https://github.com/tanjbmath/gameon/commit/be5430f7b175f264f798a93b56ebc560f030e715). First-person players can walk under the finished Lantern Circle, Festival Pavilion and Storytellers’ Pavilion Forest tents without a door prompt. Posts and solid furniture still block movement. Later-era models, building placement, NPC routes and saves are unchanged.
- The production build and [Pages release checks](https://github.com/tanjbmath/gameon/actions/runs/50824875435) passed. Keyboard and simulated touch both walked under the existing Lantern Circle and out the other side.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn private co-op live

- [PR #22](https://github.com/tanjbmath/gameon/pull/22) is live in [GameOn](https://tanjbmath.github.io/gameon/) at [release `26b311e`](https://github.com/tanjbmath/gameon/commit/26b311ebc536915f73922debaaf7527da18cd87a). On the town screen, tap the **two-person icon next to Gold Store**, then **Host a visit**. Share the invitation link or 10-character code, and tap **Let them in** when the request arrives. A guest can open **Join a friend** from the same menu. The host opens **Heroes → First-person view** on a recruited hero.
- One guest can walk outside or enter and leave the original Rowan Cottage. Optional nicknames appear on the other player. Guest movement cannot edit either save; other interiors remain solo. This release retains the tent, camera, fullscreen and dungeon-pause fixes.
- [Pages release workflow](https://github.com/tanjbmath/gameon/actions/runs/50825847037) passed. Two-browser simulated transport verified approval, Rowan Cottage and nicknames; the test environment could not complete native WebRTC, so physical-device and cross-network connections remain unverified. No new relay was added.

## Handoff snapshot · 2026-12-21 (Malaysia) · Co-op guest interiors preview

- [Draft GameOn PR #28](https://github.com/tanjbmath/gameon/pull/28) extends read-only guests from Rowan Cottage to all previously-enterable first-person rooms: eight more Forest layouts, 30 Medieval district variants, and the town's one completed castle landmark (four possible layouts). Doors use the real host position check, and guests and hosts see each other only in the same building or outdoors. Guests don't edit the world, furniture, quests or saves. Open stalls and buildings without interiors remain outdoors.
- Build and 21 focused tests passed, including all supported door variants. A simulated two-browser visit checked entry, visibility, and independent return to the street in Greenroof Cottage and Roseglass Cathedral without modifying either save. The earlier co-op release worked on JB's devices. This draft is not yet live; once released, both players should reload and create a fresh invite because the room protocol changed.

## Handoff snapshot · 2026-12-21 (Malaysia) · GameOn guest interiors live

- [PR #28](https://github.com/tanjbmath/gameon/pull/28) shipped to [GameOn](https://tanjbmath.github.io/gameon/) in [release `fb762f6`](https://github.com/tanjbmath/gameon/commit/fb762f6622f1fdca9fe5ff5a5698ace7e724e0bc). Both players must reload and use a fresh invitation. Guests can use **Open door** or **E** at every existing first-person room: Rowan Cottage, eight other Forest rooms, 30 Medieval variants, and the town’s completed castle landmark.
- Host and guest enter/exit independently and share avatar visibility only outdoors or in the same building. Guests cannot alter the town or either save. Buildings with no interior and open stalls are unchanged. [Pages deployment](https://github.com/tanjbmath/gameon/actions/runs/50829710117) passed. The expanded room flow was checked in two simulated browsers; physical-device co-op for this updated protocol was not retested.

## Handoff snapshot · 2026-12-21 (Malaysia) — GameOn resident direction

- GameOn / Lumvee: Towns & Trials is shifting from town manager to playable resident. Keep the overhead view; first person controls the player's own customizable townsperson. Town construction and research run independently; no player-facing town resources, treasury, or district budget allocation. Heroes arrive as NPCs. Former Gold Store landmarks are built automatically at substantial town milestones. Keep dungeon/equipment code disabled, not deleted.
- District leads offer optional, repeatable jobs. One skill per district; **10 completed jobs in that district per level**, including repeats. Higher skill raises later wages in that district only. Wages go to the resident's personal purse.
- The resident owns a cottage with a fenced garden. Use personal wages for interior and exterior decorations; re-placing owned items is free. The first design uses fixed fitting spots, not freeform furniture editing. Private home decorating never gives guests write access to the town or save.
- These are the approved design decisions for the in-progress resident draft, not a live release. Keep the existing public build in place until release is approved.

## Handoff snapshot · 2026-12-21 (Malaysia) — GameOn cottage rest

- The private cottage bed supports **Lie down** and **Get up** (or **E**) in [draft PR #29](https://github.com/tanjbmath/gameon/pull/29). Rest changes the first-person view only; the town clock and NPC routines proceed normally, and no time skips or rewards are applied. Chromium verified getting up again and the town clock advancing during rest. Not deployed.

## Handoff snapshot · 2026-12-21 (Malaysia) — GameOn job animations and Owlcrest class

- [Draft PR #29](https://github.com/tanjbmath/gameon/pull/29) now gives each field job distinct first-person movement and visual feedback. Rock mining visibly cuts away a larger slice on each strike and breaks off chunks. Deliveries show their carried items; sweeping, planting care, farming, fair setup and patrol have distinct responses. Payout and skill progression are unchanged.
- Owlcrest adds a second paid job: enter the schoolhouse, sit at a desk, and correctly answer one Hard-only arithmetic question. The classroom reuses the canonical MiniSTEP arithmetic generator locally, with no difficulty picker, account requirement or student data. A correct answer pays once and advances Knowledge. Nothing deployed.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn store, classroom rounds and visitor work

- [Draft PR #29](https://github.com/tanjbmath/gameon/pull/29) now uses a full ten-question MiniSTEP Hard arithmetic round in Owlcrest. Scores are 10/5/0 for first try, retry and missed answers. A completed round needs at least 70/100 to earn wages and Knowledge credit once.
- **Player** shows district skill levels and equipped cosmetics. **Personal Store** sells cosmetic equipment plus interior and exterior decorations with earned gold only; equip from Player or place with Decorate at home. The town’s finances are unaffected.
- Guests can still explore and enter shared buildings. **Work** offers repeatable jobs in the host scene. The guest keeps base wages and skill credit in their own save; no store, decoration editing, or writes to the host town. Verified in a simulated-host browser; real two-device network test still pending. Draft only, not deployed.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn Zodiac garden flowers

- [Draft PR #29](https://github.com/tanjbmath/gameon/pull/29) adds the 24 original Lumvee2 Zodiac plants to **Store → Zodiac Flowers** at 42 personal gold each. Direct purchases, no seeds, waiting or random draw. **Decorate → Flowers** plants three flowers at a time in the cottage garden; owned plants can be swapped for free. The existing fifty non-Zodiac varieties and the old Fernbank system are unchanged. Tested buying, planting and rendering all 24 original assets. Draft only, not deployed.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn rarity tiers and aim-to-place décor

- Rebalanced personal Store prices in [draft PR #29](https://github.com/tanjbmath/gameon/pull/29). The four unlock tiers use the lowest of **all nine** district skills: Lv 3, 5, 7 and 9. Starter goods remain available immediately. Zodiac flowers cost 120 personal gold at Lv 9, replacing the earlier draft price of 42. Ownership already earned is preserved and items remain cosmetic.
- **Decorate → Aim & place** works in first person inside the private cottage and on garden ground. The green/red footprint previews whether the aim point is clear; walls, fixtures, existing décor, the player, the doorway and garden gate cannot be blocked. Owners can move or put away items free. New placement coordinates save; old fitted spots stay compatible. This replaces the fixed-bed-only plan, while visitors remain read-only. Tested the skill gate, blocked gate placement and save/reload for both garden and interior. Draft only; not deployed.

## Handoff snapshot · 2026-12-22 (Malaysia) — Balanced GameOn Store and raised décor placement

- [Draft PR #29](https://github.com/tanjbmath/gameon/pull/29) now distributes 57 goods as 9 starters and 12 new choices at each all-skills tier (Lv 3, 5, 7 and 9). Every unlock tier has six Zodiac flowers (three Chinese, three Western) and six other goods. **All 24 Zodiac flowers cost 110 personal gold each** regardless of tier. Earlier ownership remains valid.
- Aim-to-place décor now checks real reachable, level surfaces and verifies the whole footprint and height. Small items can rest on suitable cottage tables and shelves or flat garden furniture. Edges, gaps, slopes and occupied spots reject placement. Rugs, trees and large furniture stay ground-only. Raised positions save with the cottage; visitors still cannot edit the host’s home. Draft only, not deployed.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn resident life released

- [PR #29](https://github.com/tanjbmath/gameon/pull/29) shipped to [Lumvee: Towns & Trials](https://tanjbmath.github.io/gameon/) at `7ff9fcc`. [GitHub Pages deploy and entry verification](https://github.com/tanjbmath/gameon/actions/runs/50851101047) passed. The published entry returned HTTP 200 and exposed the new Player, Store and first-person controls. The cloud browser lacked WebGL; gameplay was exercised in Chromium during draft testing. The release checkout passed 603 tests with one skipped.
- The release includes customizable resident play, animated repeatable district jobs and personal wages, a Hard-only ten-question MiniSTEP classroom round, private cottage/garden with optional bed rest, personal equipment and décor Store, balanced all-skill tiers and 24 Zodiac flowers at 110 gold each, and aim-to-place on clear ground or fitting flat furniture surfaces.
- Co-op guests remain read-only in the host town and keep wages from their own visitor work. Guest wages were verified in a simulated visit; physical two-device co-op remains unverified. Reload both devices and open a fresh room before testing.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn riverbank fishing preview

- [Draft GameOn PR #30](https://github.com/tanjbmath/gameon/pull/30) adds optional first-person riverbank fishing. Face the water from a clear bank, cast with the existing interaction button or E, and reel in when the float dips. River perch is the only catch in this first version; the personal tally appears in Player.
- No bait, purchases, wages, skill changes or co-op guest fishing. The town keeps running; walking away cancels the line. Existing fishing art is reused. Build and 607 tests passed with one skipped. Draft only; not merged or deployed.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn riverbank fishing released

- [PR #30](https://github.com/tanjbmath/gameon/pull/30) is live in [GameOn](https://tanjbmath.github.io/gameon/) at [release `0e337e9`](https://github.com/tanjbmath/gameon/commit/0e337e9520ea39428b80b7b78edd0f403efa78fc). In first person, face the river from a clear bank, choose **Cast line**, then **Reel in** when there's a bite. River perch is the only fish; the catch tally saves under Player. This does not change wages, skills, or town progression; co-op guests cannot fish in this release.
- [Build and Pages deployment](https://github.com/tanjbmath/gameon/actions/runs/50915184315) passed. The public HTML and fishing bundle matched the tested build. Desktop keyboard and emulated-touch browser tests verified casting, catching once, and the saved tally after reload.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn resident progression audit

- Audited the released resident build at `0e337e9`. There are 11 jobs and nine skills; with ten completed jobs per level, the all-skill Store gates at Lv 3/5/7/9 take 180/360/540/720 jobs from a new save. A no-spend model using one ordinary job per district earned 10,630 gold by Lv 9 versus 4,256 gold for the listed 57 goods. The main bottleneck is eligibility and variety, not prices. Resident jobs pay the personal purse, not town progress. The separate era clock still has 9/18/32/56 foreground-hour floors plus town prerequisites; resident mode does not grant the old away-income benefit.
- Recommended for review, not approved or implemented: prototype one Forest-era Riverside Landing project. Keep autonomous construction, high landmark milestones, personal wages, and ten jobs per skill level. Let optional contributions from different activities leave a visible mark, add district rewards and a compact pinned Journal goal, and keep all-rounder tiers for prestige rather than most aspirational items. Preserve all 24 Zodiac flowers at 110 gold; keep one fish species for the prototype. Prefer new ways to play in each era over longer timers, mobile-heavy assets, daily pressure or reactivating dungeons.
- Design references: [Fantasy Life i](https://www.fantasylife.jp/fli/en/life/) for distinct job paths; [Stardew Valley](https://www.stardewvalley.net/about/) for shared goals and resident stories; [Animal Crossing](https://animalcrossing.nintendo.com/new-horizons/explore/) for visible collections; [Palia](https://www.palia.com/news/the-skills-of-palia) for skills that unlock new things to do. Fresh desktop Chromium smoke tested creator, Jobs, real mining interactions and saved wages (script positioned the player); 69 focused tests passed. No game changes or deployment; physical mobile and genuine two-device co-op remain separate checks.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn Riverside Landing story preview

- JB approved an optional town story that guides the next step without gating the rest of play. [Draft PR #31](https://github.com/tanjbmath/gameon/pull/31) lets Moss introduce Riverside Landing and adds a pinnable Journal goal in first person. Help by bringing timber, delivering a market crate, or planting flowers; each is an alternative, not a checklist, and leaves different dressing at the landing. The landing opens even without help. Contributors can return for one Riverside sketchbook to place in their cottage. No changes to eras, wages, skill tiers, store prices, fish species or guest permissions.
- Build and 612 tests passed (one existing skip). Desktop Chromium and emulated landscape touch exercised separate contributions, the completed landing, reward persistence and the usual fishing prompt. Physical Android and real co-op were not tested. Preview only; main and the live game remain unchanged.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn dialogue layout rule

- JB approved the compact Riverside Journal mockup as the [standard for every GameOn dialogue](https://github.com/tanjbmath/gameon/blob/main/AGENTS.md#dialogue-layout-for-kids). Use a light translucent panel for the title and short update, one bold plain-language instruction if a choice is needed, and short, verb-first labels in individually framed choices. The key is that a child can tell where to read first and what they can select.
- For the Riverside revision: amber **Bring wood**, blue **Carry a crate**, pink **Plant flowers**; keep the job optional, remove the separate guide and map links, and show directions automatically in first person after a job is chosen. The approved visual is a design reference. This snapshot and the GameOn rule are documentation only; the mockup changes have not been implemented or published.

## Handoff snapshot · 2026-12-22 (Malaysia) — Playable Riverside Journal polish

- The approved compact child-friendly Journal layout is now implemented in [draft GameOn PR #31](https://github.com/tanjbmath/gameon/pull/31), not only in the mockup. A pale sage panel separates the town update from “Pick one job, or skip.” Amber **Bring wood**, blue **Carry a crate**, and pink **Plant flowers** are the only job controls. Selecting from either camera closes the Journal and automatically shows first-person directions. Closing without choosing leaves no route. The selected job restores after reload; no separate guide or map links.
- Riverside is the Forest template. Medieval, Industrial, Modern, and Space should each get an era-appropriate optional story with the same clear reading order and one-tap directions. Story participation must not gate advancement. Only Forest is built. Build and 612 tests passed (one existing skip); desktop Chromium verified both starting views and reload. Draft only; the game update has not shipped.

## Handoff snapshot · 2026-12-22 (Malaysia) — Forest and Medieval story chapters

- [Draft GameOn PR #31](https://github.com/tanjbmath/gameon/pull/31) now has four optional story cards: Riverside Landing and Forest Harvest Fair, then Medieval Market Day after the first Medieval building, and Castle Welcome after castle construction. Each follows the approved compact, child-friendly Journal layout. One tap selects a job and switches to first-person directions. The Journal can reopen earlier chapters, and switching keeps an unfinished delivery.
- The town prepares each event even if the resident skips it, so no story gates an era. Helping adds visible dressing and can earn one placeable cottage keepsake per story. No changes to gold, skills, shop prices, fish, town era requirements, or guest permissions. Industrial through Space are not yet built for this story system.
- The local production build passed and 616 tests passed (one existing skip). In-game Chromium verified Forest desktop and Medieval emulated landscape touch using saved town fixtures, including Journal choices, route, action and saved reward. Physical Android not tested. Draft only; changes are not live.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn expanded quests and job hand-ins

- JB requested ten story quests per Forest/Medieval era and more realistic paid jobs. [Draft PR #31](https://github.com/tanjbmath/gameon/pull/31) has **10 Forest and 10 Medieval** story quests, 3 alternative ways to help per quest. Offers appear as the town grows and can be done later; never block era progression. The [draft game plan](https://github.com/tanjbmath/gameon/blob/preview/riverside-landing/GAME_PLAN.md#forest-and-medieval-story-portfolios) lists all twenty.
- All 11 paid district jobs now have an explicit handoff and no instant wage from processing. Timberworks example: chop logs, carry them to the Woodcutters' Shop, saw planks, then bring the plank stack to a lead. The full Hard arithmetic round prepares a class sheet only after a pass; hand it in for wages and Knowledge. Existing gold, skills, job credits, and legacy in-progress steps are preserved. Guests follow the same work steps; a visitor counter covers snapshots that do not show an eligible lead. The host save is not modified. Quest keepsakes and fishing stay separate.
- Build and 617 tests passed (one existing skip). Browser verification confirmed the solo timber flow, zero gold after sawing, planks surviving reload, and wages paid once on explicit handoff. Draft only; no game deployment yet.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn job-first guide

- In [draft PR #31](https://github.com/tanjbmath/gameon/pull/31), an accepted district job takes priority in first person. Story progress and carried quest items are preserved, even on reload; the same story step returns automatically after handing in or leaving the job. Players can read the Journal during work, but cannot switch stories until the current job ends. This is not deployed.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn district leads

- [Draft PR #31](https://github.com/tanjbmath/gameon/pull/31) gives every district lead a regular outdoor meeting spot near its familiar landmark. Most of the time they are available there; they sometimes take a short walk or do a normal work round and come back. Westwatch can still leave for a raid. The job guide follows the available hand-in recipient and falls back to the meeting spot. The Jobs panel names the landmarks. Local simulation verified posts, walks and returns; Chromium verified talking to Moss and accepting work at the Timberworks post. Not deployed.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn stories and jobs live

- [PR #31](https://github.com/tanjbmath/gameon/pull/31) merged and deployed as [`0cd34e0`](https://github.com/tanjbmath/gameon/commit/0cd34e022c422984726e01e8103828700d356e26). [Play GameOn](https://tanjbmath.github.io/gameon/). Ships ten optional Forest quests and ten Medieval quests with three alternative ways to help, all eleven paid job workflows with hand-in before wages/skill credit, automatic job-first guide with story resuming at the saved step, and fixed outdoor district leader meeting places with occasional walks and normal tasks. Keeps the approved child-friendly dialogue rule and existing saves, gold, skills, independent town progression and shop prices. Later eras do not have story portfolios yet.
- Build and deployment workflow [50968495880](https://github.com/tanjbmath/gameon/actions/runs/50968495880) succeeded; local suite 620 passed with one existing skip. Public entry and the town/guest JavaScript bundles matched the tested release by hash. Local Chromium verified the solo timber flow, persistence, story pause/resume and Moss accepting work at the meeting post; simulated guest hand-ins passed earlier. Real-device WebRTC and phone testing remain unverified.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn four-part resident progression preview

- JB approved four sequential improvements and compact direction guides. [Combined draft PR #32](https://github.com/tanjbmath/gameon/pull/32) at [`82a22ab`](https://github.com/tanjbmath/gameon/commit/82a22ab5648d86d24abbe84b73813e1d3634c0a6) is **not merged or deployed**. Nine skills retain ten completed jobs per level and explicit paid hand-in. Each district now has commissions at levels 3, 5, 7 and 9 (36 new optional jobs), with progressively more checks/work steps and tool/gesture variations. Existing jobs and guest work remain intact; mastery commissions currently solo only.
- Three purchasable cottage upgrades and three garden upgrades, new decorative items and apparel; existing personal store price/tier rules and 24 zodiac flowers at 110 gold preserved. Six collectible fish include seasonal catches with lightweight size/tint variations; two rod upgrades improve bite timing and unlock species; Player collection preserves earlier perch count.
- Ten new optional story quests per Industrial, Modern and Space (50 total across five eras); three alternative contributions per story, no era gates. Later unlocks have a maturity-time fallback; older saves past Medieval without a castle can do the two castle-linked stories at Westwatch. The compact upper-edge job/story guide stays below top controls and retains job priority. Actual browser checks: 360px portrait, 844×390 landscape, tablet and desktop; phone store lock/overflow, desktop upgrade purchases and fishing collection. Final local build passed; 625 tests passed, one baseline skipped. Physical-device/co-op network testing not performed.
- Final preview head supersedes the previous hash: [`c4ae72a`](https://github.com/tanjbmath/gameon/commit/c4ae72a2cf02ff301baf4581b968b4082a30980f). Fish collection is a separate full-width responsive Player section with six readable species cards, not squeezed into the district skill grid. Verified phone two-column and desktop three-column actual in-game views; exact final build passed, 625 tests passed with one existing skip. PR #32 remains draft.

## Handoff snapshot · 2026-12-22 (Malaysia) — Illustrated fishing book and natural gathering

- JB requested pictured fish, choppable accessible natural trees, mineable rocks, pluckable grass/weeds, and Fernbank weeding. The same [draft PR #32](https://github.com/tanjbmath/gameon/pull/32) is now at [`5a94f2f`](https://github.com/tanjbmath/gameon/commit/5a94f2f94b592b8a77740166840110f7087b1efe), not merged/deployed. All six fish cards have original lightweight illustrations and responsive layout. Reachable public natural scenery can be harvested in first person: three strikes clear trees or rocks and leave visible collectable logs/stone; grass and weeds disappear on plucking. Pickups go into a saved personal bag, not immediate wages. Renewable scenery returns gradually; authored work fixtures, quest structures, owned decoration, and host scenery from guest visits are protected.
- Fernbank adds a repeatable five-step job: pull three actual weeds, write the report at an outdoor marked bench, hand it to the district lead for 8 base gold and one Stewardship credit. No payout until hand-in. Final exact build and 627 tests passed (one existing skip). Desktop Chromium actual handler verified three tree and rock strikes, loot, and final outdoor weeding report/hand-in with 0→8 gold; mobile grass pluck and illustrated collection verified. Browser camera setup was scripted for those tests; physical device and real network co-op not tested.

## Handoff snapshot · 2026-12-22 (Malaysia) — First-person vertical traversal

- JB requested jumping, stairs, ladders, and stepping-stone roof jumps. [Draft PR #32](https://github.com/tanjbmath/gameon/pull/32) now at [`6f3e80d`](https://github.com/tanjbmath/gameon/commit/6f3e80d693470bcc455db0b6781104e1ea464e43), unmerged. Adds actual ground/air physics, gravity, collision and safe landing, desktop Space and a compact touch Jump button. Timber Lookout offers rendered walkable stairs, a climbable ladder, and an authored sequence stone → lower annex roof → high lookout roof. Support heights match actual surfaces. Other rooftops are not yet enabled; no invisible platforms. Vertical traversal is currently solo-only and disabled during co-op visits to preserve the existing validated peer pose protocol.
- Exact build and 630 tests passed (one existing skip), including supported roof sequence, stairs, ladder, wall and river collision. Desktop Chromium verified Space, landing, and W ladder climb to roof; 844×390 touch browser verified Jump and HUD spacing. Physical-device and real-network multiplayer testing not done. All earlier progression, gathering, illustrated fish, and compact guide changes remain in the draft.

## Handoff snapshot · 2026-12-22 (Malaysia) — Full resident progression and exploration release

- JB approved shipping all changes so far. [PR #32](https://github.com/tanjbmath/gameon/pull/32) merged and deployed to [GameOn](https://tanjbmath.github.io/gameon/) as [`5cf5dff`](https://github.com/tanjbmath/gameon/commit/5cf5dff9deb2fa317afbf8894fe97a7fb6901a82). Includes 36 mastery commissions (Lv3/5/7/9 across nine districts), three cottage and three garden upgrades plus decorative items, six illustrated fish and two upgraded rods, 50 optional story quests across all five eras, compact safe-area-aware guides, renewable tree/rock/grass gathering with saved inventory, five-step Fernbank weeding with explicit hand-in, and real solo Jump/stairs/ladder/two roof heights at Timber Lookout. Mastery and destructive gathering are solo-only; vertical movement is currently disabled in co-op. Other roofs remain inaccessible until authored with safe supports. Old saves, basic wages, and existing paired work remain intact.
- CI [50997558159](https://github.com/tanjbmath/gameon/actions/runs/50997558159) succeeded; 630 tests passed with one existing skip locally. Merged tree exactly matched the reviewed final tree; public entry and town/guest JavaScript matched the merged local build by hash. Earlier Chromium checks verified representative phone/tablet/desktop guide layouts, home purchases, fish book, natural collection, Fernbank payout and jump/ladder. Physical hardware and live cross-network co-op were not retested.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn crafting and traversal preview

- JB approved an outdoor personal-cottage crafting bench (no farming) with visible staged inputs, explicit crafting motion, persistent material inventory and crafted items that use existing aim-to-place and wardrobe interfaces. Two logs -> one plank; two stone -> two bricks; initial furnishings need 8–12 planks/bricks and the expanded catalogue adds table, bookcase, planter and decorative chest. Timberworks' paid plank hand-in remains a separate job. No general resource sale. [Combined draft PR #36](https://github.com/tanjbmath/gameon/pull/36) checkpoint [`e11be16`](https://github.com/tanjbmath/gameon/commit/e11be16be6037510264335388c9bc1314affa746): build and 639 tests passed, one skipped. Earlier draft #33 verified bench via desktop E and phone touch; combined final UI retest is pending. Do not merge separately overlapping drafts #33/#34 or terrain draft.
- The combined draft extends physical raised-door stairs/handle targets, era-appropriate enterable room inventory and harvest-aware rock/shrub collision. Actual browser preview reached the original mountain summit through a visible hopping route, and separately walked up the raised Rowan steps and entered via E. Co-op vertical traversal is not claimed. Final QA pending.
- New approved scope in progress: clothing crafting unlocks only after really visible Sunmeadow sheep arrive; the earlier classic sheep milestone is not dependable in resident mode. Wool should be gently collected, renew on the town clock, and be convertible to cloth at the bench. Store cloth is optional only after sheep unlock; existing bought wardrobe items remain valid. No farming. Next: distinctly Industrial and Modern architecture/furniture/interior layouts, with large, grand landmark rooms including cathedrals and signature halls proportional to exterior. None of this draft has been merged or deployed.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn home crafting, sheep, entrances and landmark interiors complete for review

- Single [combined draft PR #36](https://github.com/tanjbmath/gameon/pull/36) at [`8f12345`](https://github.com/tanjbmath/gameon/commit/8f1234548667739e5dcd66786a94dbf4dd78264c) supersedes standalone overlapping previews #33/#34/terrain. Only merge the combined reviewed head if approved. Main/live remain `5cf5dff`.
- Fourteen recipes (2 logs -> 1 plank; 2 stone -> 2 bricks; 1 wool -> 2 cloth; seven placeable furnishings/decorations including decorative non-storage chest; four visible craft-only apparel items). Costs substantially increased; material staging is one explicit tap, then craft, then existing Decorate or Player equip interface. No farming, gold resale, or changed paid job hand-in. Sunmeadow sheep unlock after two completed farm buildings and a valid real grazing route, not a fixed duration. Prior classic cow/discovery requirement was unreliable in autonomous resident mode. Sheep gently trimmed, separate wool pickup, fleece regrows after 150 town-clock seconds; clothing/cloth buy only after permanent sheep milestone, optional cloth purchase 2 gold each. Old owned clothes and saves remain valid.
- Real raised stair/landing support and door handles, additional audited closed-door rooms across Forest/Industrial/Modern/Space, historic landmarks and guest read-only rooms. Open stalls, arches and ornamental hatches stay nonrooms. Industrial uses brick/tile/iron, gas lamps, machinery; Modern uses glass/concrete, contemporary furniture, cool lighting/screens. Roseglass Cathedral, Fortified Great Hall and manor have taller, grander ceilings and wider aisles. Existing Forest/Medieval rooms retained except appropriate large landmark scale.
- Natural mountain has visible stepping/boulder route and actual summit support; larger solid scenery rocks and bushes block passage, tiny grass remains traversable; gathering collision updates with harvest/regrowth. Co-op vertical still unsupported. Final build and 640 tests passed, one baseline skip. Exact combined Chromium verified actual raised Rowan stairs, E entry and E exit onto safe landing; desktop craft/wear/reload and touch stage/cancel/process; simulated late town flock, E shear, separate pickup, E bench and 1 wool -> 2 cloth. Mountain summit/hops previously verified in combined browser. Rendered actual Industrial Sawmill, Modern Apothecary, Roseglass Cathedral and Great Hall; each closed-door variant not traversed independently. Physical devices and genuine two-device network co-op remain untested. Draft only; no release.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn seating and Westwatch proportions

- JB approved interactive chairs and benches. Combined [draft PR #36](https://github.com/tanjbmath/gameon/pull/36) now at [`f14bd06`](https://github.com/tanjbmath/gameon/commit/f14bd067dfc1d3e336f361099fbd8b872ebe3040), superseding 8f12345. Solo resident can approach actual home/crafted/public benches, accessible room seats, cathedral pews and Great Hall feast benches, use E/touch to sit, freely look, and get up safely. Classroom seat/lesson remains separate. Casual sitting disabled during live co-op to avoid unsafe walk-only shared pose. Actual desktop garden bench sit/look/movement lock/stand passed; Rowan accessible end target verified, full Rowan and physical touch/co-op seating not independently verified.
- Corrected disproportionately small Westwatch square guard tower (5→6), stable (4.3→5.5) and pointed tower (5.8→7.7), with rank-aware collision and construction footprints, no moves to existing building centres or roads. Matched before/after town renders reviewed. No new tower room route. Full suite before final small refinements 640 passed/1 existing skip; final targeted 13/13 and production build passed. Still draft; main/live remain `5cf5dff`. Re-run the full suite at final reviewed head before shipping.

## Handoff snapshot · 2026-12-22 (Malaysia) — Climbable Westwatch towers

- JB requested tower ladders. Combined [draft PR #36](https://github.com/tanjbmath/gameon/pull/36) head [`ef2d7c3`](https://github.com/tanjbmath/gameon/commit/ef2d7c3363f0ce471ca3ab7ee2507fb4ee1369fe) supersedes f14bd06. Both enlarged Westwatch towers have visible, braced ladders and railed observation decks, rank-gated and physically matched to tower geometry. Square deck approximately 5.54m, pointed deck 5.39m below its sloping roof. Square ladder offset beside existing lantern post; building centres/roads/raids unchanged. Town view shows additions before first-person entry. Co-op vertical traversal remains unsupported.
- Exact production build and full combined suite: 644 passed, 1 existing skip. Actual desktop Chromium ascended both towers and descended square tower; both descents, rails and rank gating covered by tests; actual tower overview and square summit previews delivered. Emulated touch and physical device QA not confirmed. Still draft; base and live remain `5cf5dff`. Merge only reviewed combined head if JB approves.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn mobile controls and rendering fixes

- JB reported overlapping badges in portrait Town and POV, inability to walk and jump simultaneously on mobile, and town lag despite smooth POV. [Combined draft PR #36](https://github.com/tanjbmath/gameon/pull/36) at [`1d7e608`](https://github.com/tanjbmath/gameon/commit/1d7e608b7891108d90c37aca91bb5094bc8c1564) supersedes ef2d7c3. Responsive HUD uses actual reserved rows and measured header clearance, compact coach pill, and safe areas; all eight tested town/POV viewport pairs (320/360/390 portrait, 740/844/900 landscape, tablet and desktop) had no overlap/out-of-bounds with long names, 1,234,567 gold and active guide. Actual CDP two-contact portrait and landscape tests kept joystick pointer captured while second touch jumped, released, landed and continued walking. Secondary look and Interact, seat/Get up and pointer cancellation passed. Physical Android QA pending.
- Read-only Performance agent confirmed excessive global offscreen spring blossom geometry. Spatially tiled blossom groups retain transforms, art and season colors but cull offscreen. Compact town DPR .90 versus 1.12 baseline, POV DPR unchanged, town shadow full refresh limited to 550ms. Same synthetic spring 360x740 DPR2 browser fixture median town triangles 1,214,594→671,234 (−44.7%); pixels 333,684→215,784 (−35.3%); draw calls 451→459 (small tile overhead). POV triangles 1,037,493→386,380, calls126→125; canvas unchanged. No physically measured FPS claim: noisy cloud software renderer.
- Final exact production build passed; 647 tests passed, one baseline skip. Prior ladder browser QA also completed pointed desktop descent and square landscape emulated touch climb/descent, correcting earlier pending notes. Draft only, main/live still `5cf5dff`; merge reviewed combined head only after approval.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn local resident star

- JB requested a star above the player in town view. [Combined draft PR #36](https://github.com/tanjbmath/gameon/pull/36) at [`c2e5a56`](https://github.com/tanjbmath/gameon/commit/c2e5a5644f368c92542df3e9ecee717cdf5f6010) supersedes 1d7e608. One noninteractive fixed-size gold SVG marker projects the local resident's actual position and head height through the town camera, follows movement and camera zoom, clips offscreen and hides in first-person; no NPC stars, network updates or new geometry. Actual desktop movement and 360×740 portrait zoom validated, with actual renders delivered. Final production build passed; 649 tests passed, one baseline skip. Still draft; main/live remain `5cf5dff`.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn combined resident crafting and exploration release live

- JB approved shipping all changes. [PR #36](https://github.com/tanjbmath/gameon/pull/36) squashed to main and deployed at [`935fb33`](https://github.com/tanjbmath/gameon/commit/935fb33e23bcd6cd7a1191f36061180c9d23e578), from reviewed `c2e5a56`. [Play GameOn](https://tanjbmath.github.io/gameon/). Includes 14 home workbench recipes with high material costs, sheep milestone and renewable wool, visible crafted clothing, raised entrance stair and door fixes, closed-door interiors with Industrial/Modern distinct art and grand landmarks, climbable natural mountain and solid harvest-aware scenery, interactive solo seating, scaled Westwatch towers/stable and both climbable watch decks, responsive mobile HUD and simultaneous two-finger joystick/jump/look/Interact, reduced town raster cost and offscreen spring blossom geometry, and gold star above local resident in town view. No farming, resale, revived dungeons, or changes to old paid jobs. Co-op vertical and casual sitting remain unsupported. Overlapping drafts #33/#34/#35 are superseded, not separate release candidates.
- Exact PR check [51061453717](https://github.com/tanjbmath/gameon/actions/runs/51061453717) and main build/deploy [51062235936](https://github.com/tanjbmath/gameon/actions/runs/51062235936) succeeded. Reviewed and merged Git trees identical `8aac3ebb49b139d7942332a28eed4a392c90ea72`. Local 649 tests passed, one existing skip. Public entry and settlement, realm-main and guest bundles byte-identical to exact reviewed local build. Actual Chromium verified representative crafting and shearing, Rowan stairs and door exit, both tower climbs/descents (square touch also), garden bench, portrait and landscape multi-touch jump and walking, HUD viewports and local star projection. Industrial/Modern and cathedral renders previewed; not every room entered manually. Measured same spring fixture town median triangles −44.7%, canvas pixels −35.3%; physical Android FPS and live two-device co-op still await real-device checks. Reload both devices and use fresh room if testing co-op.

## Handoff snapshot · 2026-12-22 (Malaysia) — Proportional interiors across five eras

- JB requested every proper closed building with a door have an interior, proportionate to the exterior size. GameOn audited 175 mapped building variants: 37 Forest district, 30 Medieval district + 4 castle signatures, 34 Industrial, 35 Modern district/discovery + Stonewatch Materials Lab, 29 Space, and 5 historical landmarks. Added merchant/theatre door mappings, Forest weather tower, Sunbeam Maker Lab, Honeycomb Community Kitchen, Moonbell Hall chapel and Stonewatch lab. Eight measured Industrial models have shell orientation corrected without moving their saved lots. Purpose-specific templates scale floor/fixtures/entry/exit together; civic halls retain lofty ceilings; private home and Rowan unchanged. Open structures, miniatures and equipment hatches are not fabricated rooms.
- Tested commit [`b3f7e3f`](https://github.com/tanjbmath/gameon/commit/b3f7e3fb4a3e0271293a905f1c025389f22b8e4c) (tree `8b7b94331d53cc453d2e5ff0baf513c71134c049`, parent `935fb33`): production build and 653 tests passed with one existing skip, 165 district native-navigation approaches, occupied ridge access and classroom seating all verified. Actual Chromium first-person entry and exit for both Modern discoveries and renderer previews of Industrial/cathedral supplied. Real phone/co-op and every populated doorway not personally tested. Branch creation approval timed out twice; no draft PR yet and not deployed. Keep main/live unchanged pending JB's explicit ship approval and verified branch/deploy.

## Handoff snapshot · 2026-12-22 (Malaysia) — GameOn interiors, job guidance and co-op traversal live

- JB approved shipping the combined release. [PR #37](https://github.com/tanjbmath/gameon/pull/37) merged and deployed as [`e5c7967`](https://github.com/tanjbmath/gameon/commit/e5c79674b3c20ca3bce4423bb3521837e179e9dc), exact reviewed tree `b30f02a396d4ca652bddaf456c3cd3a3e3c70612`. [Play GameOn](https://tanjbmath.github.io/gameon/). 175 mapped, proportionate era-specific building interiors; actual door alignment and grand landmarks. All 48 paid jobs and 247 stages use one clear active target, visible job props, ground ring, step counter and real lead/meeting-post hand-in. No changes to saved job IDs, wages or skill credit.
- Co-op protocol v4 includes the actual host cottage and decorations read-only, shared ladders, stairs/jumps, validated physical traversal and casual seating, unlocked paid jobs, fishing and guest-owned gathering. Guests cannot alter the host's decorations or destructively harvest host solid scenery; own material ledger is validated. Guest crafting/shop/wardrobe/stories are not part of this release. Both players must refresh and create a fresh invite code.
- Local exact build and 664 tests passed, one existing skip. [PR CI](https://github.com/tanjbmath/gameon/actions/runs/51084461543) and [main deployment](https://github.com/tanjbmath/gameon/actions/runs/51084958702) passed, live index and town/realm/guest JS identical to reviewed local build. Representative actual browser interiors and job guidance tested; all remote progression/traversal logic covered by native tests, real two-device co-op still unverified.
- Separately, a persistent first-person/town freeze was reported in an installed Chrome app. A synthetic 12-hour resident progression with reloads and an advanced-town browser check did not reproduce it. JB is testing regular Chrome before further changes; no freeze-specific fix is included in this release.

## Handoff snapshot · 2026-12-23 (Malaysia) — MiniSTEP Comic Talk

- JB approved the four-panel Comic Talk concept: pick English, Bahasa Melayu or Simplified Chinese first; the same original comic has all three language versions, one independently randomized blank per panel and a shared shuffled word bank; choose comics from a randomized nonrepeating deck. A new illustrated Words house in the actual MiniSTEP home menu opens the activity. The starter bank has three original comics (12 shared WebPs), 144 story/language/blank combinations, correction and next-comic controls, and a Home link. This is guest practice, separate from Story Blanks and village collectibles; no extra Firebase access or write.
- [Draft PR #67](https://github.com/tanjbmath/kids/pull/67) head [`47e0926`](https://github.com/tanjbmath/kids/commit/47e092631c2e077031b5b8420a34f4c4b728be24), based on main `4b77c69`. Full recursive tree comparison: all 3,389 original non-index blobs identical by SHA; index gains only the new Words card, plus 21 new files; existing bank contents and artwork unchanged. Five new tests passed (all 144 variants), exact generated Lumvee embed bytes unchanged; browser verified actual menu filters, house art, opening Comic Talk and returning Home. Full PR CI pending at time of writing; no main merge or production deployment. JB is reviewing the separate guest-only preview; ship only if approved.
- Review branch final head [`6e5f557`](https://github.com/tanjbmath/kids/commit/6e5f55753a636203f2a57638e6b9d9688567be29) updates the two existing directory regression assertions from seven cards to the exact eight distinct expected house IDs. Only those tests and the additive menu link differ among the original 3,390 blobs; all learning banks/assets are byte-identical by Git SHA. [PR validation](https://github.com/tanjbmath/kids/actions/runs/51339962275) succeeded: 303 passed, zero failures or skips. Actual preview remains the same; main/live not deployed.
- JB clarified the round format: **one continuous story per play**, randomly selected, four ordered illustrated comic pages, four blanks per page (16 total). [Draft PR #67](https://github.com/tanjbmath/kids/pull/67) head [`b033dfe`](https://github.com/tanjbmath/kids/commit/b033dfe97dc90e2461f085815a9d8353cfbdd83b) supersedes the earlier three-independent-comic sample. Two complete starter stories, Rabbit's Birthday Adventure and A Flower for Grandma, 32 shared WebPs, each with EN/BM/ZH dialogue and connective captions; no change to the seven previous activity houses, legacy banks/art, village progression, or Firebase access. Prior three comic page records preserved exactly. Four-page progression and first-check/16-blank result verified through actual browser play; next story selection verified. [Full validation](https://github.com/tanjbmath/kids/actions/runs/51342512470) passed 306 tests, zero failures/skips, including every one of 384 page/language/blank combinations. Integrated review preview updated; still draft, not deployed to production.

## Handoff snapshot · 2026-12-23 (Malaysia) — Comic Talk live

- JB approved shipping the complete Comic Talk mode. [PR #67](https://github.com/tanjbmath/kids/pull/67) merged to main as [`2a4fefa`](https://github.com/tanjbmath/kids/commit/2a4fefa7e15e98d29eba6c2456bfaaa9e7c13753); reviewed head `f6192f8e14f26811d17de411f947648bb80600b8`, exact matching tree `3c22c6c8d160b2a78d318e56f31d83ae879125ba`. [MiniSTEP](https://ministep.web.app/) now includes the new illustrated Comic Talk Words house. Choose English, Bahasa Melayu or Simplified Chinese then Easy or Hard. Each play selects ONE related story randomly, then four comic pages in order, four panels per page. Easy randomly blanks one authored span per dialogue (16 blanks); Hard uses both non-overlapping spans (32 blanks), with 10 shuffled choices per page. Two complete starter stories, 32 shared local WebPs, localized connecting captions, correction, first-check accuracy and completion results; replay chooses a different story when available. Hard shuffles the choices, while Easy rerolls blank positions. Same level on replay. No student account, Firebase progress, or village collectible changes; all prior learning banks/assets identical by Git SHA and Lumvee embed unchanged. The user asked to test the live site before expanding the bank.
- [PR CI](https://github.com/tanjbmath/kids/actions/runs/51345236420) succeeded: 309 tests passed, zero failures/skips. [Firebase deployment](https://github.com/tanjbmath/kids/actions/runs/51345435572) succeeded. Verified all 40 deployed files (entry, house icon and Comic Talk files) byte-for-byte against reviewed local source. Actual browser completed a full 32/32 Hard story; live homepage → Comic Talk → Bahasa Melayu → Sukar displayed page 1/4, eight blanks, ten word tiles, all four loaded images. Physical-device QA pending.

## Saved reference · 2026-12-23 — ChatGPT slash commands handbook

- JB saved this reference on 2026-12-23: [Ultimate ChatGPT Slash Commands Handbook](https://gist.github.com/YourAKShaw/582c220ac3e42d878161bd590c443b27) (link only; handbook text not copied here).
- Semantic / pseudo-commands such as `/tldr`, `/eli5`, and `/summarize` generally work in other AIs too, as shorthand prompts — the model infers the intent from the wording.
- Official ChatGPT UI commands (for example `/canvas`) are ChatGPT-only and do not transfer to other AIs.
- Many commands listed in the handbook are unofficial / experimental. There is no official OpenAI master list, so verify a command actually works before relying on it.

## Handoff snapshot · 2026-12-24 (Malaysia) — GameOn cozy toon graphics live

- JB approved the actual before/after Forest town and first-person views and the Medieval, Industrial, Modern and Space renders. [PR #38](https://github.com/tanjbmath/gameon/pull/38) merged and deployed as [`2bb55e8`](https://github.com/tanjbmath/gameon/commit/2bb55e8a1c2fe04c529062e0e8921cd919f7e41b); exact reviewed tree `75ee4637ffe61847eeb0ba7a25c61ab3d5a4724d`. [Play GameOn](https://tanjbmath.github.io/gameon/). Stylized green painted terrain, dirt brushwork, layered blue river with animated ripples and shoreline foam, banded material lighting and edge shading. Existing Three.js meshes, eras, roads, seasons, controls, collisions, saves and all town progression remain intact. Resident and co-op guest render paths use the new style; Classic unchanged. No imported assets or extra render passes. Retains `?look=original` for visual comparison.
- Local production build and 664 tests passed (one baseline skip), [PR CI](https://github.com/tanjbmath/gameon/actions/runs/51490255963) and [Pages deployment](https://github.com/tanjbmath/gameon/actions/runs/51490765551) succeeded. Verified deployed entry and settlement/view/realm-main/guest bundles byte-identical to reviewed build. Actual desktop town and POV, simulated mobile landscape town/POV, all four later-era fixtures and consecutive river frames verified. Physical Android FPS and live two-device co-op remain untested; shader changes introduce no new geometry, but no real-device performance claim.

## Handoff snapshot · 2026-12-24 (Malaysia) — MiniSTEP Comic Talk expansion transfer

- JB requested 400 **complete related stories**, not 400 pages. One randomized story per round, four ordered pages × four distinct illustrated panels = 16 per story, language chosen at start (English, Bahasa Melayu, Simplified Chinese). Each panel has two exact, disjoint non-interchangeable authored spans in its natural dialogue. Easy randomly hides one (16 blanks/story); Hard hides both (32 blanks/story). Keep the shuffled non-repeating story deck, page order, answer validation and 10 distinct choices on each Hard page. Use localized titles, connective captions and alt text. Original cute characters, human children, Malaysian settings and fantasy/animal/robot casts; no copyrighted franchise characters or logos without permission.
- **38/400 verified as of 24 Dec** (2 existing live: Rabbit's Birthday Adventure and A Flower for Grandma; 36 new staged packs ct-003 through ct-038, 608 panels total). Next pack **039**. All staged stories have 16 visually inspected, distinct 384px WebP illustrations, aligned EN/MS/ZH dialogue, and 192 Easy + 12 Hard page combinations passing per story; full library integration checked all 38 sessions in three languages and both difficulties, globally unique page IDs/art hashes and non-repeating, lazy loading. Latest seven: Pippin's Bright Smile (dental check), Badminton Friends, A Little Book Repair, Glow Lights the Way, A Day at the Mango Orchard, Nimo and Zaza's Shadow Show, Niko's Night Garden. Do not recreate or renumber the existing 38. New expansion remains private/staged; [live MiniSTEP](https://ministep.web.app/) and [tanjbmath/kids](https://github.com/tanjbmath/kids) main still have only the 2 starter stories. No new merge or deployment without JB's explicit approval.
- A portable handoff archive **MiniSTEP-Comic-Talk-38-story-handoff.zip** contains the 36 new story JSON files and 576 illustrations, the existing base library, lazy-loading prototype, manifest, README and validation scripts. JB can forward the archive privately to the next agent; don't publish private preview/access links or credentials. Extract the archive, run `python sync-review.py`, `node validate-pack.mjs pack-003` (then every newly produced pack) and `node integration-check.mjs`. Resume from pack 039 with genuinely varied plots and a 4×4 storyboard image sheet (row = page); visually check/crop all 16 panels, then validate before counting any story complete. Keep original bank entries/media byte-identical, stage separate preview and maintain recoverable backups each batch. No extra Firestore usage.
- JB asked another agent to carry on. Dot's scheduled producer is paused so agents don't duplicate work. JB wants to avoid using shared ChatGPT Work/Codex quota for this project and requested Instant image generation mode; the previous producer could not explicitly select Instant, so do not assume the default generator satisfies that condition. Respect JB's requested mode and check with him before using a paid or unapproved alternative. No private/student/credential details in this handoff.

## Handoff snapshot · 2026-12-24 (Malaysia) — Comic Talk 38-story expansion live

- JB approved publishing the 38 verified stories. [PR #68](https://github.com/tanjbmath/kids/pull/68) merged to main as [`246a44c`](https://github.com/tanjbmath/kids/commit/246a44c7f6deb8294e22b7e7e05576fcedceb06e). [MiniSTEP](https://ministep.web.app/) now has **38 complete stories / 608 illustrated panels** (the existing 2 plus 36 new). EN/BM/ZH, Easy/Hard, one related four-page story per round; persistent randomized non-repeating deck and lazy story loading. No other bank/art/student/Firestore changes. Resume from **039**. No need to regenerate or upload the previous 38; the 36 staged pack archives are now tracked under `comic-talk-packs/pack-003.zip` through `pack-038.zip` in main. Each contains one story.json and its 16 original WebPs. Run `python3 scripts/unpack-comic-talk.py` in checkout to materialize individual JSON/WebP assets into `assets/comic-talk/packs/`; the deployment build does this automatically, so browsers fetch ordinary individual assets, not ZIPs. The script refuses to overwrite different existing data. Append new packs and update `assets/comic-talk/pack-index.js`; do not renumber earlier content.
- Actual local mobile Malay Hard round completed 32/32; all 13 Comic Talk tests passed, including all 38 complete sessions, per-panel masks, global unique art/IDs, no repeat and retry on load failure. PR CI [51504466945](https://github.com/tanjbmath/kids/actions/runs/51504466945) and Firebase Hosting deployment [51504584744](https://github.com/tanjbmath/kids/actions/runs/51504584744) succeeded. PR changed exactly 46 allowlisted paths (six Comic Talk runtime files, 36 source archives, archive README, unpack script, regression test and existing hosting build hook); original banks/art unchanged. Generated Lumvee HTML byte-identical before/after. Verified 94 live files byte-for-byte, including all 36 new story records, first image per story, all 16 last-story images and runtime modules. No new artwork generation was performed for this release. The previous Dot producer remains paused so the next agent can take over.

## Handoff snapshot · 2026-12-24 (Malaysia) — Comic Talk 039-050 live, bank at 50

- JB asked Instinct to carry the Comic Talk expansion after Dot's producer paused, and then told Instinct to ship: "Once you done for today, ship them to repo". Merged directly to main as [`3eec10c`](https://github.com/tanjbmath/kids/commit/3eec10c750c428ed060cd09d9e8c9090c33bdd89), with `comic-talk-packs-expansion` at the same commit, then [`bee3f38`](https://github.com/tanjbmath/kids/commit/bee3f3816509f352f117f740752015b27df456c7) for the 051 draft. [MiniSTEP](https://ministep.web.app/) now serves 48 packs / 50 stories (the 2 originals plus ct-003 to ct-050). Verified on the live site after deploy: the index lists 48 packs, pack-049 and pack-050 story records return 200 with 4 pages and 16 lines, and each story's first art file returns 200 at the same byte size as the build. A deploy needs about two minutes after the push before it is live; check twice before calling it a failure.
- Twelve new stories, 039 to 050: Night Market Surprise, Opah's Kitchen, The Durian Stall, The Little Boat, The Wet Kitten, Lunch for Two, The School Garden, The Lost Slipper, Mochi and the Rain, Pip and the Thirsty Flower, The Star in the Garden, Home Before Dark. Each is 4 pages x 4 panels, 16 spoken lines, 16 Easy blanks, 32 Hard blanks, ten distinct Hard tiles per page, with EN/BM/ZH titles, captions and alt text. 13/13 tests pass and 48 packs materialise; `assets/comic-talk/pack-index.js` lists 48. No earlier pack was renumbered or regenerated.
- **Dialogue follows Dot's layout, and JB confirmed the rule explicitly**: "we fill in the blank of dialogue". Every line is spoken aloud by a character, four to nine words, often ending in ! or ?. No line narrates the picture and no line names a character. Description lives in one alt-text sentence per panel and four connective captions, one per page, both third person. Each line carries two single-word blanks, an action word early and a thing word late, disjoint and non-interchangeable. Page titles are short phrases, not sentences. Read ct-003 to ct-038 before writing any new story.
- **Art direction JB set on 24 Dec:** keep the technique that matches the existing bank (matte gouache, visible paper grain, low saturation), mix the themes, and lean towards cute mascot characters of the Sanrio and Pokemon kind rather than only human children. He also said "Keep what you created and use", so everything already shipped in 039 to 046 stays as it is, with no redraws. The consequence to know: **the live bank is visually mixed from ct-039 onward.** ct-003 to ct-038 are Dot's gouache animal stories, ct-039 to ct-045 use glossy digital paint with Malaysian schoolchildren, and ct-046 to ct-050 are gouache with mascot casts. Do not assume the bank is uniform, and do not redraw the earlier packs without JB's word.
- 039 to 044 already had spoken dialogue. 045, 046 and 047 contained narration lines and were rewritten into speech; 048 to 050 were written in Dot's layout from the start. No panel was redrawn for the dialogue rewrite.
- 051 **The Big Race** (Bobo the bear and Ciko the chick) is written and validated in Dot's layout with full EN/BM/ZH dialogue, but has no illustrations. It is stored as text only at `docs/comic-talk-drafts/ct-051-big-race.json` with a README beside it, deliberately outside everything the build reads: `scripts/unpack-comic-talk.py` only reads `pack-*.zip` inside `comic-talk-packs/`, `pack-index.js` does not list it, and the deploy workflow builds `public/` from `index.html`, `style.css`, `js`, `css` and `assets` only, so `docs/` is never published. Resume from **051**.
- JB's daily image allowance was exhausted at 210 and the tool refused for the first time. JB said he will ask Muse to continue part of the bank and will tell Instinct when to resume, so do not restart on a timer and do not assume Instinct holds the whole remaining bank. Dot's producer remains paused.
- Not done: per-panel visual inspection is partial on the newest stories, with 046 at 15 of 16 panels, 047 at 7 of 16, 048 at 5 of 16 and 050 at 2 of 16; the rest were seen only inside the built packs. Physical Android device play of the new packs is untested.
- The working checkout corrupted three times during the session. Each time the repo was cloned again from GitHub and every push was verified with `git ls-remote` rather than assumed, and `git fsck` was clean on the final clone. Nothing was lost.
## Snapshot 2026-12-24 (Cinna) — Comic Talk 051–054 live, bank at 54

- Comic Talk stories **051–054 shipped live 2026-12-24**: kids PR #69 merged as `1564283`, CI passed, live verified at ministep.web.app serving **54 stories** (52 packs) toward the 400-story goal.
- Titles: 051 The Big Race, 052 The Big Ice Kacang, 053 A House for the Crab, 054 The Rainbow Fence. Each 4 pages × 4 panels, EN/BM/ZH spoken-dialogue blanks, Easy 16 / Hard 32.
- 052 panel 10 was fixed before shipping (penguin + rabbit, replacing a two-penguin panel) after preview audit and JB approval.
- Resume from **055**. Keep preview-plus-approval before shipping, dialogue-only blanks rule, and matte gouache mascot art matching the bank.
## Snapshot 2026-12-24 (Cinna) — Comic Talk 055–064 live, bank at 64

- Comic Talk stories **055–064 shipped live 2026-12-24**: kids PR #70 merged as `bc4c80c`, live verified at ministep.web.app serving **64 stories** toward the 400-story goal.
- In-game check: story **058 The Sleepy Cat** played in game, page 1 completed **4/4**.
- Resume from **065**. Keep preview-plus-approval before shipping, dialogue-only blanks rule, and matte gouache mascot art matching the bank.

## Snapshot 2026-12-25 — MiniSTEP Comic Talk 065-074 live

- Comic Talk stories 065-074 shipped live at ministep.web.app. Kids PR #71 merged as `6a627fa`.
- Bank: **74/400 stories**. Resume next story at **075**.
- Titles: 065 The Durian Surprise, 066 The Batik Scarf, 067 Coconut Bowling, 068 Baby Turtle to the Sea, 069 The Rambutan Treehouse, 070 The Shadow Puppet Show, 071 The Baby Elephant's Bath, 072 The Hornbill's New Nest, 073 Roti Canai Morning, 074 Planting the Chili Seeds.
- Each story: 4 pages x 4 panels, EN/BM/ZH spoken-dialogue blanks, Easy 16 / Hard 32. Preview-approved by JB before shipping; validator and model tests passed; live verified after merge.

