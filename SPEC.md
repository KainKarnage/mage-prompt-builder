# Mage Prompt Builder — Spec v1 (draft, Dec 15, 2026)

## What this is
A single web page that helps me (a beginner, using an Android tablet in Chrome) build tag-style prompts for SDXL-family models on Mage.Space, and keep a logbook of the hundreds of CivitAI models I've imported. It does NOT connect to Mage or CivitAI. I copy the finished prompt and paste it into Mage myself.

## Ground rules for building it
- Plain HTML, CSS, and JavaScript in as few files as possible. No frameworks, no build step, no server, no AI calls.
- It will be hosted free on GitHub Pages and opened in Chrome on an Android tablet (sometimes a phone). Design for touch first: big tap targets, readable text, works in portrait and landscape.
- All data is saved in the browser (localStorage). No accounts, no passwords, no personal information anywhere in the project.
- Dark theme with one accent color.
- I'm learning how coding agents work. Build it in the small milestones listed at the bottom, and after each one, explain in plain language what you changed and why.

## Supported model types
SDXL Plus (Mage's built-in SDXL), SDXL, Pony, Illustrious, NoobAI, and Anima. Mango and other natural-language models are out of scope.

V-Pred is not a separate type. It is a yes/no checkbox on a model card, used mostly with NoobAI and some Illustrious models.

## Screen layout (top to bottom)
1. **Model picker.** Choose a saved model. Can filter by status and sort by rating or name. Buttons: New model, Edit model.
2. **Prompt fields**, in this order: Subject, Face and body, Hair, Clothing, Pose and action, Setting, Lighting, Style, Framing. Each is a text box for comma-separated tags.
3. **Output panel, pinned to the bottom of the screen.** Shows the finished positive prompt and negative prompt, each with a Copy button, a token counter, and a settings reminder line.

## Model cards
Each saved model holds:
- Name
- Type (SDXL Plus, SDXL, Pony, Illustrious, NoobAI, Anima)
- V-Pred (yes/no)
- Trigger words from the CivitAI author
- Extra quality tags, if the author recommends any (optional, added on top of the type's defaults)
- Default negative prompt
- Recommended settings from the author, as a free-text note (e.g. "CFG 5, 28 steps, Euler a")
- Long-prompt option on? (yes/no; controls the 75-token warning)
- CivitAI link (optional)

**Logbook section on the same card:**
- Status: Untested, Works, Needs VAE (won't work on Mage), Skip
- Rating: 1 to 5 stars
- Best for: short note
- Notes: free text
- Date tested: filled in automatically when the status changes
- Favorite prompt: one saved positive prompt, negative prompt, and optional seed and settings. A "Save as favorite" button stores the current output; a "Load favorite" button fills the fields back in.

## How the positive prompt is assembled
In this order, separated by commas, skipping empty parts:
1. The model's trigger words
2. The type's default quality tags (see recipes)
3. The model's extra quality tags
4. Trigger words of any LoRAs added to this prompt
5. The prompt fields, in the order listed above

The output updates live as I type.

## Type recipes (default quality tags)
- **SDXL Plus, SDXL, Illustrious:** `masterpiece, best quality, absurdres`
- **Pony:** `score_9, score_8_up, score_7_up`
- **NoobAI:** `masterpiece, best quality`, plus optional checkboxes to add `very awa` and a year tag such as `year 2024`
- **Anima:** tag style like the others. Literal parentheses in my text must be output as `\(` and `\)`, because plain parentheses are read as weighting. Weight syntax added by the weight buttons stays unescaped.

These defaults should be easy to change later in one place in the code.

## Weight buttons
Each prompt field has a way to pick one tag and tap **+** or **−**. `+` turns `neon lights` into `(neon lights:1.1)`, then 1.2, 1.3, up to 1.5. `−` goes down to 0.5. Returning to 1.0 removes the parentheses.

## LoRA cards
A smaller card type: name, trigger words, recommended strength, notes. On the builder screen I can add up to 5 LoRAs to the current prompt; their trigger words go into the prompt automatically, and their names and strengths show in the settings reminder line.

## Character presets
Saved bundles of tags for a recurring character (e.g. face, body, and hair tags). Tapping a preset fills the matching fields. I can create, edit, and delete presets.

## Token counter and warnings
- Show an approximate token count for the positive prompt. Approximate is fine; label it "about".
- If the model's long-prompt option is OFF and the count goes over 75, show a warning that tags past the limit may be ignored.
- If V-Pred is checked, show a reminder: "V-Pred model: choose Mage's V-Pred scheduler and check the author's settings." (I'll fill in the exact scheduler names later.)
- Plain SDXL models only: an optional field for negative embeddings (textual inversions). Hide it for SDXL Plus, which doesn't take them.

## Pre-import VAE checklist
A separate screen I open before importing a model from CivitAI. A checklist:
- Does a file name say "noVAE", or does the page offer a separate VAE download?
- Do the showcase images list a VAE under their resources?
- Do comments mention "washed out", "faded", or "gray"?
- Does the description say a VAE is required?
If any are checked, show "Likely needs a VAE — won't work on Mage" and offer to save the model with status Needs VAE so I never import it again.

## Saving and backup
- Everything saves automatically in the browser.
- **Export** downloads all data as one JSON file. **Import** loads that file back (ask before replacing existing data).

## Milestones (build in this order, stop after each for me to test)
1. Page layout with the prompt fields and the live output panel with Copy buttons. No saving yet.
2. Model cards (create, edit, delete, pick) with trigger words and type recipes feeding the output. Save to the browser.
3. Logbook section, status filter, rating sort, favorite prompt save/load.
4. Weight buttons, character presets, LoRA cards.
5. Token counter and warnings, V-Pred reminder, VAE checklist screen.
6. Export and import backup.

## Later (not v1)
Prose-to-tag conversion, automatic import from CivitAI.
