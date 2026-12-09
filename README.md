# Tiesti Lexikon data

Open data behind [Tiesti Lexikon](https://tiesti-lexikon.pages.dev), an Ancient Greek dictionary
for readers of Homer, Plato and Aristotle.

This release contains only the parts of the data that are considered stable.
Japanese and Chinese definitions, conjugation/declension tables, principal parts,
example sentences and study/drill data are still being revised and will be published later.

## Contents

`tiesti-lexikon-data.sqlite` (SQLite 3, distributed as `.sqlite.gz`)

| Table | Rows | Description |
|---|---|---|
| `entries` | 116,497 | Every LSJ entry: Perseus id, Beta Code key, Unicode headword, homonym number, search-folded form (`norm`), Latin transliteration, letter section, entry type, and the full entry rendered as HTML. |
| `frequency` | 20,912 | Lemma frequencies in Homer, Plato and Aristotle (GLAUx): raw counts, per-million rates, their mean (`score`) and `rank` (1 = most frequent). |
| `forms` | 109,526 | Every attested inflected form linked to its LSJ entry, with its count in the three authors. |
| `form_tags` | 122,007 | Morphological analyses of each (form, entry) pair as annotated in GLAUx: 9-position AGDT postag (e.g. `v3saia---`) and count. |
| `meta` | | Source, licence and attribution strings. |

`entry_id` in the other tables refers to `entries.id`.

### Notes

- `norm` is lowercase Greek with diacritics removed and final sigma folded to σ.
- Lemma–entry matching between GLAUx and LSJ is automatic; a small number of lemmas are matched loosely or not at all.
- Homer is manually annotated in GLAUx (Perseus treebank); Plato and Aristotle are automatically annotated, so their tags contain occasional errors.

## Sources

- **LSJ**: Henry George Liddell, Robert Scott, *A Greek-English Lexicon*, revised and augmented throughout by Sir Henry Stuart Jones with the assistance of Roderick McKenzie (Oxford: Clarendon Press, 1940). Machine-readable text: Perseus Digital Library, Tufts University, <https://github.com/PerseusDL/lexica>. CC BY-SA 4.0.
- **GLAUx**: Alek Keersmaekers et al., The GLAUx corpus, <https://github.com/alekkeersmaekers/glaux>. Only texts licensed CC BY-SA were used: Homer (200,673 words), Plato (570,320), Aristotle (971,180).

### Changes made

- The LSJ TEI XML was converted to HTML; headwords were converted from Beta Code to Unicode, and transliterations and search keys were added.
- GLAUx lemmas were mapped to LSJ entries, and counts and morphological tags were aggregated per entry and per form.

## Licence

CC BY-SA 4.0, see [LICENSE](LICENSE). If you reuse this data, please credit
"Tiesti Lexikon" together with the original sources above, and share adaptations under the same licence.

---

## 日本語

古典ギリシア語辞典 Tiesti Lexikon のデータのうち、内容が確定した部分（LSJ 全項目、ホメロス・プラトン・アリストテレスにおける語の頻度、変化形とその文法解析）を CC BY-SA 4.0 で公開しています。日本語・中国語の訳語、活用表、例文などは改訂中のため、確定後に追加します。
