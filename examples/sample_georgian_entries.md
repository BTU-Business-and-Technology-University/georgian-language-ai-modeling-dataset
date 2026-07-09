# Sample Georgian entries

These examples illustrate the record format using entries from `sample_records.jsonl`. For the full field list see `../schemas/record_fields.md`.

The bundled `sample_records.jsonl` shows entries from the `verbs` layer (verb-form candidates). Each entry is a short Georgian unit with metadata.

| text_ka | layer | unit_type | word_count | review_status |
| --- | --- | --- | --- | --- |
| უნდა | verbs | verb_form_candidate | 1 | needs_expert_review |
| მეფეს | verbs | verb_form_candidate | 1 | needs_expert_review |
| შეიძლება | verbs | verb_form_candidate | 1 | needs_expert_review |

## How to read an entry

A single record, formatted for readability (some fields omitted):

```json
{
  "id": "glai11a_verbs_000000001",
  "layer": "verbs",
  "unit_type": "verb_form_candidate",
  "text_ka": "უნდა",
  "normalized_text_ka": "უნდა",
  "word_count": 1,
  "quality_level": "candidate_needs_review",
  "review_status": "needs_expert_review"
}
```

- `text_ka` is the Georgian unit.
- `normalized_text_ka` is the normalized form used for matching.
- `quality_level` and `review_status` mark the unit as a research candidate that still needs expert review.

The Release ZIP contains entries across all twelve layers (wordforms, verbs, sentences, article titles, domain terms, and more). See `../DATA_CARD.md` for the full layer list and counts.
