# SHEKOR Datasheet

**SHEKOR: Sentence-level Historical Evidence Corpus of Bengali Origins and Records**

A temporal anthropological knowledge graph of Bengali historical writing about Bengal, c. 2500 BCE – 2026, for thematic classification, NER, knowledge-graph and TAKG research.

Full file: `SHEKOR_full.csv` (all 14 columns; UTF-8 with BOM, load with `encoding="utf-8-sig"`), one Bengali sentence per row.
Training file: `SHEKOR_training.csv` (the columns a classifier needs, with a numeric `label`).
Rows: **30,868** · Language: Bengali · Time span: c. 2500 BCE (archaeological context) to 2026 CE
Compiled by: Nafees Al Mahadi, International University of Business Agriculture and Technology (IUBAT), Dhaka (ArcoBengalNAM project) · November 2026

---

## 1. Purpose

The dataset supports the project aim of tracing **how political, cultural, social, economic and religious practice in Bengal changed over time**. Each row is one sentence about Bengal, and each is

- dated to a century, and to a year when the sentence states one;
- placed in an era;
- annotated with typed entities, each linked to a stable KG node;
- labelled with one of five thematic modes.

These make each row a time-stamped fact for TAKG construction (entity, relation, time, source sentence).

### What the corpus is

SHEKOR is a corpus of Bengali historical writing *about* Bengal, not a corpus of texts written in ancient Bengal. Its sentences come from 19th–21st-century scholarship (Banglapedia and the Asiatic Society history, history books, Bengali Wikipedia) and a few 19th-century primary texts. The `century` and `era` of a row give the period the sentence describes, not the date it was written. "Lost practices" are practices that stop being attested in this written record for later periods: the record shows what historians report, not direct evidence from the period itself.

When citing the dataset, describe it as *a temporal anthropological knowledge graph of Bengali historical writing about Bengal*. The time span refers to the periods the sentences describe, not to the age of the texts.

## 2. Sources

| Source | Rows | Publisher / licence |
|---|---:|---|
| Banglapedia, the National Encyclopedia of Bangladesh, and *বাংলাদেশের ইতিহাস ১৭০৪–১৯৭১*, vol. 3 (Asiatic Society of Bangladesh) | 19,108 | Asiatic Society of Bangladesh |
| Books on Bengal history, society, religion and literature (1848–2002) | 2,973 | Respective authors and publishers |
| Bengali Wikipedia | 7,746 | CC BY-SA 4.0 |
| রাজনারায়ণ বসু, *সেকাল আর একাল* (1874); বঙ্কিমচন্দ্র, *সাম্য* (1879); বিদ্যাসাগর, *বাঙ্গালার ইতিহাস* (1848) | 1,027 | Public domain (14 more rows: probably public domain) |

The rows come from 687 sources. Each row's `source_url` links to its book or article.

## 3. Files and columns

**Full file** (`SHEKOR_full.csv`, 14 columns)

| Column | Meaning |
|---|---|
| `Id` | Row number 1 … 30,868 in chronological order; use `abkg_id` to cite a row. |
| `abkg_id` | Stable row ID, `ABKG-00001` … `ABKG-31361` (gaps are rows removed during cleaning). Never reassigned. |
| `text` | The Bengali sentence as printed. Only OCR errors, clear typing errors and the restorations listed in the version history (v1.5) were applied. Every text contains only Bengali letters, Bengali digits and punctuation. |
| `mode` | `Political`, `Cultural`, `Social`, `Economic` or `Religious` (§5) |
| `era` | Ancient (<600) · Early medieval (600–1199) · Medieval (1200–1499) · Early modern (1500–1699) · 18th c. · 19th c. · 20th c. · 21st c. |
| `century` | Start year of the century (`1700` = the 1700s; `-300` = the 300s BCE) |
| `time_basis` | How the date was obtained (§4) |
| `entities` | JSON list of spans: `text`, `type`, `start`, `end` (character offsets), `node` (KG node, not for TIME), `category` for PRACTICE |
| `kg_node_ids` | `|`-joined KG node IDs in the row (`SHEKOR_nodes.csv`) |
| `source`, `author`, `source_url` | Provenance |
| `license` | Source and licence terms of the sentence text (§10) |
| `split` | `train` / `val` / `test`, drawn 60/20/20 inside every mode × era cell: train 18,509 · val 6,176 · test 6,183 |

