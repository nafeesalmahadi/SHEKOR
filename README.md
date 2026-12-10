# SHEKOR and ArcoBengalNAM

**SHEKOR** (Sentence-level Historical Evidence Corpus of Bengali Origins and Records) is a dataset of **30,868 Bengali sentences** from **687 sources** about the history of Bengal, from c. 2500 BCE to 2026. Each sentence has one of five thematic **modes** (Political, Cultural, Economic, Social, Religious), one of eight **eras**, a century (and a year when the sentence states one), typed entity spans and links to a **Temporal Anthropological Knowledge Graph (TAKG)** of 1,214 entity nodes and 55,069 temporal edges.

**ArcoBengalNAM** is an explainable multi-agent classifier built on SHEKOR. Four agents (Linguist, Historian, Anthropologist and KG Reasoner) each read a different kind of evidence, and a residual fusion layer combines them so that every prediction splits exactly into one additive part per agent.

This repository holds the dataset, the knowledge graph and the full ArcoBengalNAM notebook.

> Paper: *ArcoBengalNAM: An Explainable Multi-Agent Residual-Fusion Framework with a Temporal Anthropological Knowledge Graph for Bengali Historical Text*, N. Al Mahadi, F. S. Tamim and M. H. Anika (manuscript, 2026).

## At a glance

| | |
|---|---|
| Sentences | 30,868 (Bengali, one sentence per row) |
| Sources | 687 (Banglapedia, an Asiatic Society of Bangladesh history volume, Bengali Wikipedia, history books 1848–2002, public-domain texts) |
| Modes | Political 9,688 · Cultural 7,116 · Economic 6,012 · Social 4,550 · Religious 3,502 |
| Eras | Ancient (<600) · Early medieval · Medieval · Early modern · 18th c. · 19th c. · 20th c. · 21st c. |
| TAKG | 1,214 nodes (8 types), 55,069 temporal edges, 285 curated events |
| Entity spans | 61,245 (BIO tags in `SHEKOR_ner_bio.jsonl`) |
| Annotation | 500 sentences labelled by two annotators (`SHEKOR_annotation_sample_500.csv`) |

## Repository layout

```
SHEKOR/
├── README.md
├── DATASHEET.md                         full documentation of every file and column
├── LICENSE                              CC BY-SA 4.0
├── CITATION.cff
├── requirements.txt
├── data/
│   ├── SHEKOR_full.zip                  main file SHEKOR_full.csv (14 columns), zipped
│   ├── SHEKOR_training.csv              columns a classifier needs, with a numeric label
│   ├── SHEKOR_annotation_sample_500.csv two-annotator sample
│   ├── SHEKOR_ner_bio.jsonl             tokens and BIO entity tags
│   ├── SHEKOR_nodes.csv                 TAKG nodes
│   ├── SHEKOR_edges.csv                 TAKG temporal edges
│   ├── SHEKOR_relation_candidates.csv   emerged_in / disappeared_in / evolved_into candidates
│   ├── SHEKOR_events.csv                285 curated events
│   ├── SHEKOR_event_coverage.csv        corpus coverage of each event
│   ├── SHEKOR_removed_label_conflicts.csv
│   └── SHEKOR_removed_near_duplicates.csv
└── notebooks/
    └── ArcoBengalNAM.ipynb              the complete pipeline, with outputs
```

## Quick start

The main file is zipped because GitHub's web upload accepts files of up to 25 MB. Unzip it once inside `data/` (`unzip data/SHEKOR_full.zip -d data/`), or read it directly:

```python
import pandas as pd

df = pd.read_csv("data/SHEKOR_full.zip", encoding="utf-8-sig")   # or data/SHEKOR_full.csv after unzipping
print(df.shape)                      # (30868, 14)
print(df["mode"].value_counts())
print(df[["abkg_id", "text", "mode", "era", "century"]].head())
```

