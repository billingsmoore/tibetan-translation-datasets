# tibetan-translation-datasets

Notebooks and documentation for creating, cleaning, converting, and formatting Tibetan-to-English
(and Tibetan-to-French/German/Spanish) translation datasets, and Tibetan monolingual data, for use in
training machine translation models. Each source's notebooks convert raw material into a Hugging
Face-compatible dataset, which is then published to the Hub for downstream model training.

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

Resulting datasets are published to the Hugging Face Hub (`billingsmoore/...` and related orgs) for
consumption by downstream model training.
