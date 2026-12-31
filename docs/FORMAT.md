# Format des tableaux

[English](#english)

Tableaux TSV : texte UTF-8, une ligne par enregistrement, colonnes séparées par des tabulations, noms des colonnes sur la première ligne, aucun guillemet de protection.

**Identifiants des alinéas.** `s44-w.3` : § 44, lettre *w*, troisième alinéa ; `s9-c-R` : remarque du § 9 *c* ; `int.12` : introduction ; `pap7.2` : papyrus 7. Dans `texte/` et `abel.html`, ces identifiants servent d'adresse : `texte/44.md#s44-w`.

| Fichier | Colonnes |
|---|---|
| `sections.tsv` | `id`, `part` (partie de l'ouvrage), `chapter`, `title`, `first_page`, `last_page` |
| `paragraphs.tsv` | `id`, `section`, `letter`, `remark` (1 : remarque), `pages`, `text` (texte seul, sans les notes) |
| `notes.tsv` | `id`, `section`, `paragraph` (alinéa qui porte la note ou la précède ; vide pour un titre), `number`, `text` |
| `bible_references.tsv` | `ref`, `ref_abel`, `printed`, `section`, `letter`, `paragraph`, `source` |

**Pages.** Numéros de l'édition imprimée. Entre crochets, une page dont le numéro n'est pas imprimé. Plusieurs pages sont séparées par `|`.

**Références bibliques.**
- `ref` : numérotation de la Bible Segond (Psaume 78,60) ; `ref_abel` : numérotation d'Abel, qui suit la Vulgate (Psaume 77,60). Codes de livres USFM.
- `printed` : la référence telle qu'elle est imprimée ; « 41 14 » sans nom de livre prolonge la référence précédente.
- `source` : `text` (relevée dans le texte) ou `index` (index des textes bibliques imprimé).
- `ref` est vide quand le verset imprimé ou lu n'existe pas (28 cas) ; `paragraph` est vide quand l'index ne renvoie qu'au paragraphe.
- La page 409 manquait à l'exemplaire numérisé : les renvois de cette page de l'index sont absents.

---

## English

TSV tables: UTF-8 text, one record per line, tab-separated columns, column names on the first line, no quoting.

**Text unit identifiers.** `s44-w.3`: § 44, letter *w*, third unit; `s9-c-R`: remark in § 9 *c*; `int.12`: introduction; `pap7.2`: papyrus 7. In `texte/` and `abel.html` these identifiers are addresses: `texte/44.md#s44-w`.

| File | Columns |
|---|---|
| `sections.tsv` | `id`, `part` (part of the book), `chapter`, `title`, `first_page`, `last_page` |
| `paragraphs.tsv` | `id`, `section`, `letter`, `remark` (1: remark), `pages`, `text` (plain text, without notes) |
| `notes.tsv` | `id`, `section`, `paragraph` (unit that has the note or comes just before it; empty for a heading), `number`, `text` |
| `bible_references.tsv` | `ref`, `ref_abel`, `printed`, `section`, `letter`, `paragraph`, `source` |

**Pages.** Numbers of the printed edition. Square brackets mark a page whose number is not printed. Several pages are separated by `|`.

**Biblical references.**
- `ref`: numbering of the French Segond Bible (Psalm 78:60); `ref_abel`: Abel's numbering, which follows the Vulgate (Psalm 77:60). USFM book codes.
- `printed`: the reference as printed; "41 14" with no book name continues the previous reference.
- `source`: `text` (found in the text) or `index` (printed index of biblical texts).
- `ref` is empty when the verse as printed or read does not exist (28 cases); `paragraph` is empty when the index gives only the paragraph number.
- Page 409 was missing from the scanned copy: the entries on that page of the index are absent.
