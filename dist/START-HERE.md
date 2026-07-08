# Start here 🌼

This folder is the **John Derian–inspired design system**, ready to use anywhere
(including Claude Code). You do not need to install anything.

## What's inside
- **`bouquet/index.html`** — the finished "Bouquet of Borrowed Wisdom" page. Double-click
  it to open in a browser. Touch a flower to draw a saying.
  - To change the sayings, open `bouquet/index.html` in any text editor and edit the
    `QUOTES` list near the bottom. To change which flowers appear, edit `BLOOMS`.
- **`assets/`** — all the cut-out flowers, leaves, stickers, and the fonts.
- **`styles.css` + `tokens/`** — the brand colors, type, spacing, and aged-paper texture.
  Link `styles.css` in any HTML page to get the whole look.
- **`readme.md`** — the full brand guide (voice, colors, type, motion, iconography).

## Using it with Claude Code
1. Put this whole folder in your GitHub repo (drag-and-drop on github.com works).
2. In Claude Code, say: *"Read `readme.md` in this folder and use this brand system.
   Link `styles.css` for the fonts/colors and use the flowers in `assets/`. For the
   bouquet, start from `bouquet/index.html`."*

That's it — no skill setup required. (If you ever DO want it to auto-trigger as a
skill, the top-level project also has a `SKILL.md` you can copy in.)

## Note
The `bouquet/index.html` page loads React from the internet the first time (a common,
safe library). If you want a version with zero internet calls, just ask.
