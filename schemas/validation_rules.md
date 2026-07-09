# Validation rules

The public layers were built and audited under the rules in `schema_v1_1_audited.json`. The v1.1 audit reported zero violations against these rules.

| Rule | Value |
| --- | --- |
| No full books or full articles | enforced |
| Maximum words in a sentence-like unit | 25 |
| Embedded JSON inside `text_ka` | 0 allowed |
| Empty or non-Georgian text | 0 allowed |
| Mojibake (corrupted encoding) | filtered out |
| Exact text deduplication scope | per layer, on `normalized_text_ka` |

## Audit result for v1.1

- JSONL parse errors: 0
- ID duplicates: 0
- Empty or non-Georgian text: 0
- Embedded JSON in text: 0
- Sentence-like units over 25 words: 0
- Mojibake records: 0
- Exact text duplicates within each layer: 0

See `quality_report.json` for the full machine-readable report.
