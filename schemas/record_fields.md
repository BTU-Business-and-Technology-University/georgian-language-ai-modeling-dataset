# Record fields

Each record is a JSON object. The fields below follow `schema_v1_1_audited.json`. A field may be null where it does not apply to a given layer.

## Required fields

| Field | Description |
| --- | --- |
| `id` | Unique record identifier, for example `glai11a_verbs_000000001` |
| `layer` | The public layer the record belongs to, for example `verbs` |
| `unit_type` | The unit type within the layer, for example `verb_form_candidate` |
| `text_ka` | The Georgian text of the derived linguistic unit |
| `normalized_text_ka` | Normalized form of `text_ka` used for matching and deduplication |
| `quality_level` | Quality label, for example `candidate_needs_review` |
| `review_status` | Review state, for example `needs_expert_review` |

## Recommended fields

| Field | Description |
| --- | --- |
| `source_package` | Primary source package the unit was derived from |
| `source_collection` | Primary source collection the unit was derived from |
| `source_packages` | Full list of source packages when a unit was merged from more than one source |
| `source_collections` | Full list of source collections when a unit was merged from more than one source |
| `word_count` | Number of words in the unit |
| `expected_ai_error` | The type of AI error the unit is designed to probe, for example `verb_form_or_preverb_misread` |
| `vdi`, `cmi`, `cri`, `tdi`, `osi`, `air2`, `gidi2` | Internal per-unit metric and index scores used during dataset construction. Their precise definitions are maintained by BTU and may be documented in a later release. Values may be null where not applicable to a layer |

## Other fields

Depending on the layer, additional optional fields may appear, such as `frequency`, `preverb`, `register`, `genre`, `topic` and provenance fields. A null value means the field is not applicable to that record.
