# Georgian Language AI Modeling Dataset v1.1

This repository provides an open, structured and multi-layer AI-readable dataset for Georgian language AI modeling, benchmark development and Georgian digital language sovereignty.

The v1.1 release contains approximately **12 million LLM tokens** of Georgian language material prepared as derived linguistic units. It does not contain full books, full articles, chapters, pages or long passages. It consists of short derived linguistic units and brief text excerpts.

Prepared by **Business and Technology University (BTU)**, Tbilisi, Georgia.

Georgian version: [README_ka.md](README_ka.md)

## Download

The full dataset ZIP is available from the latest GitHub Release:

[Download the latest release](../../releases/latest)

Direct ZIP download:

```text
https://github.com/BTU-Business-and-Technology-University/georgian-language-ai-modeling-dataset/releases/latest/download/georgian_language_ai_modeling_dataset_v1_1.zip
```

## What is inside

The dataset is composed of derived linguistic units across twelve public layers: wordforms, verbs, sentences, case matrix, idiom and value units, domain terms, measurement and quantity units, quote and speech units, AI error candidates, article titles, core concepts and official data units.

Data is stored in JSONL format, where each line is one independent JSON object. This layout is convenient for AI and NLP pipelines, benchmark tasks and dataset indexing.

| Area | Content |
| --- | --- |
| `examples/` | Sample records for a quick look at the format |
| `schemas/` | Machine-readable schema, field descriptions and validation rules |
| `data/index/` | Source inventory and dataset structure |
| `data/index/dataset_manifest.csv` | Per-layer record counts and paths |
| `quality_report.json` | Audit and quality metrics |
| Release asset | Full dataset ZIP with all twelve public layers |

## Scientific status

This is a clean candidate research dataset. It is not a gold benchmark and not a final national language model. Expert validation and multi-model AI testing are planned as the next stage.

## Purpose

The purpose of this dataset is to help AI systems understand Georgian not only as surface text, but as a multi-layer grammatical, semantic, contextual and cultural system.

## License

Released under Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0). Non-commercial research, educational and evaluation use is free with attribution to Business and Technology University (BTU). Commercial use requires separate permission from BTU. See [LICENSE](LICENSE).

## Citation

If you use this dataset, please cite it. See [CITATION.cff](CITATION.cff).