**Training file** (`SHEKOR_training.csv`, 9 columns): `Id`, `abkg_id`, `text`, `mode`, `label` (0 Political, 1 Cultural, 2 Economic, 3 Social, 4 Religious), `era`, `century`, `source` (for leave-source-out evaluation) and `split`. It has the same 30,868 rows as the full file.

**About the split.** The split is random within each mode × era cell, so sentences of the same book or article appear in train and test, and scores can be higher than on unseen sources. For a stricter evaluation, report leave-source-out results using `source` (as the ArcoBengalNAM benchmark does).

Entity types: LOCATION, PERSON, POLITY, COMMUNITY, ROLE, PRACTICE, ARTIFACT, DEITY, and TIME (date expressions; not KG nodes). PRACTICE spans carry a `category`: Religious, Agricultural, Economic, Social, Governance, Cultural or Event (the project's practice classes).

## 4. Dating method (`time_basis`)

| Value | Rows | Rule |
|---|---:|---|
| `explicit_date` | 5,558 | The sentence states a date: a year (CE, BCE, Bangla San +593, Saka +78), a numbered century or a decade. |
| `named_entity` | 3,695 | The sentence names a datable ruler, dynasty, event or text; its standard date is used. |
| `context` | 19,113 | No date in the sentence; the date of a sentence up to five sentences earlier in the same paragraph or section is used (a named entity only when it is one or two sentences back). |
| `article_topic` | 1,573 | Dated by its article: a year in the article title (e.g. অসহযোগ আন্দোলন (২০২৪)), the Liberation War for titles naming it, or the first dated sentence of a focused article; 9 article periods were set by hand. |
| `section_heading` | 230 | Rows of the বাংলাদেশের ইতিহাস article, dated by their section heading. |
| `publication` | 566 | Present-tense statements (e.g. "আজও …"), dated to the time of writing. |
| `book_topic` | 133 | Sentences of a book devoted to one century (16th-c. Bengal; 17th-c. Rarh) that describe that century's society, dated to the book's century. |

On Bengali Wikipedia, years written with সাল/সন are CE; only বঙ্গাব্দ is converted as Bangla San.

**For TAKG work**, treat `explicit_date` and `named_entity` rows as point-in-time facts. Treat the other bases as century-level interval facts, or leave them out of temporal evaluation: they date the passage, not necessarily the claim.

## 5. Mode labels

| Mode | Covers |
|---|---|
| Political | rulers, dynasties, wars, administration, law, parties, movements, elections, partitions (*governance*) |
| Economic | trade, agriculture and crops, land revenue, coins, industry, banking, labour, peasant movements over rent and land |
| Social | caste, family and marriage, gender, settlement, customs, migration, refugees, disasters |
| Cultural | literature, language, art, music, film, architecture, archaeology, education, memorials |
| Religious | belief, sects, deities, places of worship, Sufis, ritual, communal violence, religion–state policy |

**Label provenance** (kept in the build, not a column). First proposals: 20,807 rows carry the source corpus's label; 220 were re-checked by a language model after a classifier disagreed and kept; 176 were relabelled by a language model after a classifier disagreed; 9,665 were first labelled by a language model reading the sentence (for the rows added in v1.5–v1.6, a TF-IDF classifier gave a first suggestion and the language model accepted or changed it). **Every one of these labels was then checked by the compiler, who confirmed all of them.** Agreement between two annotators is measured on the annotation sample below.

**Label check of corpus rows.** A five-fold cross-validated classifier scored every row, and 46 corpus rows whose label received < 3% probability while another mode received > 85% were removed (`SHEKOR_removed_label_conflicts.csv`).

**Mode by era:**

| Era | Political | Cultural | Social | Economic | Religious | Total |
|---|---:|---:|---:|---:|---:|---:|
| Ancient (<600) | 215 | 171 | 79 | 258 | 76 | 799 |
| Early medieval (600–1199) | 820 | 400 | 109 | 173 | 322 | 1,824 |
| Medieval (1200–1499) | 706 | 303 | 118 | 265 | 344 | 1,736 |
| Early modern (1500–1699) | 684 | 387 | 174 | 468 | 363 | 2,076 |
| 18th c. | 1,469 | 848 | 381 | 1,099 | 230 | 4,027 |
| 19th c. | 1,075 | 2,264 | 1,547 | 1,004 | 905 | 6,795 |
| 20th c. | 4,030 | 2,668 | 1,782 | 2,403 | 834 | 11,717 |
| 21st c. | 689 | 75 | 360 | 342 | 428 | 1,894 |
| **Total** | **9,688** | **7,116** | **4,550** | **6,012** | **3,502** | **30,868** |

**Inter-annotator agreement.** `SHEKOR_annotation_sample_500.csv` has 100 rows per mode, drawn with seed 7; 487 of its rows are in the full file. Two people label it independently, and Cohen's κ is reported by the ArcoBengalNAM notebook. The sheet shows the current label (`mode_current`) next to each sentence.

## 6. Knowledge-graph files (TAKG)

**`SHEKOR_nodes.csv`** (1,214 nodes: 297 PERSON, 279 PRACTICE, 246 LOCATION, 112 ARTIFACT, 98 COMMUNITY, 83 ROLE, 72 POLITY, 27 DEITY): `Id`, `node_id` (stable, `ABKG:E00001` …), `node_type`, `label_bn`, `label_en`, `time_start`, `time_end` (curated span in years, BCE negative; an empty end means still current), `n_sentences` (sentences mentioning the node), `category` (PRACTICE nodes), `same_as` (canonical node of a spelling variant or duplicate; empty for canonical nodes).

**`SHEKOR_edges.csv`** (55,069 edges): `Id`, `subject`, `predicate`, `object`, `time_start`, `time_end`, `evidence_abkg_id` (the `abkg_id` of the supporting sentence, or `curated anchor date`), `evidence_Id` (its row `Id`), `method`.

| Predicate | Edges | Meaning |
|---|---:|---|
| `attested_in` | 52,429 | node → sentence; time = the year written in the sentence, or its century as an interval |
| `first_attested_in` | 1,078 | node → earliest interval of an `explicit_date` or `named_entity` mention |
| `last_attested_in` | 1,078 | node → latest such interval |
| `active_during` | 359 | node → its curated time span |
| `emerged_in` | 89 | practice/polity/community/institution → time the sentence says it was founded, introduced or began |
| `disappeared_in` | 35 | → time the sentence says it ended, fell or was abolished |
| `evolved_into` | 1 | node → node it turned into (কোটা সংস্কার আন্দোলন → গণঅভ্যুত্থান, 2024) |

`emerged_in` and `disappeared_in` came from trigger words (প্রতিষ্ঠা, প্রবর্তন, চালু, উদ্ভব, সূচনা, গঠিত … / বিলুপ্ত, বিলোপ, অবসান, পতন, নিষিদ্ধ, রদ …) next to a tagged entity in a dated sentence. A language model read every candidate and accepted those in which the sentence states the relation and the time fits. `SHEKOR_relation_candidates.csv` lists the 542 candidates whose sentence is in the full file, 125 of them accepted. One of the 102 `evolved_into` candidates was accepted. `first_attested_in` and `last_attested_in` record when an entity appears in the corpus.

## 7. NER file

`SHEKOR_ner_bio.jsonl`: one JSON object per row with `Id`, `abkg_id`, `tokens`, `ner_tags` (BIO), `mode`, `era` and `split`. Tokens are words with the danda and other punctuation split off; every entity span maps to at least one token. Entities are dictionary- and rule-based: 61,245 spans in all; 6,299 rows have no entity span and 7,005 have no KG node (their only spans are TIME expressions).

## 8. Coverage of key events

`SHEKOR_events.csv` (`Id`, `event_id`, `event_en`, `start`, `end`, `region`, `mode`, `period`, `patterns`) lists 285 events from c. 2000 BCE to 2026 CE. `SHEKOR_event_coverage.csv` (`Id`, `event_id`, `event`, `start`, `end`, `period`, `mode`, `n_in_window`, `n_outside_window`, `status`, `example_Ids`) gives, for each event, the sentences matching its pattern and dated inside its century window [century(start) − 100, century(end) + 100]. OK = at least 15 sentences, THIN = 1–14, MISSING = 0.

| Period | OK | THIN | MISSING |
|---|---:|---:|---:|
| Ancient (<600) | 10 | 11 | 0 |
| Early medieval (600–1199) | 14 | 15 | 0 |
| Medieval / Sultanate (1200–1499) | 16 | 9 | 0 |
| Early modern / Mughal (1500–1699) | 17 | 13 | 0 |
| 18th c. | 17 | 12 | 0 |
| 19th c. | 27 | 20 | 1 |
| 20th c. to 1947 | 16 | 17 | 0 |
| 1947–1971 | 19 | 13 | 1 |
| 1972–2026 | 15 | 18 | 4 |
| **All** | **151** | **128** | **6** |

The six missing events are the West Bengal food movement, Marichjhapi, Singur–Nandigram, the 1974 famine, the Holey Artisan attack and Wood's Despatch (whose attesting sentence was one of the removed translations).

## 9. Notes for users

- **Labels.** The compiler checked every label (§5), and agreement between two annotators is measured on the 500-sentence sample.
- **Dating.** 30% of rows are dated from the sentence itself (`explicit_date` or `named_entity`); the others are dated at century level from context, article, section, publication or book topic (§4).
- **Balance across eras.** 73% of rows describe the 18th–20th centuries and 62% come from the Asiatic Society of Bangladesh; era-stratified sampling or per-era results are recommended.
- **Wikipedia rows** are kept exactly as written in the source articles.
- **Entities** come from a reviewed dictionary of about 1,300 terms, and about 80% of rows carry at least one entity span.

## 10. Licence

The annotations and compilation are released under **CC BY-SA 4.0** (see `LICENSE`). The sentence text comes from the sources listed in §2, and each row names its source in `source`, `author`, `source_url` and `license`. Please cite the original source when you reuse a sentence. Rows from Bengali Wikipedia are CC BY-SA 4.0, and reuse must credit "Bengali Wikipedia contributors".

## 11. Citation

> Al Mahadi, N. (2026). *SHEKOR: Sentence-level Historical Evidence Corpus of Bengali Origins and Records* [Data set]. International University of Business Agriculture and Technology (IUBAT), Dhaka. https://github.com/nafeesalmahadi/SHEKOR

Please also cite the underlying sources, in particular Banglapedia (Asiatic Society of Bangladesh, 2012), the 1993 *বাংলাদেশের ইতিহাস ১৭০৪–১৯৭১*, vol. 3, and Bengali Wikipedia.

## Appendix: version history

The dataset was first released as the Ancient Bengal Knowledge Graph Dataset (ABKG). The changes of each release are kept here for reproducibility.

### Version 1.8 (this release)

In version 1.8 the compiler checked the mode label of every sentence. The check confirmed every label, so **no text, label, date, entity or split of a kept row was changed**. The only rows removed are the 277 translations.

| Area | Change |
|---|---|
| **Rows** | **30,868** (v1.7: 31,145). All v1.7 rows are kept except the 277 Bengali translations of Shila Sen (1976). |
| **Mode labels** | Every label of the 30,868 rows was checked by the compiler. How the labels were first proposed is given in §5. Agreement between two annotators is measured on the 500-sentence sample (§5). |
| **`Id`** | Renumbered 1 … 30,868 in the same chronological order. `abkg_id` is unchanged and remains the identifier to cite. |
| **Sentence-linked files** | `SHEKOR_ner_bio.jsonl`, the public release and `SHEKOR_relation_candidates.csv` contain only the v1.8 sentences. In `SHEKOR_edges.csv` the `attested_in` edges and the accepted temporal relations are kept when their sentence is in v1.8, and `first_attested_in` / `last_attested_in` were recomputed with the v1.7 rule. All 1,214 nodes are still mentioned; `n_sentences` was recounted. |
| **Not distributed** | The balanced training file (the ArcoBengalNAM benchmark uses the full file with leave-source-out folds), the Excel copies and the timeline diagram, whose counts were those of v1.7. |
| **Coverage** | 151 events OK, 128 THIN, 6 MISSING (v1.7: 153 / 127 / 5) (§8). |

### Version 1.7 (for reference)

The sentences are unchanged: the same 31,145 rows, `Id`s, `abkg_id`s, texts, modes, eras, centuries, dating bases and splits as v1.6 (the balanced training file is identical). Only the knowledge-graph side grew.

| Area | Change |
|---|---|
| **Entity annotation** | The tagger dictionary grew by about 690 entries, chosen by mining the words of the corpus that no entity covered and reading each candidate in context (persons of every period, dynasties, parties and governing bodies, districts, rivers, archaeological sites, institutions, communities, roles, texts and periodicals, coins and crafts, and practices of all seven categories). Entity spans rose from 47,488 to **62,309**; rows with no entity fell from 9,186 to **6,299**, and rows with no KG node from 10,549 to **7,027**. Where a new longer name contains an older short span, the name wins (e.g. রাজা গণেশ no longer tags গণেশ as the deity; শেখ মুজিবুর রহমান no longer tags শেখ as a community; শালবন বিহার no longer tags বিহার as Bihar). Ambiguous words were left out after review (e.g. হাতিয়া, ভোলা, কার্তিক, অজয়, সুরমা). |
| **`SHEKOR_nodes.csv`** | **1,214 nodes** (597 in v1.6; 619 new from `ABKG:E00598`). Two new columns: `category` (the practice category of PRACTICE nodes: Religious, Social, Agricultural, Economic, Governance, Cultural, Event) and `same_as` (the canonical node of a spelling variant or duplicate, e.g. কলিকাতা → কলকাতা, মোগল → মুঘল, the second অশোক → Ashoka; 64 links). `label_en` is now filled for all 1,214 nodes (v1.6: 173), and 186 new nodes carry a curated time span. v1.6 node IDs, types and Bengali labels are unchanged; two v1.6 duplicate nodes (the second গান্ধী and নজরুল) are no longer mentioned because their only spans became part of longer names (ইন্দিরা গান্ধী, সৈয়দ নজরুল ইসলাম), so they are absent. |
| **`SHEKOR_edges.csv`** | **55,803 edges** (v1.6: 40,530), from the same rules. Accepted temporal relations rose from 53 to **127**: 91 `emerged_in`, 35 `disappeared_in` and the first `evolved_into` (কোটা সংস্কার আন্দোলন → গণঅভ্যুত্থান, 2024). |
| **`SHEKOR_relation_candidates.csv`** | **567 candidates** (v1.6: 293). The trigger lexicon was extended (e.g. আত্মপ্রকাশ, গোড়াপত্তন, সূত্রপাত, স্থাপিত, জন্মলাভ, অভ্যুদয় / অবলুপ্ত, বিলীন, রহিত, লোপ পায়, উৎখাত / বিবর্তিত, রূপ নেয়, রূপ লাভ, পর্যবসিত) and LOCATION entities (institutions, towns, ports) are now eligible, with countries and large regions excluded. Each of the 321 new candidates was read: 74 were accepted where the sentence states the relation and the date fits (e.g. এশিয়াটিক সোসাইটি → 1784, ঢাকা বিশ্ববিদ্যালয় → 1921, ভাষা আন্দোলন → 1948, ব্র্যাক → 1972, তত্ত্বাবধায়ক সরকার → 1996 and → 2011). v1.6 candidate numbers `TK0001`–`TK0244` keep their order; 49 v1.6 candidates are no longer generated because their entity changed, and the 2 accepted ones among them were carried over. |
| **`SHEKOR_events.csv`** | **285 events** (v1.6: 152). 133 new events, each attested by at least one sentence of the corpus in its window, with more weight on the non-political modes (Cultural 29, Economic 25, Religious 18, Social 13, Political 48), e.g. the Mahasthan Brahmi inscription, Gupta copperplates of North Bengal, Siddhacharyas and tantric Buddhism, Dayabhaga, Ibn Battuta, Saptagram port, the Dutch at Chinsura, Todar Mal's settlement, Bethune School, Dharma Sabha, the Age of Consent Act, Begum Rokeya, the Tanka movement, abolition of zamindari, the garment industry, microcredit. Three drafted events with no attesting sentence were dropped. |
| **`SHEKOR_ner_bio.jsonl`, public release** | Regenerated from the new entity spans; texts and hashes unchanged. |

### Version 1.6 (for reference)

| Area | Change |
|---|---|
| **Columns removed** | `mode_source`, `year`, `text_origin` and `balanced_subset` are no longer distributed. Membership of the balanced set is given by the training file (join on `Id`). Translated rows remain identifiable through `license` (277 rows). |
| **`Id` in every file** | Every CSV now starts with `Id`. In files whose rows are dataset sentences (main, training, public release, `SHEKOR_ner_bio.jsonl`) `Id` is the sentence's row number; in all other files `Id` numbers that file's own rows, and links to sentences use `dataset_Id` / `evidence_Id` (row number) and `abkg_id` / `evidence_abkg_id` (stable ID). |
| **New early-modern rows** | 133 sentences from the two single-period books *ষোড়শ শতকের বাঙ্গালা সমাজ ও সাহিত্য* (16th c.) and *সতেরো শতকের রাঢ়-বাংলার সমাজ ও সাহিত্য* (17th c.): 40 Social, 34 Religious, 34 Cultural, 20 Economic, 5 Political. All 1,325 candidate sentences of these books that passed the OCR/lexicon filter but had no date in the sentence were read; only those that describe the society of the book's own century and express their mode were kept. They are dated by the book's subject period (`time_basis = book_topic`). IDs `ABKG-31229`–`ABKG-31361`. Only OCR errors were restored (e.g. বাজাই → রাজাই, শিখিল → শিথিল). |
| **Re-balanced, re-split** | Balanced set 12,105 rows (2,421 per mode); split re-drawn with the same rule and seed. |
| **Excel** | Main file as `.xlsx` with `source_url` as blue underlined hyperlinks; a workbook with all files as sheets. |
| **Entity correction** | 124 spans of জারি tagged as the cultural practice *jari* (folk song) were the verb 'issue' (জারি করা / জারি হয়) and were removed from `entities`, `kg_node_ids`, BIO tags and triples. |
| **Scope wording** | The corpus is described as Bengali historical writing about Bengal (§1, "What the corpus is"); `century` and `era` are the period described; "lost practices" are disappearances from the written record. No data changed. |

### Version 1.5 (for reference)

| Area | Change |
|---|---|
| **New rows** | 3,870 sentences from two collections of Bengali Wikipedia articles (CC BY-SA 4.0): collection 1 (`combined.jsonl`, 2,597 rows; mostly 1757–2026: Liberation War, language movement, coups, elections, communal violence, the 2024 uprising and after) and collection 2 (`EARLY_PERIOD_COMBINED.txt`, 1,273 rows; ancient Vanga to the Permanent Settlement). Every one of the 25,251 candidate sentences was read; 21,288 were dropped (fragments, lists, references, quotations, slogans, polemic and allegations, micro-detail, non-Bengal events, duplicates, and sentences that do not express their mode). IDs `ABKG-27305`–`ABKG-31228`. |
| **Chronological order** | Rows are ordered from the most ancient century to 2026 (by `century`, then `year`, then reading order within the source). |
| **`Id` column** | New first column `Id` = 1 … 31,012, the row number in that order. The stable identifier is kept in `abkg_id` (formerly `id`); no existing ID was changed. |
| **Polish of every row** | All 31,012 texts were passed through the same restoration rules (§3): double dandas, missing space after an inner danda, digits written in Latin script (now Bengali digits), stray list markers, citation page references and non-Bengali glosses in brackets. No word was added, removed or reworded. 32 v1.4 texts changed; their entity offsets were carried over. |
| **Rows removed** | 99 v1.4 rows that were too short to carry meaning (fewer than four words, or fewer than five starting with a pronoun such as এটি/তিনি); 71 near-duplicates (character 3–5-gram cosine ≥ 0.85; the later row went; listed in `SHEKOR_removed_near_duplicates.csv`); 46 machine-labelled corpus rows whose text clearly does not express their mode (§5; listed in `SHEKOR_removed_label_conflicts.csv`). |
| **Balanced training set** | 11,905 rows: 2,381 per mode, and no mode × era cell larger than 600 rows (§3). |
| **Split 60/20/20** | `split` is now stratified by mode × era: exactly 60/20/20 inside every cell, for the balanced set and for the full file. |
| **TAKG relations** | 53 `emerged_in` / `disappeared_in` edges, each read and accepted out of 293 rule candidates (§6). All candidates are in `SHEKOR_relation_candidates.csv` for annotation. |
| **Timeline diagram** | `timeline_diagram.png` / `.pdf` / `.html`: the eras with row counts, mode mix, main books and the topics added in v1.5. |
| **Coverage** | Events with ≥15 dated sentences rose from 83 to 98 of 152; missing events fell from 13 to 5 (§8). |
