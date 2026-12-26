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
| `frequency` | 20,825 | Lemma frequencies in Homer, Plato and Aristotle (GLAUx): raw counts, per-million rates, their mean (`score`) and `rank` (1 = most frequent; equal scores in entry order). |
| `forms` | 108,666 | Every attested inflected form linked to its LSJ entry, with its count in the three authors. |
| `form_tags` | 120,884 | Morphological analyses of each (form, entry) pair as annotated in GLAUx: 9-position AGDT postag (e.g. `v3saia---`) and count. |
| `meta` | | Source, licence and attribution strings. |

`entry_id` in the other tables refers to `entries.id`.

### Notes

- `norm` is lowercase Greek with diacritics removed and final sigma folded to σ.
- Lemma–entry matching between GLAUx and LSJ is automatic; a small number of lemmas are matched loosely or not at all.
- Homer is manually annotated in GLAUx (Perseus treebank), as are Plato's *Euthyphro* (Perseus treebank), *Crito* and *Clitophon* (Pedalion Trees). The rest of Plato and Aristotle is automatically annotated, so the tags contain occasional errors.
- Plato's *Apology* and Aristotle's *Politics* 1252a–1274b (books 1–2) are not counted; see the correction below.

## Correction (December 2026)

The first release (9 December 2026) said that it used only CC BY-SA material. That was wrong: its counts and
tags for Plato's *Apology* and Aristotle's *Politics* 1252a–1274b came from Vanessa Gorman's
[Ancient Greek Prose Dependency Treebanks](https://github.com/vgorman1/Greek-Dependency-Trees), which are
licensed CC BY-NC-SA 4.0 and were not credited. This release leaves those sentences out (about 1.5% of the
words) and replaces the first one. If you downloaded the first release, please use this one instead.
The `entries` table is unchanged.

## Sources

- **LSJ**: Henry George Liddell, Robert Scott, *A Greek-English Lexicon*, revised and augmented throughout by Sir Henry Stuart Jones with the assistance of Roderick McKenzie (Oxford: Clarendon Press, 1940). Machine-readable text: Perseus Digital Library, Tufts University, <https://github.com/PerseusDL/lexica>. CC BY-SA 4.0.
- **GLAUx**: Alek Keersmaekers et al., The GLAUx corpus, <https://github.com/alekkeersmaekers/glaux>. Only texts and annotation licensed CC BY-SA were used: Homer (200,673 words), Plato (561,412), Aristotle (954,412).
- **Manual annotation in GLAUx**: [Ancient Greek Dependency Treebank](https://github.com/PerseusDL/treebank_data) (Perseus), CC BY-SA 3.0; [Pedalion Trees](https://github.com/perseids-publications/pedalion-trees) (T. Van Hal, A. Keersmaekers et al.), CC BY-SA 4.0.

### Changes made

- The LSJ TEI XML was converted to HTML; headwords were converted from Beta Code to Unicode, and transliterations and search keys were added.
- Sentences with CC BY-NC-SA annotation were left out.
- GLAUx lemmas were mapped to LSJ entries, and counts and morphological tags were aggregated per entry and per form.

## Licence

CC BY-SA 4.0, see [LICENSE](LICENSE). If you reuse this data, please credit
"Tiesti Lexikon" together with the original sources above, and share adaptations under the same licence.

---

## 日本語

古典ギリシア語辞典 Tiesti Lexikon のデータのうち、内容が確定した部分（LSJ 全項目、ホメロス・プラトン・アリストテレスにおける語の頻度、変化形とその文法解析）を CC BY-SA 4.0 で公開しています。日本語・中国語の訳語、活用表、例文などは改訂中のため、確定後に追加します。

**訂正（2026年12月）**：初版（2026年12月9日）は CC BY-SA の資料のみを使用していると記載していましたが、誤りでした。プラトン『ソクラテスの弁明』とアリストテレス『政治学』1252a–1274b の集計に、CC BY-NC-SA 4.0 の Vanessa Gorman 氏の注釈データが含まれていました。本版ではこの部分（全体の約 1.5%）を除いています。初版をダウンロードされた方は、本版に差し替えてください。
