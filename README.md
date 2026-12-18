# Fluvent

Fluvent is a typeface in development, planned as a superfamily with Serif, Sans
and Mono branches. This repository is its public preview: **Fluvent Serif
Regular: letters, figures, punctuation, accented letters and mathematical symbols**.

![Fluvent Serif](documentation/specimen-cover.png)

| | |
|---|---|
| ![Alphabet](documentation/specimen-alphabet.png) | ![Figures](documentation/specimen-figures.png) |
| ![Punctuation and symbols](documentation/specimen-punctuation.png) | ![Accented letters](documentation/specimen-accents.png) |

![Mathematical symbols](documentation/specimen-math.png)

![Text](documentation/specimen-text.png)

## What the preview contains

- The capital letters `A`–`Z`, the lowercase letters `a`–`z`, the figures
  `0`–`9` and the space.
- Punctuation and symbols: the ASCII set, `¡ ¿ « » ‹ ›`, curly quotes
  `‘ ’ “ ” ‚ „`, `… – — · § © ª º ° €`.
- Accented letters for Spanish, French, Portuguese and German: `á é í ó ú ñ ü
  ç`, `à è ì ò ù`, `â ê î ô û`, `ã õ`, `ä ë ï ö ÿ`, their capitals, and the
  combining accents.
- Mathematical symbols: operators and relations `+ − ± × ÷ = ≠ ≈ ≡ < > ≤ ≥ ≪ ≫ ¬`,
  sets and logic `∀ ∃ ∈ ∉ ∋ ⊂ ⊃ ⊆ ⊇ ⊕ ∅ ∧ ∨ ∩ ∪ ∴ ∵ ∝`, geometry `∠ ⊥ ∥ ∘`,
  arrows `← → ↔ ⇐ ⇒ ⇔`, `∑ ∏ ∫ √ ∞ ∂ ∇ ∆ Δ`
  and the double-struck sets `ℂ ℕ ℚ ℝ ℤ`, plus `¢ £ ¥ ® ™ ¶ µ ‰ ′ ″` and the
  no-break spaces.
- Kerning (OpenType `kern`) for the pairs that need it, such as `To`, `Va`,
  `Wa`, `Yo`, `AV`, `Fa` and `LT`, between figures, such as `74`, `75` and
  `17`, and with punctuation, such as `“A”`, `T.`, `V,` and `L’`.
- Tabular figures (OpenType `tnum`), all of one width, so columns of numbers
  line up. They are off by default; text uses the proportional figures.
- Superscript and subscript figures `⁰¹²³⁴⁵⁶⁷⁸⁹` and `₀₁₂₃₄₅₆₇₈₉` (also OpenType `sups`
  and `subs`), for footnotes, powers, chemical formulas and indices.
- Ligatures for `fi` and `fj` (OpenType `liga`), so the hook of the `f` does not
  collide with the dot of the `i` or the `j`.
- One weight: Regular.

Greek letters (apart from `Δ`), other scripts and every other character are
not included yet. Applications show them
in a fallback font.

The font is unhinted, so on Windows it may look softer at small sizes than a
hinted font.

## Files

| File | Use |
|---|---|
| `fonts/ttf/FluventSerif-Regular.ttf` | Desktop applications |
| `fonts/webfonts/FluventSerif-Regular.woff2` | Websites |

## Installing

- **Linux:** copy the `.ttf` to `~/.local/share/fonts/` and run `fc-cache -f`.
- **Windows and macOS:** open the `.ttf` and choose *Install*.

## Using it on the web

```css
@font-face {
  font-family: "Fluvent Serif";
  src: url("FluventSerif-Regular.woff2") format("woff2");
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}

/* tables: figures of one width */
td.number {
  font-variant-numeric: tabular-nums;
}
```

## Roadmap

1. Greek letters, the rest of the mathematical block and the symbol set for Bold.
2. Bold, with the Regular and Bold masters interpolating into a variable font.
3. Fluvent Sans and Fluvent Mono.

## Changes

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
