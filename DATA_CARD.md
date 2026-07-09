# Data Card: Georgian Language AI Modeling Dataset v1.1

## Overview

An open, structured and multi-layer AI-readable Georgian language dataset of approximately 12 million LLM tokens, prepared for Georgian language AI modeling, benchmark development and Georgian digital language sovereignty.

Prepared by Business and Technology University (BTU), Tbilisi, Georgia.

## Scientific status

Scientific status: clean candidate research dataset.
This dataset is not a gold benchmark and not a final national language model.

The dataset does not contain full books, full articles, chapters, pages or long passages. It consists of short derived linguistic units and brief text excerpts.

## Format

Data is provided in JSONL format, where each line is one independent JSON object. Records follow the schema in `schemas/schema_v1_1_audited.json`.

## Content and size

- Canonical public records: 645,555 (see `data/index/dataset_manifest.csv` and `quality_report.json`)
- Public word tokens: approximately 4.08 million
- Estimated LLM tokens: approximately 8.9 to 13.0 million, communication scale about 12 million

## Public layers

| Layer | Records |
| --- | --- |
| wordforms | 256,413 |
| verbs | 47,051 |
| sentences | 96,449 |
| case_matrix | 29,386 |
| idiom_value | 17,849 |
| domain_terms | 37,667 |
| measurement_quantity | 15,689 |
| quote_speech | 10,331 |
| ai_error_candidates | 34,645 |
| article_titles | 88,323 |
| core_concepts | 9,270 |
| official_data | 2,482 |

## Audit summary

- JSONL parse errors: 0
- ID duplicates: 0
- Empty or non-Georgian text: 0
- Embedded JSON in text: 0
- Sentence-like units over 25 words: 0
- Mojibake records: 0
- Exact text duplicates within each layer: 0

## Source

Derived from Palitra media and book collections. Provenance per source package is listed in `data/index/source_inventory.jsonl`.

## License

Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0). See `LICENSE`.

Georgian version: [DATA_CARD_ka.md](DATA_CARD_ka.md)
