# Register field definitions

The JSON and CSV contain the same 50 records. JSON preserves list-valued fields; CSV separates their entries with semicolons. The Markdown views are readable projections of these records.

| Field | Meaning |
|---|---|
| `id` | Retained institution and source-course identity, such as `UOFR:EDU437`. |
| `institution` / `course_code` | Retained institutional grouping and original code; no new aliases inferred. |
| `source_contexts` | Actual source-folder labels. These preserve chronology without inventing calendar dates. |
| `calendar_term` | Explicitly records that dates have not been inferred from folder labels. |
| `source_focus` | Concise strategy-layer description of indexed material, not an official title or new learning testimony. |
| `evidence_limit` | Specific qualification needed before making a claim from this entry. |
| `meaning_basis` | Source-record status for the available explanation, including metadata-only associations. |
| `legacy_candidate_primary_branch` / `legacy_candidate_secondary_branches` | Historical branch candidates from the earlier classification. |
| `legacy_candidate_portfolio_role` | Historical candidate role; even a value such as `direct` is not a current credential decision. |
| `branch_mapping_status` | Qualification carried alongside every historical routing field. |
| `catalogue_url` | Commit-pinned entry in the established master. Access follows the source provider. |
| `enrollment_completion_status` | Completion and enrollment are not established by this catalogue. |

## Distinct identities

A course identity is not a course instance, an artifact, a provider copy, a revision or a portfolio exhibit. Detailed artifact relationships stay in the existing private registry. An exact content match supports a version relationship; it does not establish authorship, enactment or learner effects.

The historical branch fields preserve earlier thinking for traceability. They should be considered with the [current Puzzle Plan strategy](../strategy/portfolio-strategy.md), the source page and the applicable institutional requirement.
