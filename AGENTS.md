# AI Coding Rules for Ball Clash

These rules apply to every AI assistant or contributor working in this repository.

## 1. Inspect Before Editing
- Read the existing project structure and relevant source files before making any change.
- Trace how the feature currently works, including its UI, state, events, storage, and related systems.
- Search for existing functions, components, assets, and mechanics before adding anything.
- Reuse or improve existing systems whenever possible. Do not create duplicate features, duplicate handlers, duplicate state, or parallel systems without a clear reason.
- Check the latest code on the target branch before editing. Never assume an older copy is still current.

## 2. Preserve Existing Features
- Do not remove, rename, or rewrite working features unless the task requires it.
- Keep the current game design, controls, progression, save data, and player experience intact unless asked to change them.
- Avoid unnecessary large rewrites. Make focused, compatible changes.
- Do not replace real gameplay with placeholders, fake buttons, or unfinished mock systems.
- Keep existing player data compatible. If a save format must change, provide a safe migration and preserve old saves.

## 3. Prevent Bugs
- Check every changed function and its callers for side effects.
- Handle missing, null, undefined, invalid, and out-of-range values safely.
- Prevent duplicate event listeners, repeated timers, memory leaks, and actions firing more than once.
- Check edge cases such as empty inventories, new players, saved games, reloads, rapid clicks, and interrupted actions.
- Avoid race conditions and conflicting updates to shared game state.
- Keep errors visible during development. Do not hide errors with empty catch blocks or misleading success messages.
- Never claim a bug is fixed unless the relevant code has been checked and the fix has been tested.

## 4. Test Every Change
- Run the available build, lint, type-check, and test commands when the project provides them.
- Test the affected feature in the browser or game when possible.
- Check the browser console for errors and warnings related to the change.
- Test both the normal path and important edge cases.
- Check that unrelated features still work after the change.
- If a test cannot be run, say exactly what was not tested and why. Do not pretend it passed.

## 5. Performance
- Keep gameplay smooth on low-end phones and computers.
- Avoid unnecessary DOM updates, expensive loops, excessive particles, large assets, and repeated calculations.
- Clean up timers, listeners, animation frames, and temporary objects when they are no longer needed.
- Prefer efficient algorithms and reuse existing assets and cached calculations.
- Do not sacrifice gameplay correctness for performance.

## 6. UI and Controls
- Keep layouts usable on mobile and desktop.
- Make buttons and controls actually work, with clear feedback and disabled states when appropriate.
- Prevent overlapping panels, clipped content, accidental clicks, and unreadable text.
- Follow the existing visual style unless a redesign is requested.
- Check different screen sizes after UI changes.

## 7. Code Quality
- Follow the project's existing language, framework, naming, and file-organization conventions.
- Keep code modular and readable. Use clear names and small functions where practical.
- Avoid unnecessary dependencies and avoid adding a library for something the project already handles.
- Do not leave dead code, debug logs, temporary test data, or unfinished TODOs.
- Keep secrets, private keys, and credentials out of the repository.

## 8. Assets and Files
- Inspect existing assets before creating replacements.
- Do not overwrite or delete files without checking what uses them.
- Keep file names and import paths consistent with the project.
- Optimize images, audio, and other large assets where practical.
- Update references when files are intentionally moved or renamed.

## 9. Git and Deployment Safety
- Work on the intended repository and branch: `carllaurente010-web/ball-clash`, branch `main`, unless instructed otherwise.
- Review the diff before committing. Include only changes needed for the task.
- Never force-push, delete branches, or remove project files unless explicitly requested.
- Check deployment/build settings before changing them.
- Do not say a deployment succeeded unless its status has been verified.

## 10. Required Workflow for Every Task
1. Read these rules and inspect the latest repository state.
2. Identify the relevant files and existing implementation.
3. Explain briefly what will change and what must remain untouched.
4. Make the smallest complete change that solves the request.
5. Review the full diff for duplicates, regressions, and accidental deletions.
6. Run relevant checks and tests.
7. Fix issues found and test again.
8. Report files changed, behavior changed, tests actually run, and any remaining limitations.

