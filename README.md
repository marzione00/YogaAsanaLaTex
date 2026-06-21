# yogasana

A LaTeX package providing a library of **182 yoga āsana pictograms** drawn as minimalist TikZ stick-figure ideograms — one unique glyph per āsana, plus a keyed registry for lookup, naming, aliases and an auto-generated catalogue.

Every glyph is pure vector TikZ (no images, no external fonts), inherits a single configurable ink colour, and scales cleanly to any size. The package is self-contained: it requires only `tikz` and `xcolor`.

---

## Features

- **182 distinct glyphs for 182 āsana** — a strict one-to-one mapping (bijection): no two āsana share a pictogram, and no pictogram is left unused.
- **Keyed registry** with stable, ASCII, lowercase-hyphen keys (e.g. `adho-mukha-svanasana`).
- **47 English aliases** mapping common names to the canonical Sanskrit keys (e.g. `downward-dog` → `adho-mukha-svanasana`).
- **Single-colour, scalable line art** — set the ink colour once with `\setasanaink{...}`.
- **Auto-generated catalogue** (`\asanachart`) grouped into 12 thematic families.
- **Inline use everywhere** — glyphs are ordinary commands you can drop into running text, headings, tables, sequence cards, or slides.

---

## Requirements

- A LaTeX2e engine (`pdflatex`, `lualatex`, or `xelatex`).
- Packages: `tikz`, `xcolor` (both loaded automatically).

No other dependencies. The package does **not** require `classicthesis`, fonts, or shell-escape.

---

## Installation

Copy `yogasana.sty` next to your document, or into your local texmf tree:

```
~/texmf/tex/latex/yogasana/yogasana.sty
```

Then load it:

```latex
\usepackage{yogasana}
```

---

## Quick start

```latex
\documentclass{article}
\usepackage{yogasana}
\begin{document}

% Use a glyph directly:
Downward dog: \poseDog

% Or look it up by key:
\asanaicon{adho-mukha-svanasana}

% Icon + name together:
\asanaentry{marichyasana-c}

% How many āsana are registered?
This library registers \asanatotal{} āsana.

% The full illustrated catalogue:
\asanachart

\end{document}
```

---

## Public API

| Command | Description |
|---|---|
| `\poseXxx` | The raw glyph commands (e.g. `\poseDog`, `\poseWarriorII`). Each is a standalone `tikzpicture`. |
| `\DeclareAsana{key}{\poseCmd}{Display Name}` | Register an āsana: bind a key to a glyph and a display name. |
| `\AsanaAlias{newkey}{existingkey}` | Add an alternative key (synonym) for an already-registered āsana. |
| `\asanaicon{key}` | Render the glyph for `key` (resolves aliases). |
| `\asananame{key}` | Print the display name for `key`. |
| `\asanaentry{key}` | Convenience: icon followed by name. |
| `\asanakey{key}` | Typeset the raw key (with breakable hyphens), useful in tables. |
| `\asanatotal` | Expands to the number of registered āsana. |
| `\asanachart` | Emit the full catalogue (all registered āsana with icon, name and key). |
| `\setasanaink{color}` | Set the ink colour used by every glyph. |

### Styling

All glyphs share the TikZ style `asanaglyph` (fixed millimetre units, `line width=1.25pt`, stroke and fill in `asanaink`). The default ink is a terracotta `Accent` colour (`HTML 7A3E2A`).

```latex
\setasanaink{black}              % monochrome
\setasanaink{teal!70!black}      % any xcolor expression
```

Because each glyph is a `tikzpicture` with fixed physical units, resize with `graphicx`:

```latex
\scalebox{1.8}{\poseDog}
\resizebox{2cm}{!}{\asanaicon{vrschikasana}}
```

---

## Naming conventions

- **Keys** are lowercase, hyphen-separated, pure ASCII: `eka-pada-koundinyasana-i`, `urdhva-mukha-svanasana`.
- **Display names** use a consistent ASCII transliteration (e.g. `ś` → `s`: *Sirsasana*, *Sarvangasana*).
- **Variant numbers use Roman numerals**, both in keys and in glyph command names — LaTeX control sequences cannot contain digits. So you will see `\poseWarriorII`, `virabhadrasana-ii`, `eka-pada-rajakapotasana-ii`.
- **Aliases** give the familiar English name as an additional key pointing to the canonical Sanskrit one. They are *synonyms of the same pose* and therefore share its single glyph — they never introduce a second pictogram.

---

## Catalogue families

The 182 āsana are organised into twelve families:

| Family | Count |
|---|---:|
| Markers (salutations) | 5 |
| Standing | 28 |
| Standing balances | 14 |
| Seated & lotus | 25 |
| Seated forward bends | 18 |
| Twists | 7 |
| Hips & splits | 13 |
| Backbends / extensions | 21 |
| Core & arm balances | 25 |
| Inversions | 14 |
| Supine / restorative | 6 |
| Quadruped / warm-up | 6 |

---

## Repository contents

| File | What it is |
|---|---|
| `yogasana.sty` | The package. |
| `catalogo-yogasana.pdf` | The full illustrated catalogue (all 182 āsana, by family). |
| `tavola-ideogrammi.pdf` | Contact sheet of every glyph labelled with its `\poseXxx` command. |
| `esempio-yogasana.tex` | A minimal usage example. |

---

## Design notes

The library aims for **one legible, distinct silhouette per āsana**. Where two poses genuinely differ in shape (an extended vs. bent leg, a bound arm, a supine vs. seated orientation, a revolved variant), the distinction is anatomical. For the handful of poses that share an essentially identical stick-figure silhouette — the three meditative seats, the three headstand hand-positions, the standing forward-fold trio — the distinction is **conventional but deliberate**: an exaggerated hand, foot, base or mudrā marker keeps each glyph individually recognisable. Glyph distinctness was checked with a pairwise pixel-difference audit; no two glyphs are identical.

These are schematic ideograms, not anatomical references: they are meant to label, index and decorate practice sequences, course materials and reference cards.

---

## License

Suggested: **LPPL 1.3c** (the standard choice for LaTeX packages) — adjust to your preference before publishing.

## Author

*Add your name / handle here.*
