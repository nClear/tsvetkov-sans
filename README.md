[![Tsvetkov Sans, Sans UI and Mono in motion](media/loop.webp)](https://fonts.nclear.pro/)

# Tsvetkov Sans

[![Release v0.2](media/version.svg)](https://github.com/nClear/tsvetkov-sans/releases/tag/v0.2) [![License OFL 1.1](media/license.svg)](OFL.txt)

**Free fonts for you and your AI agent.**

[Try the fonts](https://fonts.nclear.pro/) · [Download v0.2](https://github.com/nClear/tsvetkov-sans/releases/download/v0.2/Tsvetkov-Fonts-v0.2.zip) · [Watch the film](https://fonts.nclear.pro/media/loop.mp4) · [Type specs](https://fonts.nclear.pro/reference.html)

After 28 years in design, I finally drew my first typeface. AI took care of the repetitive technical work. That gave me more time to redraw the same 8 until it felt right.

— [Ilia Tsvetkov](https://nclear.pro/)

| Family | Where to use it | Weight |
| --- | --- | --- |
| Tsvetkov Sans | Headlines, posters and body text | 100–900 |
| Tsvetkov Sans UI | Interfaces, clocks and tables with tabular digits by default | 100–900 |
| Tsvetkov Mono | Code, timecodes and terminal graphics | 400–700 |

All three have optical sizing and a continuous slant from upright to 12° right. Sans and Sans UI also let you adjust width and shift rounded forms toward a rounded square with the SQRE axis.

## Use on the web

Copy [Tsvetkov.css](Tsvetkov.css) and the [fonts](fonts/) directory side by side. Keep [OFL.txt](OFL.txt) with the files.

```html
<link rel="stylesheet" href="./Tsvetkov.css">
```

```css
body { font-family: "Tsvetkov Sans", sans-serif; }
h1 { font-weight: 800; font-variation-settings: "wdth" 95, "SQRE" 61; }
time { font-family: "Tsvetkov Sans UI", sans-serif; }
code { font-family: "Tsvetkov Mono", monospace; }
em { font-style: oblique 8deg; }
```

For desktop use, install the TTF files from the ZIP above.

## For AI agents

Read [type.json](type.json) for axes, character coverage, file paths and SHA-256 checksums. Resolve relative paths from the directory containing the manifest. Check the actual text for missing characters before choosing a family.

## License

The fonts are free for personal and commercial use under the [SIL Open Font License 1.1](OFL.txt). **Tsvetkov** is a Reserved Font Name. If you distribute a modified version, including a subset, remove Tsvetkov from its name unless you have explicit written permission from the copyright holder. Include the copyright notice and license when redistributing fonts. The fonts cannot be sold on their own.
