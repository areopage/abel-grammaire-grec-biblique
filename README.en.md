# Abel, *Grammaire du grec biblique* (1927)

[Français](README.md) · **English**

A digital transcription of Félix-Marie Abel's grammar of Biblical Greek, in French: *Grammaire du grec biblique, suivie d'un choix de papyrus*, 2nd edition, Paris, J. Gabalda et Fils, 1927 ("Études bibliques" series).

### [Read the grammar](SOMMAIRE.md)

You can read it here, paragraph by paragraph, or download [`abel.html`](abel.html), the whole book on a single page, to open in a browser.

## The book

Félix-Marie Abel (1878-1953), a Dominican, taught at the École biblique in Jerusalem. His grammar describes the language of the Septuagint and the New Testament, comparing it with classical Greek and the papyri. It covers phonetics, morphology and syntax in 83 numbered paragraphs.

## Contents

| | |
|---|---|
| Text | foreword, abbreviations, introduction, the 83 paragraphs and the 20 papyri of the appendix: 4,168 text units |
| Tables and notes | 88 tables and 215 footnotes |
| Pages | page numbers of the printed edition, to be cited as they stand: [p. 36] |
| Cross-references | references from one paragraph to another are links |
| Biblical references | 7,388 found in the text and 6,025 taken from the printed index |

The data is in the `data/` folder, as TSV tables (UTF-8 text, tab-separated columns). They are described in [FORMAT.md](docs/FORMAT.md#english).

## Faithfulness to the printed text

The transcription was made from page images by a language model (Gemini). A program then assembled the pages, notes and cross-references, and checked the sequence of paragraphs and letters.

- **Abel's misprints are kept**, such as ποτάμῳ for ποταμῷ (§ 29 c) or ἴδου for ἰδού (§ 55 c). The printed book has many of them, mostly in the accents. The transcription may occasionally have corrected one without marking it.
- **The index served as a check.** 89.7% of the references in the printed index are found in the text unit it gives, and 3% in the same paragraph under another letter. The remaining differences come sometimes from the index, sometimes from the transcription.
- **The book has not been proofread in full.** Errors remain, mostly in Greek breathings and accents. Before quoting a passage, check it against the printed edition.

Not reproduced: the printed summary, replaced by a [table of contents](SOMMAIRE.md), and the text of the indexes. A few illegible or uncertain words are marked [illisible] or [?].

## Reporting an error

Open the **Issues** tab, then **New issue**: give the paragraph, the word and the correction. A picture of the printed page helps a lot. You may write in English or French.

## Rights and citation

The book has been in the public domain in France since 1 January 2024 (the author died in 1953). The division into units, the links, the index and the tables are licensed under [Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0): you may reuse them freely, provided that you credit the source.

> F.-M. Abel, *Grammaire du grec biblique, suivie d'un choix de papyrus*, 2nd ed., Paris, Gabalda, 1927. Digital transcription: Bible Parser, 2026.

The book can also be read in the [Bible Parser](https://www.bibleparser.net/) software.
