# Faith's Checkbook

![Source License](https://img.shields.io/badge/original%20text-Public%20Domain-blue)
![Repo License](https://img.shields.io/badge/repository-CC0--1.0-lightgrey)

A clean, searchable Markdown edition of *Faith's Checkbook* (originally published as *The Cheque Book of the Bank of Faith*, 1888), the classic daily devotional by nineteenth-century British preacher Charles Haddon Spurgeon (1834–1892), widely known as the "Prince of Preachers." Built around Spurgeon's central image of God's biblical promises as checks drawn upon heaven's bank to be endorsed by faith and presented in prayer, this repository offers Spurgeon's original preface, a Scripture verse index, and 366 daily meditations (including February 29 for leap years)—each pairing a Bible promise with a concise faith-centered reflection (~225–280 words)—formatted in UTF-8 Markdown with Hugo-compatible YAML front matter for modern reading, reflection, study, and digital publishing.

> “A promise from God may very instructively be compared to a check payable to order. It is given to the believer with the view of bestowing upon him some good thing.”  
> — Charles H. Spurgeon, *Preface*

## Metadata

| Field | Details |
| :--- | :--- |
| **Original Author** | Charles Haddon Spurgeon (1834–1892) |
| **Composition Date** | 1888 |
| **Original Language** | English |
| **Edition / Translator** | First published as *The Cheque Book of the Bank of Faith* (1888; commonly titled *Faith's Checkbook* in American editions; Markdown digital edition) |
| **Repository Type** | Primary Text |

## File Structure

The devotional is organized chronologically by calendar month at the repository root (`381` Markdown content files excluding `README.md`: `13` `_index.md` files—root plus 12 months—`preface.md`, `verses.md`, and `366` daily reading files including leap day `february-29.md`):

```text
.
├── .gitattributes
├── CITATION.cff
├── LICENSE
├── README.md
├── _index.md
├── preface.md                   # Spurgeon's original Preface
├── verses.md                    # Scripture index linking all 366 daily promises
├── january/                     # 31 daily entries + _index.md
│   ├── _index.md
│   ├── january-1.md
│   └── ... (january-31.md)
├── february/                    # 29 daily entries (includes leap day) + _index.md
│   ├── _index.md
│   ├── february-1.md
│   └── ... (february-29.md)
├── ...                          # march/ through november/
└── december/                    # 31 daily entries + _index.md
    ├── _index.md
    ├── december-1.md
    └── ... (december-31.md)
```

## Original Sources

* **Primary Source Edition:** Charles H. Spurgeon, *The Cheque Book of the Bank of Faith: Being Precious Promises Arranged for Daily Use, with Brief Experimental Comments* (London: Passmore & Alabaster, 1888); early authorized American editions were issued by A. C. Armstrong & Son (New York, 1888–1889) and later the American Tract Society (New York, 1893), widely known in the United States as *Faith's Checkbook*.
* **Digital Facsimile / Upstream Corpus:** [Christian Classics Ethereal Library (CCEL) — *Faith's Checkbook*](https://www.ccel.org/ccel/spurgeon/checkbook.html).

## Editorial & Transcription Methodology

* **Digitization Method:** Derived from the public-domain CCEL electronic edition of *Faith's Checkbook* and formatted into structured UTF-8 Markdown with Hugo-compatible YAML front matter.
* **Spelling & Punctuation:** Reflects the predominantly American English orthography of the CCEL digital text (e.g., *check*, *checkbook*, *honor*, *favor*, *labor*, *judgment*, *fullness*, *center*, *endeavor*, *neighbor*, *today*, *tomorrow*), while retaining *Saviour* and *for ever* alongside KJV archaic forms in quoted Scripture (*thee*, *thou*, *hath*, *shalt*). Punctuation uses straight ASCII quotation marks (`"` / `'`), ASCII double hyphens (`--`, across `69` daily files and `preface.md`) for prose dashes, the HTML entity `&mdash;` on every opening Scripture attribution line (`366` occurrences), and Unicode em-dashes (`—`) in `verses.md` and YAML `title` values.
* **Pagination & Line Numbers:** Original print page numbers and line numbers are not retained; readings are indexed by calendar month and day (`<month>/<month>-<day>.md`, January 1 through December 31 including February 29), supplemented by the biblical index in [`verses.md`](./verses.md).
* **Omissions & Alterations:** Preserves Spurgeon's [`preface.md`](./preface.md), all `366` daily meditations (~224–280 words each, averaging ~251 words, including all `5` inset poetic/hymn stanzas formatted as blockquotes), and a canonical Scripture index ([`verses.md`](./verses.md)) without abridgment, adding Hugo YAML front matter, standardized daily headings, and italicized opening Scripture verses.

## Encoding & Structural Conventions

* **Format:** UTF-8 Markdown (CommonMark / GFM) with Unix (`LF`) line endings and Hugo-compatible YAML front matter (`title`, `linkTitle`, `description`, `weight`, plus `toc` on `preface.md` and `verses.md`, and `meta`, `author`, `year`, `cascade`, `group`, and `listStyle` on `_index.md` files).
* **Reference System:**
  * Twelve lowercase month directories (`january/`–`december/`), each containing `_index.md` (`weight: 1`–`12`) and daily files `<month>-<day>.md` (`weight: 1`–`29`/`30`/`31`) spanning all `366` calendar days including `february/february-29.md`.
  * Each daily file opens with `# <Month> <Day> - <Title>`, followed by the italicized Scripture promise and attribution (`*"<Verse text>"* &mdash; <Reference>`), then Spurgeon's meditation prose.
  * [`verses.md`](./verses.md) lists all `66` canonical books of the Bible as level-2 (`##`) headings and links to all `366` daily entries via relative paths (`../<month>/<month>-<day>/`), with `16` book headings empty where no daily promise is drawn from that book.
* **Annotations & Apparatus:**
  * `> ...` blockquotes with two-space hard line breaks frame the `5` inset poetic/hymn stanzas (`january/january-23.md`, `february/february-29.md`, `april/april-20.md`, `july/july-2.md`, `november/november-17.md`).
  * `*...*` italics frame the opening Scripture promise in all `366` daily files (and book titles in `_index.md`).
  * `&mdash;` HTML entities separate each opening Scripture quotation from its biblical reference (`366` occurrences), while `--` double hyphens serve as prose dashes.
  * Relative Markdown hyperlinks appear exclusively in [`verses.md`](./verses.md) (`366` links).
  * No Markdown footnotes (`[^1]`), editorial square brackets (`[...]`), bold text (`**...**`), raw HTML tags, or inline page comments are used.

## Citation

If you use this repository in research or another project, please cite both the repository and the underlying source edition:

```text
LyteWord. (2026). Faith's Checkbook (Digital Edition). GitHub.
https://github.com/lyteword/chspurgeon-fcb
```

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Licensing & Public Domain Status

* **Original Text:** The underlying historical work (*The Cheque Book of the Bank of Faith* / *Faith's Checkbook*, 1888, by Charles H. Spurgeon, d. 1892) is in the **Public Domain** worldwide (published prior to 1931 in the United States and author deceased more than 70 years ago under life+70 copyright terms).
* **Repository Contributions:** All formatting, markup, metadata, and editorial work created by LyteWord are dedicated to the public domain under **CC0 1.0 Universal** (see [`LICENSE`](./LICENSE)).

## Contributing & Errata

Spot a typo, OCR artifact, or broken link?
* Open an **Issue** with the file path, line number (or section heading), the incorrect text, and a screenshot or link to the corresponding page in the original source.
