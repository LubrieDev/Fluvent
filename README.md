# Fluvent

Fluvent is a typeface in development, planned as a superfamily with Serif, Sans
and Mono branches. This repository is its public preview: **Fluvent Serif
Regular, capital and lowercase letters and figures**.

![Fluvent Serif specimen](documentation/specimen.png)

## What the preview contains

- The capital letters `A`–`Z`, the lowercase letters `a`–`z`, the figures
  `0`–`9` and the space.
- Kerning (OpenType `kern`) for the pairs that need it, such as `To`, `Va`,
  `Wa`, `Yo`, `AV`, `Fa` and `LT`, and between figures, such as `74`, `75` and
  `17`.
- Tabular figures (OpenType `tnum`), all of one width, so columns of numbers
  line up. They are off by default; text uses the proportional figures.
- Ligatures for `fi` and `fj` (OpenType `liga`), so the hook of the `f` does not
  collide with the dot of the `i` or the `j`.
- One weight: Regular.

Punctuation, accented letters and every other character are not
included yet. Applications show them in a fallback font.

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

1. Punctuation and symbols for Fluvent Serif.
2. Accented letters and the rest of the Spanish set (`ñ`, `¿`, `¡`, `«`, `»`).
3. Bold, with the Regular and Bold masters interpolating into a variable font.
4. Fluvent Sans and Fluvent Mono.

## Changes

- **0.300:** figures `0`–`9`, with kerning between figures and tabular figures
  (`tnum`).
- **0.200:** capital letters `A`–`Z` and kerning.
- **0.100:** lowercase letters `a`–`z`, with the `fi` and `fj` ligatures.

## License

Fluvent is licensed under the [SIL Open Font License, Version 1.1](OFL.txt).
You can use it, study it, modify it and redistribute it, including in commercial
work, as long as the fonts themselves are not sold on their own.

Copyright 2026 The Fluvent Project Authors (https://github.com/LubrieDev/Fluvent)
