# Mage Prompt Builder — project status

Updated December 20, 2026

**Milestone 4 is implemented on `milestone-4-prompt-tools` for review and Android testing.** The owner confirmed Milestone 3 passed in Chrome on Android and approved Milestone 4. Milestone 5 has not started.

## Implemented

- **Tag weights.** Enter comma-separated tags in any of the nine prompt fields. Tap **± Weight** beside that field and use the buttons beside a tag. Each tap changes its weight by 0.1 between 0.5 and 1.5. At 1.0 the output drops the weight and its parentheses.
- **Character presets.** A new preset starts with the current fields. Leave fields blank to exclude them. Tap a saved preset to replace only its filled fields, including their weights. Use Edit to change or delete it.
- **LoRAs.** Each card stores a name, trigger words, recommended strength and notes. Add or remove cards in the LoRAs list. At five active cards, remove one before adding another. The settings reminder shows the active names and strengths.
- **Prompt order.** Model triggers, type defaults, extra quality tags, LoRA triggers in the order added, then the nine fields in spec order. Empty tags are skipped.
- **Saving.** Weights and active LoRAs persist with the prompt and favorites. Clear all removes them from the current prompt and keeps the saved libraries, models and favorites. The earlier model editor, recipes, logbook, filters, sorting, live output and Copy buttons remain available.

## Decisions and scope

- [The approved spec](SPEC.md) and [agent instructions](AGENTS.md) are unchanged. No known deviations from Milestone 4. [The app](index.html) is still a single file without a server or external calls.
- Weights use whole tenths to avoid rounding errors. Each weight belongs to a field, tag text and occurrence. Plain editable tags stay separate from generated syntax so Anima escapes literal parentheses while keeping weight parentheses intact.
- Existing model and prompt storage keys are unchanged. Older prompts and favorites start with no added weights or LoRAs. Presets and LoRA cards have a separate browser storage key. A favorite keeps a copy of its active LoRAs so editing or deleting a library card cannot change the saved result.
- Browser storage is local to the browser profile and site. A downloaded copy may have separate storage. Clearing site data can remove saved work.

## Verified

- The owner reported that Milestones 1 through 3 passed on Android. Milestone 3 was merged before this work began.
- Automated Chromium checks started with data created by the merged Milestone 3 page. Its model, rating, status, unfinished notes edit, favorite, seed and prompts survived the upgrade.
- Tests covered all nine fields, repeated tags, weight steps and limits, returning to plain text, preset creation, editing, deletion, selective application and draft recovery.
- Tests also covered adding six LoRA cards to the library while enforcing the five-per-prompt limit, removal and replacement, trigger order, settings, Anima escaping, copying, reloading and restoring favorites after changing or deleting a LoRA.
- Earlier automated checks covered the no-model workflow at eight sizes and the model and logbook workflows in tablet and phone portrait and landscape layouts. The spec still matches the original upload.

## Open issues and next steps

No known blocking bugs. Physical Android testing of Milestone 4 is pending.

1. In Chrome, enter `neon lights, fog` in Lighting. Increase only the first tag, then return to 1.0. Check both limits and the copied output.
2. Save a character preset with only Face and body and Hair. Change those fields and Setting, then apply the preset. Setting should stay unchanged.
3. Try LoRAs with distinct triggers and strengths. Check their order and settings, the five-card limit and removal. Save a favorite, change the prompt, reload and load the favorite. Rotate the tablet during testing.
4. Address any Milestone 4 feedback. Wait for approval before starting Milestone 5.

## Git history

- [PR #1](https://github.com/KainKarnage/mage-prompt-builder/pull/1) merged Milestone 1 at `515952b`. [PR #2](https://github.com/KainKarnage/mage-prompt-builder/pull/2) merged the session instructions at `2dce633`.
- [PR #3](https://github.com/KainKarnage/mage-prompt-builder/pull/3) merged Milestone 2 at `c3f8d3a`. [PR #4](https://github.com/KainKarnage/mage-prompt-builder/pull/4) merged Milestone 3 at `b0dcce4`.
- Branch `milestone-4-prompt-tools` starts at `b0dcce4`. Commit `bc44ad2` adds the Milestone 4 features. The following documentation commit records this handoff and the previously local Android test result.
