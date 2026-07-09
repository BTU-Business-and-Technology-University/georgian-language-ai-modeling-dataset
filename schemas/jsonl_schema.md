# JSONL format

The dataset is provided in JSONL format. Each line is one independent, complete JSON object encoded in UTF-8. There is no comma between lines and the file is not wrapped in a top-level array.

This layout lets tools stream the data line by line without loading a whole file into memory, which suits AI and NLP pipelines, benchmark tasks and dataset indexing.

## Reading example

Each line can be parsed on its own. In Python:

```python
import json

with open("wordforms_frequency.jsonl", encoding="utf-8") as f:
    for line in f:
        record = json.loads(line)
        print(record["text_ka"], record["layer"])
```

## Reference

The machine-readable schema is in `schema_v1_1_audited.json`. Field descriptions are in `record_fields.md` and quality rules are in `validation_rules.md`.
