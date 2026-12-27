# Person and Family Data Model

**Purpose:** Define a conservative, auditable structure before any emigrant names are entered.

## Core principles

- A person is not a household, and a household is not automatically a family in every historical source.
- Never merge two people solely because their names are similar.
- Preserve the exact wording and spelling used by each source, including variants.
- Store source assertions separately from the project's preferred display value.
- Unknown, conflicting and uncertain values remain explicit.
- A relationship is recorded only when a source supports it.
- Every public-facing claim must be traceable to one or more source records.
- Do not infer death, survival, destination, age, relationship, identity or descendants from absence of a record.

## Proposed person record

| Field | Meaning / rule |
|---|---|
| person_id | Stable project ID, e.g. `STK-1847-P-000001`; never reused. |
| display_name | Carefully reviewed display form; may remain blank until supported. |
| source_name | Exact name as written in a particular source; repeat per source assertion. |
| name_variants | Source-attested variants only, each linked to its source. |
| sex_or_gender_as_recorded | Only if explicitly stated by a source; preserve source terminology and historical context. |
| age_as_recorded | Exact value and unit as recorded; do not calculate a birth year unless clearly labelled as an estimate. |
| townland_as_recorded | Exact source wording. |
| household_id | Link to a separately defined household record only when supported. |
| relationships | Typed links (parent, child, spouse, sibling, other stated relation), each with source and confidence. |
| emigration_status | Source-specific assertion; do not assume inclusion from a matching name alone. |
| ship_association | Only when an identifiable source connects this person to a named vessel. |
| arrival_or_quarantine_record | Separate source-linked event, not an inferred outcome. |
| later_location | Source-attested place and date range; unknown if not established. |
| outcome_status | Values: documented alive, documented deceased, conflicting evidence, not yet traced, unknown. Each value needs evidence and date context. |
| evidence_status | Documented, corroborated, interpretation, reconstruction, unverified, unknown. |
| editorial_note | Short explanation of ambiguity or review decision. |
| last_reviewed | ISO date. |
| reviewer | Project reviewer / transcriber identifier. |

## Proposed family / household record

| Field | Meaning / rule |
|---|---|
| household_id | Stable ID, e.g. `STK-1847-H-000001`. |
| source_label | Exact household or family label in the archival source, if any. |
| head_of_household | Link only where the source explicitly identifies one. |
| member_person_ids | Linked person IDs; no relationship assumed from co-listing alone. |
| townland_as_recorded | Exact spelling in the source. |
| scheme_record_reference | Archive reference, e.g. STR/1A/148, plus page/image/entry locator. |
| household_size_as_recorded | Exact number, with notes on whether adults/children or fractional passenger units are included. |
| source_interpretation | Explicitly separate archival wording from modern interpretation. |
| unresolved_questions | Open issues requiring research. |

## Source assertion model

Every fact should be stored as an assertion rather than silently overwritten:

- assertion_id
- subject_type and subject_id
- predicate (e.g. `name`, `age`, `townland`, `ship`, `arrival_date`, `relationship`)
- value_as_recorded
- normalized_value (optional; never replaces original)
- source_id
- exact_locator (page, folio, image, line, register entry)
- quotation_or_transcription (short and rights-compliant)
- interpretation_note
- evidence_status
- confidence_note
- created_by / reviewed_by
- created_at / reviewed_at

When sources disagree, retain both assertions and add a documented editorial note. Do not choose one merely because it fits the expected total.

## Events and places

Model events separately from people: assisted-emigration application, departure, embarkation, ship arrival, quarantine admission, hospital admission, death registration, census appearance, settlement, marriage and later migration. Each event needs a date or date range, place, source and uncertainty note.

Place records should use stable IDs and retain historical and modern place names separately. A modern geocoded point is not proof of a historical boundary.

## Public display safeguards

- Do not publish personal data about living descendants without a lawful basis and appropriate consent.
- Avoid exposing private contact details or unneeded sensitive family information.
- Mark uncertain matches visibly.
- Provide a correction/contact route before publishing person-level records.
- Keep internal research notes and public biographies separate.
- A person page should show “Not yet traced” or “Unknown” rather than filling gaps with plausible narrative.

## Example placeholder

This is a schema example only, not a real emigrant:

```json
{
  "person_id": "STK-1847-P-000001",
  "display_name": null,
  "source_assertions": [],
  "evidence_status": "unverified",
  "outcome_status": "not yet traced",
  "editorial_note": "Placeholder only; no person data entered."
}
```

No emigrant records should be imported until the underlying list has been inspected and the transcription workflow tested.
