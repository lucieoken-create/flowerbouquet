# John Derian–Inspired Design System

A botanical, decoupage-flavored design system for building warm, antique-feeling
interfaces and assets — the visual world of hand-colored 18th/19th-century flower
plates, mounted on aged cream paper. Built to seed "vibe-coded" projects with a
consistent, ownable look: cut-out flowers, specimen-book serifs, and a muted-rich
pigment palette.

> **Not affiliated with John Derian Company Inc.** This system is *inspired by* the
> decoupage / antique-botanical aesthetic. It contains **no** John Derian logo,
> wordmark, or copyrighted artwork. All floral assets here are original,
> AI-generated botanical illustrations owned by the project author (generated via
> google-nano-banana / ElevenLabs), then cut to transparent PNGs.

---

## Sources & provenance

- **Original inspiration** (6 reference photos of vintage prints + a John Derian
  notepad): used only to establish mood in early exploration. **Removed** from the
  project — the author did not have rights to distribute them. Nothing in the
  shipped system derives from those images.
- **Licensed source art**: `github.com/lucieoken-create/flowerboquet` →
  `references/{full flowers, leaves, flower sets}` — ~32 original AI-generated
  botanical PNGs. Copied into `raw/` and cut into the transparent assets in
  `assets/`.
- **Fonts**: IM Fell family + EB Garamond, from `github.com/google/fonts` (OFL).
  See "Type substitution" below.

---

## Brand in one line

*An old botanist's specimen book, hand-tinted and gently foxed — flowers cut out
and arranged like decoupage, set in warm ink on cream paper.*

---

## CONTENT FUNDAMENTALS — how the brand writes

The voice is that of an **antique catalogue / plate book**: quiet, curatorial,
a little poetic, never salesy. It describes, it does not hype.

- **Tone**: warm, literate, understated. Reverent toward the object. Think museum
  wall-label meets 19th-century seed catalogue.
- **Person**: prefers the **object** or a gentle **imperative** over "you". Labels
  and names lead ("Papaver, double-flowered"; "Everything Roses"). Where address is
  needed, a soft second person is fine ("Choose a bloom.").
- **Casing**: **Title Case** for names and headings, often set in **small caps**
  for plate labels. Sentence case for descriptions. ALL-CAPS only for tiny
  eyebrow/seal text, always letter-spaced.
- **Numerals**: written out in prose where graceful ("eighty pages"), figures for
  plate numbers and catalogue data ("Pl. 9", "No. 789").
- **Punctuation**: comfortable with the em dash, the semicolon, and the botanical
  Latin binomial in *italics*. Captions often end without a period.
- **Emoji**: **never.** No emoji, anywhere. If an ornament is wanted, use a
  fleuron (❧ ✽ ❦) or a hairline rule — sparingly.
- **Length**: short. A title, a Latin name, a line of description. Whitespace and
  the image do the work.

**Examples**
- Plate label: *Papaver Rhoeas* — L. 6 · Pl. 789
- Product-ish name: "Everything Roses — 80-Page Notepad"
- Caption: *The Guernsey Lily. A bulbous-rooted plant; it loves a light soil and a
  warm place*
- Eyebrow: `E S T. ​A ​C U R I O S I T Y`
- Micro-copy: "Choose a bloom." / "Pressed & mounted."

---

## VISUAL FOUNDATIONS

### Palette
Drawn from hand-tinted engravings. Warm throughout; nothing is pure black or pure
white. Full tokens in `tokens/colors.css`.

- **Paper / neutrals** — the ground of everything. Warm creams and parchment:
  `--paper-100 … --paper-500` (`#faf4e6` → `#cdb98f`). Default page is `--paper-200`.
- **Ink / sepia** — text and line-work are warm brown-black, never neutral gray:
  `--ink-900 #2b2117` (text) down to `--ink-300` (faint annotation).
