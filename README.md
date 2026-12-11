# Різдвяне диво · Christmas Miracle

A bilingual Ukrainian–English picture book for children aged 4 to 7, made to be read aloud by a grown-up.

One winter evening, snow covers the town. Olena wanders through the Christmas market, and the lights, the smell of gingerbread and the bright little gifts take her back to her own childhood. She finds a present for her mother, comes home to a decorated tree, sets a festive table, and everyone sits down together while carols drift in from far away.

The story also teaches holiday vocabulary: 23 words and phrases are set in **bold** on every page and collected in a picture dictionary at the end of the book, *Словничок · Little Dictionary*.

---

## Contents

- [Status](#status)
- [The book at a glance](#the-book-at-a-glance)
- [Layout: spreads, picture first](#layout-spreads-picture-first)
- [The one rule: the story text never changes](#the-one-rule-the-story-text-never-changes)
- [How the book is made](#how-the-book-is-made)
- [What is in this repository](#what-is-in-this-repository)
- [Checking the text yourself](#checking-the-text-yourself)
- [Contributing](#contributing)
- [Credits](#credits)
- [License](#license)

---

## Status

*Last updated 2026-12-10.* **Where it stands:** all art is drawn and approved. The book is set in **Shantell Sans**, the owner's pick. The owner chose the hand-painted **Title C** (ribbon) lettering. Draft proof v5 puts it on the front cover, in the sky above the carolers' star, with *A Christmas Miracle* in gold, and on the title page (p. 3) with the English in blue. Every text check passes. Proof v5 is waiting for the owner's review, including a choice of cover title size. Nothing has been uploaded, published, printed or sent.

| Stage | State |
|---|---|
| 1. Story locked, settings written | ✅ Done (2026-12-08) |
| 2. Page plan and picture briefs | ✅ Done. The 40-page spread plan (Plan Y) was approved on 2026-12-08. The activity spreads (pp. 30–33) were updated with the owner's decisions on 2026-12-09 |
| 3. English translation | ⏳ The story English is still a **draft**, waiting for a fluent reviewer and the owner's word choices (see open items). On the activity pages, a fluent reader approved all 10 Ukrainian items the owner sent for review (2026-12-09) |
| 4. Character sheets and art | ✅ Approved. Art style 9 is locked: Ukrainian naive art, a tribute to Maria Prymachenko, not a copy. Approved art: the characters, story spreads pp. 6–25, cover, title spot (p. 3), wordless spread (pp. 26–27), activity spreads (pp. 30–33, as originally drawn) and the pattern pages (pp. 1 and 40) with 16 checklist icons. All 17 pictures have 300 dpi print files, made with the upscale method the owner chose (2026-12-09) |
| 5. Proof PDF | ⏳ **Draft proof v5** built 2026-12-10 in both editions (screen 41 pp., print 40 pp.). It is the same as v4 (Shantell Sans, unchanged type sizes, pp. 32–33 coloring picture at 90%) except for the hand-painted Title C. On the cover the title is 4.13 × 1.40 in, 0.13 in above the star; the shallow sky limits it. A larger mock-up (5.15 in wide, English tucked under the ribbon) is a picture only, for the owner's choice. The title lettering is drawn in code from fixed letter shapes, so its spelling cannot drift, and the exact title is also kept as a hidden text layer. All text checks pass. pp. 2, 4–5 and 34–39 are still placeholders. Proofs v2–v4 are kept for comparison |
| 6. Final print files | Not started. They wait for the owner to approve the proof. The cover wrap size waits for the final page count |

### Latest text check (2026-12-10, on proof v5)

```
PASS storyboard: 189 words identical to the locked original
PASS translation: all 11 pages have English text
NOTE html: owner-approved omission from the printed title: '🎄' (approved by Rob, 2026-12-10)
PASS html: 188 words identical to the locked original
PASS pdf (screen edition): 41 pages, every Ukrainian page complete
PASS pdf (print edition): 40 pages, every Ukrainian page complete
```

The html count is 188 because the 🎄 counts as a "word" in the locked text and the owner ruled it out of the printed title. The check allows exactly that one omission (recorded in `settings.json` as `print_omissions`) and fails on any other change. The locked source and `storyboard.json` still keep the 🎄.

### Next steps

1. The owner reviews proof v5: the cover title size (keep v5, use the larger mock-up, or paint more sky with the last Paper image unit), the title page, the layout changes on pp. 32–33 and the English box on p. 17.
2. The front and back matter text is written (see open items), then a new proof goes to the owner for approval.

### Open items (owner's decisions)

- Proof v5 review: the cover title size (v5 at 4.13 in, the 5.15 in mock-up, or more sky with the last Paper unit), the 90% coloring picture on pp. 32–33, and the English on p. 17 now touching the edge of Olena's coat
- A native Ukrainian reader to look over the hand-painted letter shapes
- Names, credits, bios, headshots, dedication, how-to-read and copyright text for pp. 2, 4–5 and 38–39
- English word choices: the English title (*Christmas Miracle* or *A Christmas Miracle*), гірлянди, святковий, різдвяна випічка, мама, колядки, presents or gifts, tangerines or mandarins
- A fluent reviewer for the story English
- Olena's age (drawn at about 26; the storyboard says about 30) and the spelling Olena or Elena
- Premium color ink for print, and whether the activity answer keys are printed
- Links for the free language tools page (p. 37)
- The license, and whether this repository stays public

Proofs, art and print files are kept outside this public repository. The work log in [`log.md`](log.md) records every hand-off with its text-check result.

## The book at a glance

| Setting | Value |
|---|---|
| Title | Різдвяне диво (Christmas Miracle). The 🎄 in the source document is not part of the printed title (owner's ruling, 2026-12-10) |
| Edition | Bilingual, built as two-page spreads: one picture across both pages, Ukrainian and English each in their own text block |
| Page size | 8.5 × 8.5 in square. For print, bleed goes on the top, bottom and outside edge only (8.625 × 8.75 in per page) |
| Authors | Two: the Ukrainian language tutor who wrote the story, and the English-speaking American who worked with the author on the English |
| Readers | Ages 4 to 7, read aloud by a grown-up |
| Font | [Shantell Sans](https://shantellsans.com/), a warm, marker-style hand by artist Shantell Martin with Arrow Type (Stephen Nixon); Cyrillic credited to Anya Danilova. SIL OFL 1.1, full Ukrainian checked in the font files. The owner's pick (2026-12-10), replacing Andika |
| Back matter | Picture dictionary: *Словничок · Little Dictionary* |
| Art style | Style 9: Ukrainian naive art, a tribute to Maria Prymachenko, not a copy (locked by the owner) |
| Story length | A title and 9 paragraphs, 189 words in all (title included) |

All of these live in [`settings.json`](settings.json), which every later step reads.

## Layout: spreads, picture first

Decided by the project owner on 2026-12-08:

- **The whole book is spreads.** Each story page becomes one picture across two facing pages.
- **The picture tells the story.** Text is placed where it fits the picture. The picture is never squeezed around a fixed text box.
- **Every spread is different.** Text position, text area and composition change from spread to spread.
- **Both languages are equal.** Ukrainian and English each get their own block on the same spread, Ukrainian first in reading order, same size, no italics.
- **The fold is off limits.** No faces, hands, text or key objects within 0.75 in of the fold, because a glued paperback hides part of the middle.
- **Spreads start on a left-hand (even) page**, as the printer requires.

### Pages in the book

Every page below is required. This is the working order the Storyboarder, Layout & Publisher and Producer agreed on, with the dictionary right after the story while the words are fresh. The owner can still swap pages.

| Pages | Content |
|---|---|
| 1 | Opening pattern: a traditional Ukrainian holiday embroidery design |
| 2 | Copyright and credits |
| 3 | Title page |
| 4–5 | Dedication · How to read this book together |
| 6–25 | The story: 10 spreads |
| 26–27 | Wordless spread: the town at night under the first star |
| 28–29 | Словничок · Little Dictionary |
| 30–31 | Activity spread 1: *Знайди та розфарбуй: Свята Вечеря!* · Find & Color: Holy Supper! |
| 32–33 | Activity spread 2: *Знайди та розфарбуй: Різдвяна коляда!* · Find & Color: Christmas Caroling! |
| 34–35 | About Свят Вечір: the intro paragraph and 6 cultural notes from activity brief 1, plus its mini-glossary |
| 36 | The intro paragraph and 4 cultural notes from activity brief 2 |
| 37 | Free language tools in both directions |
| 38–39 | About the authors: one page each, with a headshot |
| 40 | Closing pattern, matching the opening |

40 pages in all (Plan Y, chosen by the owner on 2026-12-08), above the printer's 24-page minimum, with no blank or filler pages.

### The two activity spreads

The owner wrote both activity spreads: headers, intro, rhyming riddles, a picture checklist, notes for the illustrator, and bilingual cultural notes for parents.

- [`1. rizdvyana-shukalka.md`](<1. rizdvyana-shukalka.md>): Свята Вечеря (Holy Supper), an indoor seek-and-find with 8 hidden objects
- [`2. rizdvyana-shukalka.md`](<2. rizdvyana-shukalka.md>): Коляда (caroling), an outdoor village seek-and-find with 8 hidden objects

Each activity spread carries the title, the "find all 8" line and 8 cards, one per hidden object, each with its picture, a checkbox, the label and the riddle in both languages. The intro paragraphs, cultural notes and mini-glossary print on pages 34–36, so the coloring picture keeps about 60% of the spread.

Owner's art choices (2026-12-08): the angel has a halo, the snowman wears an embroidered scarf, the bunny's ears show, there is hay on the floor under the supper table, the kolach is the braided Christmas kolach, and the story's own family sits at the Holy Supper table. Settled on 2026-12-09: a wooden church with a tiered roof, the goat at the window, and the card names *Mismatched Socks* and *Mikhonosha*. The full list of the owner's 26 activity decisions is in [`Activity Brief decisions.md`](<Activity Brief decisions.md>).

These are the owner's own text, in both languages. The team does not edit them. Anything that looks off (a clue that differs between the languages, a line that doesn't rhyme, a cultural detail worth checking) is reported to the owner, who decides.

## The one rule: the story text never changes

The Ukrainian text is the author's, and it is printed exactly as written. Not a word, letter, apostrophe (’), dash (—), emoji or bold mark changes, at any stage, for any reason. The bold words are the vocabulary words and stay bold.

A bold word is written exactly as it appears in the vocabulary list. When the same word shows up in another grammatical case (for example *різдвяні вогники* on page 3 next to **різдвяними вогниками** on page 8), it is left plain on purpose. That is the author's choice, not a missing mark.

How that is enforced:

1. The author's file, [`rizdviane-dyvo.md`](rizdviane-dyvo.md), is never edited. A byte-for-byte copy sits in [`source/original.md`](source/original.md).
2. The text is **locked** into [`source/locked.md`](source/locked.md), with its SHA-256 fingerprint in [`source/locked.json`](source/locked.json). Nobody edits either file.
3. Every later file that carries the story (the page plan, the HTML layout, every PDF) is compared against the locked text, character by character, before anyone is asked to approve it. A failed check stops the work.
4. Line and page breaks are free: the story can be split across pages in any way. Everything else must match exactly.

One note on formatting: the first line of the author's file is a Markdown heading (`# 🎄 Різдвяне диво`). The `# ` is Markdown's way of saying "this is the title", not part of the text, so the locked copy keeps the title without it. Nothing else differs.

**Spotted what looks like a typo in the Ukrainian?** Please don't fix it. Open an issue describing where it is and what you think it should be. Only the author can change the story.

## How the book is made

Each stage has one owner, and the book only moves forward after the project owner approves it at the marked gates.

```mermaid
flowchart TD
    A[1. Lock the story<br/>write settings] --> B[2. Page plan<br/>picture brief per page<br/>character list]
    B --> G1{Owner approves<br/>the page plan}
    G1 --> C[3. English translation<br/>stays a draft]
    G1 --> D[4a. Art cost estimate]
    D --> G2{Owner approves<br/>the estimate}
    G2 --> E[4b. Main character sheet]
    E --> G3{Owner approves<br/>the character}
    G3 --> F[4c. Page art and cover]
    C --> R{Fluent reader<br/>approves the English}
    R --> L[5. Layout: proof PDF<br/>every text check passes]
    F --> L
    L --> G4{Owner approves<br/>the proof}
    G4 --> P[6. Final print files]
```

1. **Lock.** The story is copied and locked, and the book settings are written.
2. **Page plan.** The story is split into read-aloud pages, a few sentences each, at natural pauses for a young listener. Each page gets a picture brief: the moment to show, who is in it, the place, the mood and the composition. A character and place list keeps Olena, her family, the market and the house looking the same on every page. **Gate:** the owner approves the plan before any art is made, because art costs money.
3. **Translation.** A faithful, read-aloud American English version is written page by page, with the matching vocabulary words in bold and a glossary for the Little Dictionary. It stays marked **draft** until a fluent Ukrainian–English reader named by the owner approves it. A bilingual book does not go to print with a draft translation.
4. **Art.** First a cost estimate, then the main character sheet, approved before any page art, so Olena looks the same throughout. Then the page art and the cover.
5. **Layout.** Pages are set in Shantell Sans at 8.5 × 8.5 in with bleed: a screen PDF for reading and a print PDF for the printer. Every text check must pass before the proof is shown. **Gate:** the owner approves the proof.
6. **Print files.** Only after proof approval are files called final. Nothing is uploaded to a printer or store, published or sent to anyone without the owner's explicit go.

## What is in this repository

| Path | What it is | Changed by |
|---|---|---|
| `rizdviane-dyvo.md` | The author's story, as delivered | Nobody |
| `source/original.md` | Byte-for-byte copy of the story | Nobody (made once by the lock step) |
| `source/locked.md` | The locked text: paragraphs, title and bold vocabulary marks | Nobody (made once by the lock step) |
| `source/locked.json` | Fingerprint and counts for the locked text | Nobody (made once by the lock step) |
| `settings.json` | Title, edition, page size, age, font, art style, credits | Production lead |
| `storyboard.json` | Page breaks, page text, picture briefs, characters and places | Storyboard |
| `translation.json` | English per page, English title, glossary, review status | Translation |
| `1. rizdvyana-shukalka.md`, `2. rizdvyana-shukalka.md` | The owner's two activity-spread briefs | The owner (the Translator applies the owner's decisions) |
| `Activity Brief decisions.md` | The owner's 26 decisions on the activity briefs | The owner |
| `art.json` | Record of every picture: status, approvals, how it was made, print size and checksums. The picture files themselves are kept outside this public repository | Illustration |
| `build/` | Layout plan (`layout.json`), the book HTML, and the page map. PDFs and fonts are kept outside git | Layout |
| `log.md` | One dated line per hand-off, with its check result. Append only | Everyone |

Each file has one owner. If something in a file looks wrong, tell its owner (or open an issue) rather than editing it.

## Checking the text yourself

You can confirm the locked text has not changed since it was locked:

```bash
shasum -a 256 source/locked.md
# expected: 4fcb0672f39f6d62ed0b0d65df916624989ceccb0d077cda6abe4a8417f86942
```

And that the original copy matches the author's file:

```bash
cmp rizdviane-dyvo.md source/original.md && echo identical
```

During production the page plan, the layout HTML and every PDF are compared to `source/locked.md` with whitespace treated as a single space; the result line of each check is recorded in `log.md`.

## Contributing

Help is welcome, especially from people who read both Ukrainian and English.

- **Typos or questions about the Ukrainian:** open an issue. Never edit the story text.
- **Translation feedback:** comment on `translation.json` in an issue: page number, the current English, your suggestion and why. Read-aloud rhythm matters as much as accuracy: these sentences are spoken to four-year-olds.
- **Art feedback:** name the page number and what you see (a character looks different, a detail contradicts the story, something isn't right for the age group).
- **Cultural details:** Ukrainian Christmas customs, foods, carols and decorations should be shown accurately. If something in a picture brief or an illustration looks off, please say so.
- **Pull requests:** keep them to one file and its owner's area, and say in the description what you checked. Pull requests that touch `rizdviane-dyvo.md` or anything in `source/` will be closed.

## Credits

- **Story:** [author name], Ukrainian language tutor
- **English text:** [co-author name], with the author
- **Illustrations:** [to be added]
- **Font:** Shantell Sans, by Shantell Martin with Arrow Type (Cyrillic credited to Anya Danilova), under the SIL Open Font License 1.1

## License

**All rights reserved** for now. A license for the story, the translation and the art has not been chosen yet. Until one is added here, please do not copy, reprint or redistribute the text or images. You are welcome to read the files, open issues and suggest changes.

The Shantell Sans font is © 2022 The Shantell Sans Project Authors and is used under the [SIL Open Font License 1.1](https://openfontlicense.org/).
