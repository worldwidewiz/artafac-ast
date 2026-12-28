# Artafac artifact levels (draft v0.1)

These levels describe progressively richer records for the same kind of artifact. They do not classify artistic quality, completion, or importance. Every level preserves a stable artifact identity.

## Level 0 — Identifiable

Minimum viable record: enough to identify and present an artwork.

Required:
- `schema_version`
- `artifact_id` (stable, implementation-owned identifier)
- `level` = `0`
- `title` (working title is acceptable)
- `media` with at least one media asset reference

Optional when known:
- `created` (date or date range)
- `artist`
- `description`
- `status`
- `source` / provenance note

Unknown values should be omitted, not fabricated. A record may be incomplete and still valid at L0.

## Level 1 — Described

Everything in L0, plus useful descriptive and cataloguing information.

Typical additions:
- medium / materials
- dimensions and units
- creation date or date range
- edition / series information where applicable
- descriptive text and keywords
- rights / licensing statement
- richer media roles (primary image, detail, reverse, process, document)
- explicit provenance for imported information

## Level 2 — Contextual

Everything in L1, plus relationships and creative context.

Typical additions:
- relationships to studies, sketches, source material, variants, or related works
- artist notes and process annotations
- event or exhibition history
- revision and provenance history
- agent-generated annotations or suggestions, clearly labelled and attributable
- links to external records or conversations where appropriate

## Rules across all levels

1. The artifact ID identifies the artwork, not a particular image file or rendition.
2. Media assets have their own stable IDs. A media asset can have multiple renditions and storage locations.
3. Original/source media is preserved; generated renditions never silently replace it.
4. Artist-authored content, imported metadata, and agent-generated suggestions remain distinguishable.
5. External media URLs may be private, expiring, or unavailable. Store references and access descriptors, never credentials or access tokens.
6. Dates, dimensions, rights, and descriptive claims must not be invented. Unknown fields are omitted or explicitly marked unknown where the schema requires it.
7. A higher level adds context; it does not invalidate lower-level records.

This is a working fixture contract, not yet a stable public specification.