- **Pigments** — the flower colors, each muted as if aged: poppy coral
  (`--poppy-500 #c8442a`), dusty rose (`--rose-500 #cf8593`), antique gold
  (`--gold-500 #d3a441`), faded teal (`--teal-500 #3e6e6b`), sage/stem green
  (`--sage-500 #6f7f52`), wine plum (`--plum-500 #8c4a5c`).
- **Semantic aliases**: `--surface-page/-card/-inverse`, `--text-strong/-body/-muted`,
  `--accent` (poppy), `--link`, etc. A `[data-surface="dark"]` scope flips text
  tokens for teal/forest/plum panels.

**Color vibe of imagery**: warm, slightly desaturated, hand-colored over a fine
engraved line. Greens lean olive/sage, not emerald. Reds are brick/coral, not
fire-engine. Everything sits on cream — imagery is never full-bleed cold white.

### Type
Antique **specimen-book serifs**, no script. See `tokens/typography.css`.
- **Display / titles**: IM Fell Pica (`--font-display`), or its small-caps cut
  `--font-display-sc` for plate labels.
- **Captions / botanical notes**: IM Fell English, italic-forward (`--font-caption`).
- **Body**: EB Garamond (`--font-body`) — variable weight, very readable.
- Scale is generous and print-like (`--text-2xs … --text-5xl`); headings run tight
  leading, body runs relaxed (1.66). Small caps get wide tracking (`--tracking-caps`).

### Backgrounds & texture
- Default background is solid warm cream. Two aged-paper treatments are available:
  - **`.paper-photo`** — a real scanned aged-paper image
    (`assets/textures/paper-cream.png`, 16:9, `background-size:cover`). The richest,
    most organic look; used on the bouquet. Best for hero/full-screen surfaces.
  - **`.paper-texture`** — a CSS-only fallback (warm/cool toning + tiled foxing
    speckle), fully portable with no image; add `.paper-grain` for extra tooth.
    Controlled by `--texture-strength` (0–1).
- Full botanical **plates** (`assets/plates/`) can serve as decorative reference or
  soft background art. Flowers themselves are **cut-outs** placed on paper like
  decoupage — not full-bleed photos.

### Cards, borders, shadows
- Cards are **paper**: `--surface-card` (near-white cream), tiny radius
  (`--radius-sm 4px` / `--radius-md 7px` — paper is nearly square-cornered), soft
  **warm sepia** shadow (`--shadow-sm/-md`), hairline border (`--line-hair`).
- **Plate framing**: `.plate-frame` gives a mounted-engraving look — inner mat,
  hairline keyline + offset outline. Use around framed botanical images.
- **Decoupage cut-outs**: `--shadow-cutout` is a two-layer warm drop shadow that
  lifts a transparent flower off the paper like a pasted scrap.
- Borders are thin ink hairlines or a `3px double` rule for a catalogue feel.

### Motion, hover, press
- Motion is **gentle and settling** — no bounce, no spring. Eases:
  `--ease-soft`, `--ease-inout`; durations 140/260/460ms.
- **Hover**: a bloom lifts slightly (small `translateY(-2px)` + scale ≤1.03) and its
  cut-out shadow deepens; links shift from `--link` (poppy) to `--link-hover` (plum).
  Buttons darken toward `--accent-strong`. No glow.
- **Press**: settle back down — remove the lift, shrink ~1% — like pressing a scrap
  flat. Never a hard color flash.
- Reveal/entrance: slow **fade + rise**, as if a page turning. Respect
  `prefers-reduced-motion`.

### Transparency & blur
Used rarely. Cream panels may sit at 92–96% opacity over a plate; avoid heavy
frosted-glass blur (it reads too modern). When a scrim is needed, use a warm
paper-tint wash, not a gray blur.

### Layout
- Comfortable reading measure (`--measure 66ch`), container `--container 1120px`.
- Generous margins; asymmetry and negative space are welcome (a single bloom in a
  wide field of cream is very on-brand).
- Grid/flex with `gap`; small radii; hairline dividers and fleurons between sections.

