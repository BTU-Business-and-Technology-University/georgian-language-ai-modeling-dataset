# Usage examples

The dataset is distributed as JSONL. Each line is one independent JSON object. See `../schemas/jsonl_schema.md` for the format and `../schemas/record_fields.md` for the fields.

## Load a layer

```python
import json

records = []
with open("data/public/verbs/verb_candidates.jsonl", encoding="utf-8") as f:
    for line in f:
        records.append(json.loads(line))

print(len(records), "records")
print(records[0]["text_ka"], records[0]["layer"])
```

## Iterate all layers

```python
import json, glob

for path in glob.glob("data/public/**/*.jsonl", recursive=True):
    with open(path, encoding="utf-8") as f:
        for line in f:
            rec = json.loads(line)
            # rec["layer"], rec["text_ka"], rec["word_count"], ...
```

## Filter by field

```python
# Keep only single-word forms
singles = [r for r in records if r.get("word_count") == 1]

# Records still awaiting expert review
needs_review = [r for r in records if r.get("review_status") == "needs_expert_review"]
```

## Notes

- All Georgian text is UTF-8 in `text_ka`, with a normalized form in `normalized_text_ka`.
- Records are candidate units and carry `quality_level` and `review_status`. Treat them as research candidates, not gold-standard labels.
- The full dataset is provided in the Release ZIP. See the repository README for the download link.
