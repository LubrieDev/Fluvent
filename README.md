# Fluvent

Fluvent is a type superfamily with three branches: **Fluvent Serif**, **Fluvent Sans
Serif** and **Fluvent Mono**. Each one comes in Regular, Medium and Bold, with letters,
figures, punctuation, accented letters and mathematical symbols, as static fonts and as
a variable font. The three cover the same characters, and the Mono adds the box-drawing
and block characters that terminal programs use.

**Status:** the designs of the three families are final.

<picture><source media="(prefers-color-scheme: dark)" srcset="documentation/plate-cover-dark.png"><img src="documentation/plate-cover-light.png" alt="Fluvent: a page in Serif, code in Mono and a phone in Sans Serif" width="100%"></picture>

## Fluvent Serif

<picture><source media="(prefers-color-scheme: dark)" srcset="documentation/plate-serif-dark.png"><img src="documentation/plate-serif-light.png" alt="Fluvent Serif: alphabet, figures, weights and text" width="100%"></picture>

<br><br>

<picture><source media="(prefers-color-scheme: dark)" srcset="documentation/plate-serif-characters-dark.png"><img src="documentation/plate-serif-characters-light.png" alt="Every other character of Fluvent Serif" width="100%"></picture>

## Fluvent Sans Serif

<picture><source media="(prefers-color-scheme: dark)" srcset="documentation/plate-sans-dark.png"><img src="documentation/plate-sans-light.png" alt="Fluvent Sans Serif: alphabet, figures, weights and text" width="100%"></picture>

<br><br>

<picture><source media="(prefers-color-scheme: dark)" srcset="documentation/plate-sans-characters-dark.png"><img src="documentation/plate-sans-characters-light.png" alt="Every other character of Fluvent Sans Serif" width="100%"></picture>

## Fluvent Mono

<picture><source media="(prefers-color-scheme: dark)" srcset="documentation/plate-mono-dark.png"><img src="documentation/plate-mono-light.png" alt="Fluvent Mono: alphabet, figures, weights and code" width="100%"></picture>

<br><br>

<picture><source media="(prefers-color-scheme: dark)" srcset="documentation/plate-mono-characters-dark.png"><img src="documentation/plate-mono-characters-light.png" alt="Every other character of Fluvent Mono" width="100%"></picture>

## What the fonts contain

- Three families, Serif, Sans Serif and Mono, each with three weights, Regular (400), Medium
  (500) and Bold (700), and a variable font with the weight axis (`wght`, 400 to
  700) that gives every weight in between.
- The capital letters `A`–`Z`, the lowercase letters `a`–`z`, the figures
  `0`–`9` and the space.
- Latin Extended letters for other European languages and more, such as `ß æ œ ø ð þ`,
  `ą ć č ę ł ń ř š ž` and their capitals, with their combining marks.
- The modern Greek alphabet, `Α`–`Ω` and `α`–`ω` with `ς`, and its accented vowels, with
  tonos and dialytika: `ά έ ή ί ό ύ ώ ϊ ϋ ΐ ΰ` and their capitals.
- Fractions `½ ⅓ ¼ ⅛`, currencies `₱ ₩ ₹ ₽`, and symbols such as
  `† ‡ • ‽ № ℅ ↑ ↓ ★ ♠ ♣ ♥ ♦ ♪ ✓ ✗ □ ⟨ ⟩`.
- Punctuation and symbols: the ASCII set, `¡ ¿ « » ‹ ›`, curly quotes
  `‘ ’ “ ” ‚ „`, `… – — · § © ª º ° €`.
- Accented letters for Spanish, French, Portuguese and German: `á é í ó ú ñ ü
  ç`, `à è ì ò ù`, `â ê î ô û`, `ã õ`, `ä ë ï ö ÿ`, their capitals, and the
  combining accents.
