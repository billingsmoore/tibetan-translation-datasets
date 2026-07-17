# tibetan-translation-datasets

Notebooks and documentation for creating, cleaning, converting, and formatting the Tibetan
translation datasets used by the [MLotsawa](https://github.com/billingsmoore/MLotsawa) project.

## Layout

- `notebooks/` — one folder per data source, each holding the notebooks used to convert, clean,
  align, and topic-label that source into a Hugging Face-compatible dataset:
  - `84000/` — data from 84000: Translating the Words of the Buddha
  - `Aggregated/` — combines and compares the individual sources into one aggregated dataset
  - `GNOME/`, `Hopkins/`, `MadLad/`, `Montano/`, `NLLB/`, `Tatoeba/`, `TED2020/` — individual
    translation-pair sources
  - `LotsawaHouse/` — Tibetan-to-English/French/German/Spanish translation pairs from Lotsawa House
  - `OpenPecha/` — OpenPecha corpus processing, clustering, and topic tagging
  - `stt-w-mt/` — proof-of-concept dataset combining speech-to-text with machine translation
- `docs/` — write-ups documenting the datasets, notably `AggregatedData.md` describing the combined
  dataset and its per-source topic distributions

## Relationship to MLotsawa

This was originally `Notebooks/Datasets/` and `Docs/Datasets/` inside the MLotsawa repo, split out
into its own repo since dataset creation/curation/formatting is a distinct concern from model
training and translation-product code. Resulting datasets are published to the Hugging Face Hub
(`billingsmoore/...` and related orgs) and consumed from there by MLotsawa's model training notebooks.
