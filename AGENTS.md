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