- Mathematical symbols: operators and relations `+ − ± × ÷ = ≠ ≈ ≡ < > ≤ ≥ ≪ ≫ ¬`,
  sets and logic `∀ ∃ ∈ ∉ ∋ ⊂ ⊃ ⊆ ⊇ ⊕ ∅ ∧ ∨ ∩ ∪ ∴ ∵ ∝`, geometry `∠ ⊥ ∥ ∘`,
  arrows `← → ↔ ⇐ ⇒ ⇔`, `∑ ∏ ∫ √ ∛ ∜ ∞ ∂ ∇ ∆ Δ`, `∓ ∄ ‖ ⋅ ∶ ∷`, ceiling and
  floor `⌈ ⌉ ⌊ ⌋`, the transpose `ᵀ`, the signs `⁺ ⁼ ⁽ ⁾` and `₊ ₋ ₌ ₍ ₎`,
  and the double-struck sets `ℂ ℕ ℚ ℝ ℤ`, plus `¢ £ ¥ ® ™ ¶ µ ‰ ′ ″` and the
  no-break spaces.
- In the Mono, every character has the same width (600 units of 1000; the combining
  accents take none), the `0` has a dot that sets it apart from the `O`, and `1`, `l`
  and `I` have different shapes.
- Only in the Mono: the 160 box-drawing and block characters (U+2500 to U+259F), such as
  `┌ ─ ┐ │ ╭ ╮ ═ ║ █ ▌ ░`.
- In the Serif and the Sans Serif: kerning (OpenType `kern`) for the pairs that need it, such as `To`, `Va`,
  `Wa`, `Yo`, `AV`, `Fa`, `LT` and `ab`, between figures, such as `74`, `75`
  and `17`, and with punctuation, such as `“A”`, `T.`, `V,` and `L’`.
- Tabular figures (OpenType `tnum`) in the Serif and the Sans Serif, all of one width,
  so columns of numbers line up. They are off by default; text uses the proportional
  figures. In the Mono, all figures already have one width.
- Superscript and subscript figures `⁰¹²³⁴⁵⁶⁷⁸⁹` and `₀₁₂₃₄₅₆₇₈₉`, and the
  superscript minus `⁻` (also OpenType `sups` and `subs` in the Serif and the Sans Serif), for footnotes, powers
  such as `10⁻³`, chemical formulas and indices.
- Ligatures for `fi` and `fj` (OpenType `liga`) in the Serif and the Sans Serif, so the hook of the `f` does not
  collide with the dot of the `i` or the `j`; in the Sans Serif, an arch joins both letters.
  The Mono has no ligatures: code shows exactly the characters it contains.

Polytonic Greek, other scripts and every other character are
not included. Applications show them in a fallback font.

The fonts are unhinted, so on Windows they may look softer at small sizes than
hinted fonts.

## Files

| File | Use |
|---|---|
| `fonts/ttf/FluventSerif-*.ttf`, `FluventSansSerif-*.ttf`, `FluventMono-*.ttf` | Desktop applications, code editors and terminals: Regular, Medium and Bold |
| `fonts/variable/FluventSerif[wght].ttf`, `FluventSansSerif[wght].ttf`, `FluventMono[wght].ttf` | Desktop applications that support variable fonts |
| `fonts/webfonts/FluventSerif[wght].woff2`, `FluventSansSerif[wght].woff2`, `FluventMono[wght].woff2` | Websites (every weight from 400 to 700 in one file) |
| `fonts/webfonts/FluventSerif-*.woff2`, `FluventSansSerif-*.woff2`, `FluventMono-*.woff2` | Websites, static weights |

For each family, install either the static fonts or the variable font, not both: two fonts with
the same family name can confuse some applications.

## Installing

- **Linux:** copy the `.ttf` files to `~/.local/share/fonts/` and run `fc-cache -f`.
- **Windows and macOS:** open each `.ttf` and choose *Install*.

Then pick **Fluvent Mono** as the font of your terminal or code editor. In VS Code:

```json
"editor.fontFamily": "Fluvent Mono, monospace"
```

Close every window of a terminal that was open during the installation: it can keep the
measurements of the previous font until it starts again.

## Using it on the web