## 11. Communication
- Do not ask repeated questions when the repository already contains the answer.
- If a requirement is unclear and guessing could damage existing work, ask one focused question.
- Do not invent features or claim functionality exists without verifying the code.
- Be honest about incomplete work, failed tests, and assumptions.
- Prioritize a stable, working game over adding lots of features quickly.

## 12. Feature-Specific Safety
- Before implementing a new feature, check whether an equivalent feature already exists.
- Integrate with the existing game systems instead of creating disconnected systems.
- Validate player input and important game-state changes.
- Make rewards, progression, and purchases consistent with the game's existing rules.
- Ensure new features do not corrupt saves or break older content.


## 13. Anime Ball Battle Handoff Rules (from `NEXT_AI_PROMPT.md`)
These project-specific rules are additional to sections 1–12 above.

### Communication and delivery
- Always reply in English, even when the user writes in Filipino or Taglish.
- Keep replies short and concrete. State exactly what changed, what was tested, and what was not tested.
- If the user says "don't code yet", discuss only and wait for clear approval before editing.
- Never claim that phone visuals, touch controls, sound, or layout were verified unless they were actually tested on a physical device.
- Keep the game working offline. Do not introduce required libraries, CDNs, remote assets, or network dependencies.
- For a release, preserve the standalone game source and rebuild the website/PWA output. Update `play.html`, the service-worker cache version in `sw.js`, and the ZIP package when those files exist in the project. Do not claim a missing deliverable was built.
- Keep admin/mod-menu implementation details private. Never print, guess, or expose the admin code or other secrets. The handoff says the admin credential is represented by a SHA-256 hash (`ADMH0`) and can be changed in the Security tab.

### Existing architecture and save compatibility
- Treat the current repository code as the source of truth. The handoff describes intended/current systems, but verify each count and feature against the actual code before claiming it exists.
- The game uses a Canvas 2D loop with `step(dt)` for simulation and `draw()` for rendering; the HUD is DOM-based (including `buildHud` and `hud`).
- The handoff identifies `abb2` as the main `localStorage` save key (`ST`, defaults via `defST()`) and `abb2tn` as the playoff-bracket key. Preserve existing saves and add new save fields with backward-compatible defaults/migrations. Never reset player progress to implement a feature.
- The PWA wrapper is `play.html`; the service worker uses a versioned cache name (example: `abb-v19`). Bump the cache version on each release that changes cached files.
- Most game code is global-scope inside one script. Later function declarations may override earlier ones; some features wrap renamed originals. Inspect all definitions and call sites before changing a function.
- Some shared `const` objects are mutated later. Avoid temporal-dead-zone errors: declarations used by `start()` or `resize()` must exist before those functions are first called.
- When patching HTML/JS strings, use exact-match replacements with assertions; do not apply broad replacements that may alter unrelated code.

### Original hero art and skill design (mandatory)
- Never copy, trace, reuse, or lightly recolor another hero's face, facial layout, hairstyle silhouette, portrait, or character artwork for a new or existing original hero.
- Every original hero must have independently drawn face art with their own recognizable facial structure, eyes, brows, nose/mouth details, hairstyle silhouette, and outfit details. Do not call another hero's complete face-art function as a shortcut.
- Never copy another hero's skill, awakened skill, ultimate, combo finisher, animation sequence, projectile design, or signature effect and merely rename or recolor it.
- Before designing a hero, compare their full visual design and every ability against the entire existing roster, including base heroes, custom heroes, alternate forms, awakenings, combos, overlays, and synergies.
- Similar broad mechanics are allowed only when the implementation, timing, animation, visual language, and gameplay purpose are meaningfully distinct. If a proposed design is too similar, redesign it instead of duplicating it.
- Preserve a hero's own face and skill identity across all forms. Transformations may evolve the design, but must not turn into another existing hero's copied face or ability kit.
- Review the actual rendered face art at game scale and inspect the full ability behavior before calling the work complete. Syntax checks alone do not prove visual originality.