### Responsive & mobile
The system is fluid-first; a few rules keep the antique feel intact on small screens:
- **Type** is set with `clamp()` (display shrinks but never below ~2.4rem; body/quote
  scale by content length). All tokens are `rem`-based, so a root font-size bump
  scales everything.
- **Decoupage arrangements** (the bouquet posy) are the one thing that doesn't reflow —
  they're absolutely placed. On mobile, **scale the whole arrangement down**
  (`transform: scale()` from `bottom center`) rather than repositioning each stem, and
  **hide the flanking sprigs** below ~680px. See `templates/bouquet` for the pattern
  (`@media (max-width:680px)` → `.jd-posy{transform:scale(.6)}`, `.jd-sprig{display:none}`).
- **Cards / overlays**: cap at `max-width: 90vw`, reduce padding (~22px), and allow
  `max-height: 74vh; overflow:auto` so long quotes scroll instead of overflowing.
- **Touch**: blooms are large tap targets (≥150px); the hover-lift simply no-ops on
  touch, and the idle sway still reads. Keep any real controls ≥44px.
- **Viewport height**: prefer `100dvh` over `100vh` for full-bleed mobile screens to
  avoid the browser-chrome jump.
- The `Bouquet` component takes explicit `width`/`height` — wrap it in a scaler (or
  pass smaller values via a media query / `useMediaQuery`) for phone layouts.

---

## ICONOGRAPHY

The brand is **illustration-led, not icon-led.** There is no UI icon set in the
source and none is invented here.

- **Primary "icons" are the botanical cut-outs themselves** (`assets/flowers`,
  `assets/leaves`) and small **fleurons / printer's ornaments** as Unicode glyphs
  (❧ ❦ ✽ ✻ · —) set in the serif faces. Prefer these over line icons.
- **No emoji, ever.** No colored 2-tone icon system.
- If a functional UI glyph is genuinely required (e.g. a close ✕, a chevron for a
  gallery), use a **thin, single-weight serif-compatible glyph** or a minimal inline
  SVG at ~1.25px stroke in `--ink-700` — quiet, never a branded accent. No CDN icon
  font is bundled; if one is needed, match a hairline serif-era style and flag it.
- **Seals / stamps**: the oval "curiosity seal" motif (see `Seal` component) stands
  in for a logo lockup — an ornamental oval with letter-spaced small caps and a
  fleuron. This is an *original* ornament, not a reproduction of any real mark.

### Logo / wordmark
**There is no logo in the sources, so none was created.** Wherever a mark would go,
set the project/brand name in `--font-display` (or small caps `--font-display-sc`),
optionally inside the `Seal` ornament. Do not draw or approximate any real brand
mark.

---

## ASSET LIBRARY (`assets/`)

- **`flowers/`** — 20 transparent cut-out blooms (decoupage-ready):
  roses (`rose-pink-stem`, `rose-coral-stem`, `rose-pink-leafy`, `rose-red-stem`,
  `rose-red-leafy`, `rose-crimson`, `rose-cabbage-pink`, `rose-mauve`,
  `rose-wild-pink`), peonies/camellia (`peony-pink`, `peony-blush`, `peony-mauve`,
  `peony-pink-foxed`, `camellia-pink`), poppies (`poppy-white`, `poppy-white-dark`,
  `poppy-blue`, `poppy-blue-pair`), tulips (`tulips-maroon`, `tulips-maroon-white`).
- **`stickers/`** — 5 "die-cut sticker" versions that **keep their cream paper
  outline** (for a decoupage-scrap / sticker-sheet look): `sticker-rose-red`,
  `sticker-rose-crimson`, `sticker-poppy-blue`, `sticker-poppy-blue-pair`, and
  `sticker-tulips-maroon-white` (a full torn-paper specimen page).
- **`leaves/`** — 12 individual leaf cut-outs (`leaf-01…12`) + 3 foliage sprigs
  (`sprig-vine`, `sprig-branch`, `sprig-scroll`).
