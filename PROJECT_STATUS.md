# Mage Prompt Builder — project status

Updated December 18, 2026

**Milestone 3 is implemented on `milestone-3-logbook` for review and Android testing.** The owner tested the merged Milestones 1 and 2 in Chrome on an Android tablet and reported that both worked well. Milestone 4 has not started.

## Implemented

- **New model** and **Edit model** now have a **Logbook** section on the same card. Choose Untested, Works, Needs VAE (won't work on Mage) or Skip. Tap one to five stars, enter a short Best for description and add notes. **Save model** applies both sections. **Cancel** discards the edits.
- **Date tested** uses the device's local date when the status changes. Changing only notes or a rating keeps the old date. Returning to the original status before saving restores its original date.
- Filter the picker by status or choose **All statuses**. Sort by name A–Z or by rating from five stars down, with unrated cards last and ties in name order. The browser remembers these choices.
- **Save as favorite** stores the current positive and negative prompts, all nine input fields and an optional seed and settings for the selected model. The logbook shows the saved favorite. Saving again offers to replace it. **Load favorite** restores the fields and prompts and shows the seed and settings below the output.
- [The builder](index.html) still supports No model, all six model recipes, live output, both Copy buttons, model editing and browser saving. **Clear all** clears the working prompt and selection while keeping saved models and favorites.

## Decisions and scope

- [The approved spec](SPEC.md) and [agent instructions](AGENTS.md) are unchanged. No known deviations from Milestone 3. The app remains a single HTML file with no external calls.
- Existing cards use the same browser storage keys. They start as Untested, with an empty test date and no rating. Tapping the current rating again clears it.
- If a filter excludes the selected model, the picker deselects it and keeps the nine prompt fields. Saving a card outside the active filter resets the filter so that card stays visible.
- Each favorite stores both the individual fields and the finished output. This avoids duplicating model tags and preserves the exact saved prompts even if the model recipe changes. Editing the loaded prompt resumes live assembly with the current recipe.

## Verified

- Automated Chromium tests opened data written by the merged Milestone 2 page, including an unfinished edit. Cards, settings and prompts survived the upgrade.
- Tablet and phone tests in portrait and landscape covered all four statuses, local dates across two days, all five ratings, notes, cancellation, draft recovery, filtering, sorting, ties and reloads.
- Tests saved different favorites on two models, checked optional metadata, cancelled and confirmed replacements, changed trigger words, reloaded and verified the restored fields and outputs.
- Earlier checks passed for all six recipes, card creation and deletion, browser storage errors and clipboard fallbacks. The original prompt workflow passed at eight screen sizes. The spec matches the approved upload byte for byte.

## Open issues and next steps

No known blocking bugs. Milestone 3 still needs a physical Android test. Chrome keeps data separately by browser profile and site. A downloaded file may use different storage from the hosted page. Clearing site data can erase the logbook.

1. Test two disposable models with different statuses and ratings. Check today's date after a status change, then edit only the notes and verify the date stays put.
2. Try filtering by Works, return to All statuses and check both sort orders.
3. Save a favorite with a seed and settings. Change the fields, reload the page and load the favorite. Check both prompts, the individual fields and the seed. Try a second model and rotate the tablet.
4. Record feedback and resolve any Milestone 3 issues. Wait for approval before starting Milestone 4.

## Git history

- [PR #1](https://github.com/KainKarnage/mage-prompt-builder/pull/1) merged Milestone 1 at `515952b`. [PR #2](https://github.com/KainKarnage/mage-prompt-builder/pull/2) merged the session instructions at `2dce633`.
- [PR #3](https://github.com/KainKarnage/mage-prompt-builder/pull/3) merged Milestone 2 into `main` at `c3f8d3a`.
- `milestone-3-logbook` starts at `c3f8d3a`. The Milestone 3 commit contains the builder and this status update for review.