### Hero data completeness
- Register heroes through the existing `NH` data flow into `F` and `ART` before `keys`; later registration blocks derive the remaining tables from those entries. Extend the existing data model rather than creating a parallel hero system.
- Every new hero must receive the full treatment. An `NH` entry should include its key, display name, series, custom face art with form-aware drawing, trait, passives, ultimate, optional ultimate/volley parameters, orbiting weapon, 2–3 forms, base skill, awakened skill and ultimate, unique per-form overlays, shout, charge-up style, transformation cutscene styles, peak-form tagline, projectile shape, and named combo finisher.
- Use the existing skill builders (`fan, big, dash, nova, tpb, shield, burn, stun, drain, heal, spin, pullz, rush`) and supported ultimate types/parameters. Do not invent incompatible builders or types.
- Use existing overlay primitives and the established overlay spec format. Keep overlay looks unique; the project's duplicate check over `OVX` must pass. Draw face details such as eyes, masks, and marks in front of the face.
- Every hero must appear in `keys` and have its series entry (`SERIES`), combo finisher (`CMB`), and sensible synergy partner (`SYNM`); add rivalries to `RIV` only when appropriate.
- Transformed forms must use their own skill and ultimate kits. Preserve established character-specific form behavior (for example, Luffy's base Gatling, Gear 2 Jet Gatling, and Gear 5 Bajrang Gun).
- Do not add a hero as a partial placeholder. Match the existing art, effects, and gameplay quality.

### Existing gameplay systems to preserve
- Preserve the existing battle engine: bouncing and hit detection, orbiting weapons, projectiles/volleys, charges, beams, strikes, rings, particles, pickups, synergy bonuses, energy-based ultimates, HP-threshold transformations and cutscenes, KO effects, slow-motion finish, replay/recording, commentary, crowd, and synthesized music.
- Preserve combos: consecutive hits build a counter within the existing 2.8-second window and trigger the hero's named finisher at the configured hit threshold. Ultimates do not count as combo hits.
- Preserve aim assist levels and behavior: Off, Assist, Lock-on, and Perfect; projectile homing, target-aware meteors, and ultimate lock-on indicators must remain compatible.
- Preserve mastery progression, its five ranks, rewards, rings/stars, and Mastery page.
- Preserve the 24 rivalry pairs and their documented bonuses, plus existing synergy pairs and their bonus behavior. Verify actual counts in code before reporting counts.
- Preserve all existing battle modes, including team sizes, FFA, Boss Raid, Tag Battle, Survival, Playoffs, Campaign, Daily Challenge, and betting where present. Do not create duplicate mode systems.
- Preserve series filtering in Setup and Playoffs, map hazards and world events, pickups, progression, coins, shop, trails, achievements, hero XP/levels, stats, share cards, Hall of Fame, mastery, and daily streaks.
- The arena-shrinking/collapse system was intentionally removed. Never reintroduce it unless the user explicitly requests it.
- Preserve the stuck-ball recovery behavior: if a ball's speed falls below the existing threshold (`AR * 0.2` in the handoff), it is redirected toward the nearest enemy.

### Mod menu and security
- Preserve the existing mod-menu tabs and actions; inspect the current implementation before changing them.
- The handoff describes local-only mod tools for battle, world, modes, stats, heroes, progression, security, editor, and presets. Treat that list as a feature checklist to verify, not proof every item is currently implemented.
- Keep custom heroes and presets compatible with existing storage (`ST.custom` and the existing preset structure). Respect current limits and validation; do not duplicate the editor or preset manager.
- Cheats described by the handoff apply to Team A through the existing `admApply` flow. Verify the actual behavior before modifying it.

### Map additions and visual consistency
- Add maps through the existing `BM(name,color,color2,floorGradStart,floorGradEnd,ambient,bumps,bg,floor)` helper where appropriate.
- Reuse the existing world-coordinate drawing helpers and map architecture. Add a corresponding hazard entry in `ZH` and ensure the map picker is rebuilt/updated.
- Test every new map in 1v1 and 8-player FFA; confirm fighters remain inside the arena and wall/camera behavior works.
- Keep each map's color pair consistent across rings, ambient particles, obstacles, and glow. Keep overlays translucent enough for faces to remain readable; clip trails to the arena.
- Match the established visual language: cached hero sprites and arena layers, additive glow, hit feedback, screen shake, flashes, particles, damage numbers, combo/KO banners, transformation cutscenes, and compact readable HUD.
- Test low-quality rendering after visual changes. Preserve all five quality levels and auto-lower behavior if present.

### Audio, settings, and performance
- Hero voice lines use browser `speechSynthesis`; do not add copyrighted voice clips or claim real voice acting exists.
- Battle sounds, crowd ambience, and music are synthesized with WebAudio unless the user supplies permitted audio assets.
- Preserve persistent settings for cutscenes, ultimate cut-ins/banners/shouts, combo pop-ups, damage numbers, mastery rings, voice lines, slow-motion finish, final-hit replay, colorblind team colors, aim assist, and quality settings.
- Optimize for low-end phones: reuse caches, cap particles/projectiles, avoid repeated expensive work and unnecessary DOM updates, and clean up timers/listeners/animation loops.
- Test low quality and high fighter-count scenarios where possible.

### Required regression checks for game changes
- Extract the main script and run a JavaScript syntax check (`node --check`).
- Run the existing headless harness with stubbed DOM/canvas, `localStorage`, `performance.now`, and a controllable animation-frame queue.
- Verify hero data completeness across all registered tables; draw every form; draw overlays behind/in front; cast every form's skill and ultimate; and run each transformation cutscene.
- Verify there are no duplicate overlay specs in `OVX`.
- Exercise series filters, playoff brackets and team completion, campaign stage start, Tag Battle, Survival, every map, mod-menu tabs/actions, and a longer stress battle.
- Close the stats/mod panel before simulation because the handoff notes that it pauses the game. Skip or resolve the betting overlay in the harness rather than letting it block tests.
- For map changes, test 1v1 and 8-player FFA. For visual changes, test low-quality mode. For UI changes, test relevant mobile viewport sizes.
- If a test cannot be run, report that clearly. Headless tests do not prove real-device visuals, touch behavior, or audio quality.

### Handoff content reference
- `NEXT_AI_PROMPT.md` lists a target content specification of 96 heroes including Void Titan, 18 maps, 20 campaign stages, 25 shop items, 48 achievements, 10 trails, and 24 rivalries. These are specification figures, not verified repository facts. Check the actual code before adding content or reporting totals.
- The handoff's player-facing description says battles are autonomous: players choose fighters/modes/maps and the balls fight automatically; there is no manual movement control. Preserve that design unless the user asks to change it.
- The handoff describes pickups (H heal, E energy, R rage, S shield), automatic ultimates, HP-triggered transformations, combo finishers, a final-KO slow-motion moment, and no arena shrink. Keep those mechanics consistent where they exist.
- The handoff's known gaps: real-device visuals/touch/audio are unverified; no real voice acting; future ideas include customization art, online features, more anime batches, additional shaped maps, tutorial/onboarding, and balance testing. Treat ideas as unimplemented until confirmed in code.
- The handoff names `anime_ball_battle.html` as the editable source file, but that file is not currently present in the repository root. Do not assume it exists. The current repo root contains `AGENTS.md`, `README.md`, and `play.html`; inspect the latest branch before future edits and ask for the missing source only if a task truly requires it.