- **`plates/`** — 3 full multi-flower specimen plates for background/reference art
  (`plate-mixed-warm`, `plate-poppy-rose`, `plate-lily`).
- **`fonts/`** — self-hosted TTFs (see below).
- **`raw/`** — the full-resolution source PNGs + `_cutter.js` (the background-removal
  pipeline), kept so more assets can be cut later. Not shipped as cards.

### Cutting more assets later
`raw/_cutter.js` holds `adaptiveCut(image, {tol, cap})` — samples corner background,
flood-fills from the edges, anti-halos the fringe, keeps the largest component, and
trims. Saturated blooms on white/cream cut cleanly; very pale flowers on cream need
a higher `tol` (~60–78). A companion `stickerCut` (tight `tol`) preserves the cream
die-cut outline for sticker versions.

---

## Type substitution — FLAGGED

The John Derian look uses hand-set, engraved catalogue types we don't have licensed
files for. Substitutes chosen (all OFL, self-hosted in `assets/fonts/`):

- **IM Fell Pica / Pica SC / English** — a faithful revival of 17th-century Fell
  types; captures the inky, letterpress, slightly-irregular specimen-book feel.
- **EB Garamond** — classical old-style body serif.

**If you have specific display faces in mind** (e.g. a particular engraved or
Didone catalogue face), send the files and I'll swap `--font-display` /
`--font-caption` and re-cut the specimen cards.

---

## INDEX / manifest

- `styles.css` — global entry (import-only). Link this one file.
- `tokens/` — `colors.css`, `typography.css`, `spacing.css`, `texture.css`, `fonts.css`.
- `assets/` — `flowers/`, `stickers/`, `leaves/`, `plates/`, `textures/`, `fonts/`.
- `raw/` — source art + `_cutter.js`.
- `components/` — reusable React primitives (see each dir's `.prompt.md`):
  - `core/` — `Button`, `Card`, `Seal`, `Tag`, `Rule` (fleuron divider).
  - `botanical/` — `Botanical` (cut-out image), `PlateFrame`, `Bouquet`.
- `ui_kits/bouquet/` — the clickable "bouquet of quotes" demo (React version).
- `templates/bouquet/` — the same demo as a forkable **template** (`Bouquet.dc.html`),
  the modern way consuming projects seed a new design from this system.
- Foundation specimen cards: `guidelines/*.card.html` (Design System tab).
- `SKILL.md` — Agent Skill wrapper for downloading into Claude Code.

## HANDOFF TO CLAUDE CODE
This whole project is drop-in for Claude Code as an Agent Skill:
1. Download the project (or the folder) and place it where your skills live, e.g.
   `.claude/skills/john-derian-inspired-design/` — keep the internal structure intact
   (`SKILL.md` at the folder root, alongside `readme.md`, `styles.css`, `assets/`, …).
2. `SKILL.md`'s front-matter (`name`, `description`, `user-invocable: true`) is what
   Claude Code reads to surface the skill; it points at `readme.md` as the full guide.
3. In production code, link `styles.css` for the tokens/fonts and copy the `assets/`
   you need. The React components in `components/` are plain `.jsx` (React-only, no
   build-specific imports) — copy them in or translate the inline-token styling.
4. Fonts are self-hosted TTFs in `assets/fonts/` (relative `@font-face` in
   `tokens/fonts.css`) — no network/CDN dependency.
5. The `_ds_*` files are build artifacts of this authoring environment; you don't need
   them in a Claude Code project (link `styles.css` + use the component source directly).

## CAVEATS / open questions
- The bouquet ships with the author's 17 quotes; each bloom-touch draws the next from
  a shuffled deck (edit `quotes.js` / the DC logic to change them).
- The masthead is a cream **book-label plate** (thin ink keyline) framing the copy,
  set in Fell. The chosen type direction is IM Fell throughout.
- Pale-on-cream flowers were the hardest cut; re-run `_cutter.js` with a higher
  tolerance if any fringe appears at very large display sizes.
