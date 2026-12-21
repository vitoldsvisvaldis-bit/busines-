# Knowledge Model and Taxonomy Rules

| Entity | ID pattern | Meaning |
|---|---|---|
| Domain | DOM-### | Business function or discipline |
| Industry | IND-### | Economic sector / market context |
| Topic | TOP-### | Atomic learning or research unit |
| Project / asset | PRJ-### | Project, repository, prototype or artifact |
| Source | SRC-### | Book, standard, law, dataset, interview or URL |
| Opportunity | OPP-### | Customer problem or commercial hypothesis |
| Decision | DEC-YYYY-NNN | Recorded business/architecture decision |

## Relationship types
`STUDIES`, `BELONGS_TO`, `APPLIES_IN`, `INFORMS`, `APPLIES_TO`, `PRODUCES`, `COMMERCIALIZES`, `DEPENDS_ON`, `VERIFIED_BY`, `SUPERSEDES`.

## Rules
1. Give each entity one stable ID. IDs are never reused.
2. A topic has one primary domain and may reference multiple secondary domains and industries.
3. A project may participate in several industries; do not duplicate it to force one category.
4. Separate the source from the interpretation derived from it.
5. Use exact dates and version/branch references for changing material.
6. Mark commercial claims as FACT, INFERENCE, HYPOTHESIS, TARGET or UNVERIFIED.
7. Keep company-confidential material in access-controlled repositories, not this public hub.
8. Do not copy private source material into public navigation.
9. If legal or technical applicability depends on the real product/process, record unresolved classification rather than guessing.

Minimal record fields: `id`, `name`, `type`, `status`, `priority`, `owner_path`, `related_domains`, `related_industries`, `related_topics`, `related_projects`, `source_refs`, `last_reviewed`, `next_action`.

See [registries](../registries/README.md) and [templates](../templates/README.md).