```css
@font-face {
  font-family: "Fluvent Serif";
  src: url("FluventSerif[wght].woff2") format("woff2");
  font-weight: 400 700;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Fluvent Sans Serif";
  src: url("FluventSansSerif[wght].woff2") format("woff2");
  font-weight: 400 700;
  font-style: normal;
  font-display: swap;
}

@font-face {
  font-family: "Fluvent Mono";
  src: url("FluventMono[wght].woff2") format("woff2");
  font-weight: 400 700;
  font-style: normal;
  font-display: swap;
}

body { font-family: "Fluvent Serif", serif; }
h1, nav, button { font-family: "Fluvent Sans Serif", sans-serif; }
code, pre { font-family: "Fluvent Mono", monospace; }

/* tables: figures of one width */
td.number {
  font-variant-numeric: tabular-nums;
}
```

## Roadmap

- Other scripts.

## Changes

- **1.110:** the three families gain the whole modern Greek alphabet, with its accented
  vowels, and more mathematics: `∓ ∄ ‖ ∛ ∜ ⌈ ⌉ ⌊ ⌋ ∶ ∷ ⋅ □ ✗ ᵀ` and the superscript and
  subscript signs. `π` now has a straight bar, like `τ`, and the `O` and the `E` of `Œ`
  join cleanly in Fluvent Serif and Fluvent Sans Serif. Combining accents now sit on their
  letter in Fluvent Serif and Fluvent Sans Serif (OpenType `mark`). In Fluvent Sans Serif and
  Fluvent Mono `∫` is redrawn with ball terminals, like that of the Serif; `₩`, `%` and `‰` are
  cleaner in Bold. In Fluvent Serif `ⁿ` has the weight and baseline of the superscript figures,
  and the lower bar of `≤ ≥` is a stroke of its own. `ⁿ` follows the superscript figures in the
  other two families as well, and `ᵀ` is heavier in their Bold. Everything else is as in 1.109.
- **1.109:** `6` and `9` are now drawn in one piece in the three families, in every weight, and `∂` is
  the `6` seen in a mirror. Spacing was reviewed pair by pair: collisions and tight or loose pairs are
  fixed in Fluvent Serif and Fluvent Sans Serif, and in Fluvent Mono `__` shows two underscores and wide
  letters have more space. Kerning changed, so some lines may break differently.
- **1.108:** Fluvent Serif: round letters no longer look faceted at large sizes. The curves of
  the font files now follow the drawings more closely; the Serif files are slightly larger. Widths
  and kerning are the same. Fluvent Sans Serif and Fluvent Mono have no design changes.
- **1.107:** Fluvent Serif: the hook of the `e` ends lower and just inside the bowl,
  with a wider opening under the bar, in every weight. The accented forms, `ę`, `æ` and `œ` follow it. Widths
  and kerning are the same, so lines do not break differently. Fluvent Sans Serif and Fluvent Mono
  have no design changes. The specimen images now show every character of the fonts.
- **1.106:** the three families gain the same new characters: Latin Extended letters such as
  `ß æ œ ø ð þ ł č ę`, fractions, more currencies, `Π Ω μ π` and symbols such as `✓ ★ ‽ №`.
  A review of every glyph then fixed curves, joins and accent placement. In Fluvent Serif the
  serifs of the `H` are as heavy as those of the other capitals, `ñ` and the accented `u`
  are centred, and the top serif of `R` and two serifs of `x` were evened out. In Fluvent Sans
  Serif the lower curve of `G` and `a` in Bold no longer flattens before the stem, and `S`,
  `s`, `p` and `@` are smoother. Some lines may break slightly differently.
- **1.105:** Fluvent Sans Serif: the lowercase is spaced more evenly. Words such as `foci`,
  `axes` or `directrices` no longer look broken apart: straight stems have a little more
  room and `r`, `t`, `f` and `x` sit closer to their neighbours. No drawing changes; lines
  may break slightly differently. Fluvent Serif and Fluvent Mono have no design changes.
- **1.104:** Fluvent Sans Serif: the `1` now has a wide foot serif, level on the left with
  its flag. `¹` and `₁` follow it. The `1` is wider, so lines with figures may break
  differently. Fluvent Serif and Fluvent Mono have no design changes.
- **1.103:** Fluvent Mono, a new family for code and the terminal, with the characters and
  weights of the other two, built on the shapes and the stroke weight of the Sans Serif,
  plus the box-drawing and block characters. Fluvent Sans Serif: the diagonal of the `2` is now as heavy as the rest of
  the figure; it used to thin out towards the foot, most visibly in Bold. `²` and `₂`
  follow it. Nothing else changes in it, and Fluvent Serif has no design changes.
