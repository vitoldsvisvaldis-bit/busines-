# Knowledge Architecture

**Architecture ID:** GGC-KA-001 · **Version:** 1.0.0 · **Status:** Initial structure / iterative build · **Reference date:** 2026-12-21

## Purpose
This repository is the central navigation and knowledge-governance hub for understanding markets, building business competence, evaluating industries and finding commercial applications for verified engineering assets. It is not a substitute for source repositories, accounting records, legal advice, technical evidence or customer confirmation.

## Three primary knowledge dimensions

| Dimension | Question | Canonical location |
|---|---|---|
| Domain | Which business or management discipline is being learned? | `domains/` |
| Industry | In which market/sector does a buyer, supplier or operating company act? | `industries/` |
| Topic | What specific concept, method, metric, regulation or tool crosses domains and industries? | `topics/` |

Example: Marketing is a **domain**; CEA/greenhouse production is an **industry context**; B2B customer segmentation is a **topic**. Projects/assets are a fourth dimension indexed in `portfolio/`.

## Information model
```text
architecture/   system design and taxonomy rules
governance/     evidence, sources, authority and change policy
domains/        business functions and management disciplines
industries/     market sectors, buyers and value chains
topics/         cross-cutting learning units
portfolio/      existing projects and evidence boundaries
maps/           cross-links between domains, industries, topics and projects
registries/     stable IDs and machine-readable metadata
templates/      repeatable research and decision records
navigation/     GitHub accounts and repository navigation
docs/           founder curriculum, commercial models, consumer-behaviour research, product validation, resources and 90-day plan
```

## Classification sequence
1. Identify the **industry** where the problem, buyer or value chain exists.
2. Identify the **domain** needed to understand or act on it.
3. Identify the **topic** being studied.
4. Identify the **project or company decision** to which it applies.
5. Record source, date, assumptions and evidence status.
6. Produce an artifact: analysis, interview, calculation, proposal, test or decision.

Do not create a new domain for every topic. Do not classify a company as an industry or technology as a customer segment.

## Priorities
- **P0:** market intelligence, customer discovery, sales, pricing, finance, accounting/tax obligations, strategy and contract execution.
- **P1:** delivery, operations, CEA economics, product/R&D, quality, procurement and compliance relevant to actual activities.
- **P2:** public tenders, export, partnerships, hiring and scaling.
Statutory obligations are checked before the relevant activity regardless of priority.

## Status vocabulary
`NOT_STARTED`, `IN_PROGRESS`, `MAPPED`, `APPLIED`, `VERIFIED`, `NEEDS_REVIEW`, `ON_HOLD`, `ARCHIVED`.

A mapped topic is not necessarily learned. A completed study note is not proof of competence. A commercial hypothesis is not evidence of demand.

## Future repository extraction
Initially, all knowledge lives here. A dedicated repository is created only when the domain has stable scope, substantial material, independent lifecycle needs and clear interfaces. When extracted, the new repository becomes canonical; this hub retains links and metadata, not duplicate documents. See [policy](../governance/DOMAIN_EXTRACTION_POLICY.md).

## Start here

Applied commercial strategy: [Low-Friction Utility Business](../docs/low-friction-utility-business.md) · [Consumer Psychology & Ethical Design](../docs/consumer-psychology-ethical-design.md) · [Product Validation Plan](../docs/low-friction-product-validation.md).

[Domains](../domains/README.md) · [Industries](../industries/README.md) · [Topics](../topics/README.md) · [Maps](../maps/README.md) · [Portfolio](../portfolio/README.md) · [Learning curriculum](../docs/learning-curriculum.md) · [Sources](../docs/resources.md).
