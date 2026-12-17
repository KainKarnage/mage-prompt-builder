# Mage Prompt Builder — project status

Updated December 17, 2026

**Milestone 2 is implemented on `milestone-2-model-cards` and ready for review and tablet testing.** The owner tested Milestone 1 in Android Chrome, reported that it worked well and approved Milestone 2. Milestone 3 has not started.

## Implemented

- [The builder](index.html) still works with **No model** selected. The nine fields, live output, editable negative prompt and Copy buttons remain available.
- **New model** and **Edit model** open a card. Save, select, edit or delete cards. Deletion requires confirmation. Cards store the model name, type, V-Pred and long-prompt choices, trigger words, extra quality tags, default negative prompt, recommended settings and optional CivitAI link.
- The positive prompt combines trigger words, type defaults, extra quality tags and the nine fields in order. Empty tags are skipped. Selecting a model loads its negative prompt and displays its settings.
- Browser storage keeps the cards, current selection, prompt text and unfinished edits on this device. **Save model** applies a draft. **Cancel** discards it. **Clear all** clears the working prompt and selection while keeping the cards.

## Decisions and scope

- [The approved spec](SPEC.md) is unchanged. The app is still a single file with no server or external calls. It stores the working prompt separately so typing does not rewrite the entire model collection.
- SDXL Plus, SDXL and Illustrious share one recipe. Pony uses score tags. NoobAI has independent options for `very awa` and a four-digit year, initially 2024. Anima has no specified default quality tags and escapes literal parentheses in both prompts.
- Changing the model replaces the working negative prompt with that card's default. Editing the working prompt leaves the saved default intact. The existing **Clear all** button and a recipe preview are conveniences beyond the listed controls.
- V-Pred and long-prompt choices are stored now. Their reminders and warnings belong to Milestone 5. No logbook, status filters, ratings, favorites or other later features were added.

## Verified

- Automated Chromium checks passed for six recipes, card creation, editing, selection, deletion, draft recovery, cancellation, settings, copying and persistence on tablet and phone layouts in both orientations.
- A test exposed a cancelled draft reopening after an immediate reload. The fix discards the draft synchronously. The test passed on rerun.
- Checks with no model selected passed at eight screen sizes, including field order, skipped tags, pinned output, clearing and clipboard fallbacks. Reload now restores the working prompt as required by Milestone 2.
- Simulated unreadable storage and failed writes produced warnings. The page still assembled prompts. The test browser made no requests to other sites.
- The spec still matches the uploaded file byte for byte. The [agent instructions](AGENTS.md) are unchanged.

## Open issues and next steps

No known blocking bugs. Physical Android testing of Milestone 2 remains open. Browser storage is specific to this browser profile and page origin. Clearing site data can erase cards. Backup and import are planned for Milestone 6.

1. On Android Chrome, use the Milestone 2 version of `index.html` in a normal tab. Create a Pony card with trigger `moon`, extra tag `detailed` and default negative `blur`. Enter `fox` in Subject.
2. Check for `moon, score_9, score_8_up, score_7_up, detailed, fox`. Copy both prompts, rotate the tablet and reload the same page. Confirm the card and prompts return.
3. Edit the card to try NoobAI's two optional tags. Check that **Clear all** keeps the saved card. Select it again and try **Edit model** → **Delete model** on the test card.
4. Record feedback and address any Milestone 2 issues. Wait for the owner's approval before starting Milestone 3.

## Git history

- [PR #1](https://github.com/KainKarnage/mage-prompt-builder/pull/1) merged Milestone 1 at `515952b`. [PR #2](https://github.com/KainKarnage/mage-prompt-builder/pull/2) merged the session instructions and status file at `2dce633`.
- `milestone-2-model-cards` branches from `2dce633`. Commit `e826295` implements Milestone 2. The following documentation commit updates this file. Both changes belong to the same review.