The files are UTF-8 with a byte-order mark, so read them with `encoding="utf-8-sig"`. Use `abkg_id` (for example `ABKG-12831`) to cite a sentence.

## Benchmark protocol (SonarBangla-Mode)

Models are evaluated **leave-source-out**: five folds built with `StratifiedGroupKFold` (grouped by `source`, stratified by `mode`, seed 42), so no source appears in both training and test data. Inside each training part, 20% of the sources form a validation set. The notebook builds and saves the folds (`preds/folds.npz` and `fold_assignments.csv`) and reports macro-F1 with 95% confidence intervals from a bootstrap over whole sources.

A random split puts sentences of the same source on both sides and inflates scores (TF-IDF + logistic regression: 0.794 on a random split, 0.728 leave-source-out), so please report leave-source-out results.

| System (leave-source-out) | Macro-F1 | Accuracy |
|---|---:|---:|
| ArcoBengalNAM (four agents, residual fusion) | 0.8170 | 0.8310 |
| Linguist ensemble | 0.8157 | 0.8301 |
| MuRIL base | 0.8069 | 0.8236 |
| BanglaT5 encoder | 0.8067 | 0.8223 |
| BanglaBERT | 0.8042 | 0.8210 |
| TF-IDF + LinearSVM | 0.7311 | 0.7547 |

## Running the notebook

**On Kaggle:** create a notebook, upload `notebooks/ArcoBengalNAM.ipynb`, add the SHEKOR data files as an input dataset and choose a GPU (T4 x2). The full run with all transformer and LoRA models takes about ten hours; the notebook stops starting new GPU jobs after 9.5 hours so that it always saves its outputs.

**Locally:** clone the repository, install the packages in `requirements.txt` and run the notebook from the `notebooks/` folder. Unzip `data/SHEKOR_full.zip` first; the notebook then finds the data in `../data` automatically (or set the environment variable `ANTHRO_DATA` to another folder). For a lighter run, set `ANTHRO_FAST=1` (word n-grams only and 300 instead of 1,000 bootstrap replicates); the reported numbers use the full profile.

Outputs (tables, figures, fold files, out-of-fold predictions, graph exports in RDF, JSON-LD, Neo4j CSV and GraphML, and explanations) are written to `ArcoBengalNAM_out/` locally, or `/kaggle/working/ArcoBengalNAM/` on Kaggle.

## Citation

If you use SHEKOR or ArcoBengalNAM, please cite:

```bibtex
@misc{almahadi2026shekor,
  author       = {Al Mahadi, Nafees},
  title        = {{SHEKOR}: Sentence-level Historical Evidence Corpus of Bengali Origins and Records},
  year         = {2026},
  publisher    = {GitHub},
  howpublished = {\url{https://github.com/nafeesalmahadi/SHEKOR}}
}

@unpublished{almahadi2026arcobengalnam,
  author = {Al Mahadi, Nafees and Tamim, Fahim Shakil and Anika, Maymuna Hossen},
  title  = {{ArcoBengalNAM}: An Explainable Multi-Agent Residual-Fusion Framework with a Temporal Anthropological Knowledge Graph for {Bengali} Historical Text},
  year   = {2026},
  note   = {Manuscript}
}
```

Please also cite the underlying sources, in particular Banglapedia (Asiatic Society of Bangladesh, 2012) and Bengali Wikipedia.

## Licence

The annotations, the compilation and the notebook are released under **CC BY-SA 4.0**. Each row names the source of its sentence in the `source`, `author`, `source_url` and `license` columns. See `LICENSE` and `DATASHEET.md` §10.

## Contact

Nafees Al Mahadi, International University of Business Agriculture and Technology (IUBAT), Dhaka, Bangladesh. \
E-mail: nafeesalmahadi007@gmail.com \
Portfolio: https://nafeesalmahadi.github.io/

The dataset is also available on Kaggle: https://www.kaggle.com/datasets/nafeesalmahadi/sonarbangla-takg/
