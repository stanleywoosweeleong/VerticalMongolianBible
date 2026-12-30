# MongolianBichigBible

**This repository contains a machine-generated draft. It is not Scripture.**

The Gospel of John, rendered in Mongol bichig (traditional vertical script) by
an automatic conversion from a Mongolian Cyrillic translation. **No part of it
has been checked by anyone who reads Mongol bichig.** It exists so that the
translation team can judge whether a machine first pass is worth correcting.

**Do not read it in worship. Do not quote it. Do not print it. Do not pass it
on as a Bible.**

Roughly four words in ten are still in Cyrillic and are marked in amber on the
page. That is not damage — it is the part a person still has to do.

## What is here

| file | what it is |
|---|---|
| `index.html` | the whole Gospel of John, 21 chapters, one self-contained file |
| `OFL.txt` | the font licence (see below) |
| `.nojekyll` | tells GitHub Pages to serve the file as-is |

Nothing else is needed. The font and the entire text are inside `index.html`,
so it also works offline — from a USB stick, or opened straight from a phone's
Downloads folder.

## Using it

Three modes, chosen at the top of the page:

- **Read** — a continuous vertical column, one chapter at a time.
- **Check** — verse by verse, with the Cyrillic source above each one.
- **Gaps** — everything still unconverted, ordered by how often it occurs.

Tap any amber word to enter the correct bichig. The correction applies to
**every** occurrence in the book at once, and the percentage at the top moves
as you work. Corrections are stored in the browser on that device only.
**Export corrections** copies them out as a table; nothing is uploaded
anywhere.

All of John comes down to 1,094 items — 629 word endings and 465 words. The
ten most common endings alone take the text from 62% to about 73%.

## What the colours mean

- **black** — the whole word was found in the dictionary
- **teal** — the ending was inferred from dictionary evidence, please confirm
- **amber** — still Cyrillic; needs a person
- **green** — your correction

## Credits and licences

The Mongolian Cyrillic source text is © the Mongolian Bible translation team
and is used with their permission. **The bichig rendering is machine-derived
and carries no approval from them.**

The typeface is Noto Sans Mongolian (Mongolian block subset), licensed under
the SIL Open Font License 1.1 — see `OFL.txt`. It is embedded in the page.

Word conversion uses the dictionary from `written-mongol-keyboard` (MIT).
It is a general Mongolian dictionary, not a Bible glossary, which is one
reason proper names come through poorly.