- **1.102:** the final designs of both families, adjusted for text at small sizes.
  Fluvent Serif: a firmer Regular, with heavier thin strokes and joins, and a Bold
  raised to match; firmer figures with more space around them, so `1284` no longer
  runs together, and a level foot in the `0`; slightly wider letter and word
  spacing, so text takes about 4% more room; a longer, firmer tail in the comma, the
  semicolon and the curly quotes; a heavier ring in the `@`; new `« » ‹ ›`, with
  the shape of those of the Sans Serif and short serifs; and more room after the `G`
  and in `fa`, `fe` and `fr`. Fluvent Sans Serif: many letter pairs that stood too
  close are opened, such as `ge`, `ra`, `Pa` and `Rá`, and `Ka` no longer touches in
  Bold; slightly wider word spaces; a slightly firmer Regular and a clearly heavier
  Bold; more white between the hyphen and `1` or `7`, as in `07-12`, and in `22` and
  `33`; more room between the angle and the bar of `≤ ≥`; and the `⊕` of the Medium,
  which was drawn wrong, corrected.
- **1.101:** Fluvent Sans Serif: narrower `W` and `w`, with the diagonals brought
  closer together at the same stroke weight; the tilde accent of `ñ Ñ ã õ Ã Õ` (and
  the combining tilde) now has the shape of the `~` sign, with straight-cut ends;
  more white between `R` and `a`, so `Rápido` no longer looks tight, and between `w`
  and its neighbours. Fluvent Serif has no design changes.
- **1.100:** Fluvent Sans Serif, a new family with the same characters, weights and
  features as the Serif. In Fluvent Serif: a static Medium (500); a redrawn `G`;
  mathematical signs, arrows and symbols such as `%`, `#` and `/` with one common
  stroke, that of the dashes; acute and grave accents with a level foot, centred
  over the letter by that foot; and figures, `€` and `£` at the height of the
  capitals, so they stay level with each other at every size on screen.
- **1.000:** Fluvent Serif is finished. Bold (700), derived point for point from
  the Regular so the two interpolate, and a variable font with the weight axis
  (400 to 700, with a Medium instance); tighter spacing after `a` (`ab`, `at`,
  `au`, `av`, `ad`); superscript and subscript figures set closer together, so
  `x¹⁰` and `a₁₃` keep the rhythm of `10`; the superscript minus `⁻`; a rounder
  inside to the hook of `f`, `fi` and `fj`; stray double points removed from a
  few outlines; and a specimen with the weights.
- **0.500:** the mathematical block completed and redrawn: operators and relations
  (`≡ ≪ ≫`), set and logic signs (`∉ ∋ ⊃ ⊆ ⊇ ∅ ∧ ∨ ∩ ∪ ∴ ∵ ∝`), geometry
  (`∠ ⊥ ∥ ∘`) and arrows (`← → ↔ ⇐ ⇒ ⇔`), with one stroke weight and the same
  terminals in all of them; superscript and subscript figures (`sups`, `subs`);
  the `¬` with terminals; and an updated specimen.
- **0.400:** punctuation and symbols, accented letters, kerning with
  punctuation, mathematical symbols (`∑ ∏ ∫ √ ∞ ∂ ∇ ∆ ∀ ∃ ∈ ⊂ ⊕ ≈ ≠ ≤ ≥`, operators and
  the sets `ℂ ℕ ℚ ℝ ℤ`) and a new specimen.
- **0.300:** figures `0`–`9`, with kerning between figures and tabular figures
  (`tnum`).
- **0.200:** capital letters `A`–`Z` and kerning.
- **0.100:** lowercase letters `a`–`z`, with the `fi` and `fj` ligatures.

## License

Fluvent is licensed under the [SIL Open Font License, Version 1.1](OFL.txt).
You can use it, study it, modify it and redistribute it, including in commercial
work, as long as the fonts themselves are not sold on their own.

Copyright 2026 The Fluvent Project Authors (https://github.com/LubrieDev/Fluvent)
