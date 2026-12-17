# Mage Prompt Builder — project status

Updated December 17, 2026

**Milestone 1 is merged into `main`.** Testing on a physical Android tablet is still pending. Milestone 2 has not started.

## Implemented

- [The builder](index.html) combines nine fields in the order defined in [the approved spec](SPEC.md). The positive prompt updates as you type and skips empty tags.
- The output panel stays at the bottom while the fields scroll. Each prompt has a Copy button. Reloading clears the fields, as planned for this milestone.
- [The agent instructions](AGENTS.md) now explain how to read and update this file between sessions.

## Design decisions and differences from the spec

- A single HTML file contains the layout, styling and behavior so the page works without a build step or server.
- The negative prompt is editable directly so both Copy buttons can be tested before model cards supply defaults.
- The page adds a **Clear all** button beyond the listed controls. It asks for confirmation to protect unsaved text.
- The original spec is unchanged. Saving and model selection are deferred to Milestone 2 as planned.

## Verified

- The approved upload matches `SPEC.md` byte for byte. The original ground rules remain intact at the top of `AGENTS.md`.
- Automated Chromium checks passed at eight screen sizes, including portrait and landscape tablet layouts. They covered field order, empty tags, pinned output, both Copy buttons, clearing and reloading without saving.
- Tests also passed when clipboard access was blocked. If automatic copying fails, the page selects the text for manual copying.

## Open issues and next steps

No known bugs remain from the automated checks. The Android keyboard and clipboard still need a real-device check.

1. In Android Chrome, enter `lone mage` in Subject and `pine forest` in Setting. Expect `lone mage, pine forest` in the positive prompt.
2. Enter `blur` in the negative prompt. Copy each prompt into a note and check the pasted text. Rotate the tablet and check that the fields and buttons remain reachable with the keyboard open.
3. Record any problems and address Milestone 1 feedback. Wait for the owner's go-ahead before starting Milestone 2.

## Git history

- `milestone-1-prompt-builder` introduced the app at `3334110`. [Pull request #1](https://github.com/KainKarnage/mage-prompt-builder/pull/1) merged it into `main` at `515952b`.
- `docs/session-continuity` branches from `515952b`. This documentation commit adds the status file and updates the agent instructions. It leaves the app and spec unchanged.
