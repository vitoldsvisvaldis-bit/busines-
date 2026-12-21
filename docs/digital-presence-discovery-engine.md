# Digital Presence & Discovery Engine

**Document ID:** GGC-MKT-ARCH-001  
**Version:** 0.1.0  
**Status:** RECONSTRUCTED ARCHITECTURE / PARTIALLY IMPLEMENTED IN A SEPARATE REPOSITORY  
**Reference date:** 2026-12-21  
**Primary context:** discoverability, identity consistency, content distribution and qualified lead generation

## 1. Purpose

This document consolidates the earlier search-visibility concept and its later, broader system architecture. The intended system is larger than a conventional SEO checklist: it connects identity and entity data, technically correct website metadata, useful content, controlled distribution, search-index observation and conversion measurement.

Its purpose is to help relevant buyers discover the correct person, company, project, capability or offer through multiple trustworthy entry points, even when they do not already know the company name.

The system is intended to improve accurate discovery and qualified enquiries. It must not manufacture authority, fabricate consensus, hide commercial relationships or manipulate people through covert social engineering.

## 2. Historical reconstruction and naming

The conversation archive indices confirm the following chronology. Timestamps below are UTC values from the archive index.

| Date / recorded time (UTC) | Archived conversation title | Archive evidence |
|---|---|---|
| 2026-10-23 12:05 | Список соцсетей для продвижения | One conversation; ID 6adb4d6c-899c-83eb-a936-d9a7196e227e |
| 2026-10-23 12:45 | План первых заказов | One conversation; ID 6adb56d2-4f90-83eb-b29e-551df013aacc |
| 2026-11-01 22:19 | Оценка индексации в поиске | One conversation; ID 6ae7bae1-ad84-83ed-b546-62e32bdc131f |
| 2026-11-18 20:15 | Автоматизация контент фабрики | One conversation; ID 6afe0769-d76c-83eb-bef4-de7c183cdb52 |
| 2026-11-19 08:36 | Система индексации экспертизы | One conversation; ID 6afeb519-1394-83eb-97a9-5f285a57d7b5 |
| 2026-11-19 08:39 | Создание SEO разметки | One conversation; ID 6afeb5d0-3cc4-83eb-8143-fe7ed1121468 |
| 2026-11-19 08:55 | SEO Visibility Blueprint | One conversation; ID 6afeb982-22e0-83eb-9469-9de14e14721b |
| 2026-11-20 20:21 | Поиск robots txt | One conversation; ID 6b00abaf-b5e0-83eb-a857-9afa6600a085 |
| 2026-11-20 20:52–23:54 | Архитектура системы видимости | Two related conversation entries; IDs 6b00b316-a38c-83eb-82b3-f53946be9d0c and 6b00ddcd-b63c-83ed-85a3-12783a6dfc8c |
| 2026-11-20 23:32 – 2026-11-21 00:31 | Проверка SEO релиза | Four related conversation entries / branches; IDs 6b00d8a4-33d0-83eb-b7a1-673be9d6afb4, 6b00e055-8fcc-83ed-b479-6c6a4f1fb98a, 6b00e454-dca0-83eb-8481-f7ae19e63c4b and 6b00e676-7f84-83ed-9e85-00ce1a2be22b |
| 2026-11-21 06:04 | Индексация и идентичность сайта | One conversation; ID 6b013451-4338-83ed-966f-d165be94e09e |
| 2026-11-24 05:29–06:30 | Сайт на GitHub Pages | Four related conversation entries / branches; IDs 6b0520cb-3eb4-83eb-b68e-8ab181b147a0, 6b052a19-e810-83ed-96af-dd07b3652a85, 6b052afd-6470-83ed-a98f-573b131f7e61 and 6b052f16-d444-83ed-b5a1-e778a939e08c |

**Name status:**

- **SEO Visibility Blueprint** is a historically recorded conversation/project label.
- **Архитектура системы видимости** is a historically recorded later architecture discussion.
- **Digital Presence & Discovery Engine** is the working umbrella name used in this reconstruction; it is not confirmed as the exact historical project name.
- **Search Engine Footprint** and **Entity-Based SEO** are descriptive terms for parts of the concept, not confirmed historical project titles.
- **Identity & Entity Registry**, **SEO Markup Generator**, **Content Distribution Engine** and **Search Index Monitoring** are reconstructed module names. Their presence here does not prove that every module was previously implemented.

The archive files used for this chronology are conversation_topic_families.csv and archive_statistics_and_full_chronology.xlsx. They establish conversation titles, timestamps and archive identifiers. They do not, on their own, prove the exact technical decisions or implementation status discussed inside each conversation. Original chat content should be recovered before treating detailed historical design statements as FACT.

## 3. Reconstructed system intent

The system combines six related capabilities:

1. **Search Visibility:** make useful pages discoverable for real buyer questions and relevant search intent.
2. **Technical SEO:** maintain crawlable pages, metadata, canonical URLs, language relationships, sitemap and robots directives.
3. **Digital Identity:** represent the founder, legal company, projects, services and products as distinct entities with accurate relationships.
4. **Content Distribution:** publish original resources and adapt them for relevant websites, professional networks and communities.
5. **Search Monitoring:** observe indexing, canonical selection, search queries, crawl problems and changes over time.
6. **Lead Acquisition:** connect discovery to relevant landing pages, evidence, enquiries and a measurable sales pipeline.

The system should build an accurate network of references to authoritative source pages. It should not create multiple inconsistent versions of the same identity or inflate the number of online mentions for its own sake.

## 4. Logical architecture

### 4.1 Identity & Entity Registry

Maintain a controlled source of truth for:

- founder/person identity and approved professional descriptions;
- legal entity name and verified company facts;
- project identities and their separate owners/status;
- products, services and technical capabilities;
- approved relationships between entities;
- canonical website and profile URLs;
- language variants and aliases;
- supporting evidence and last verification date.

Each entity should have a stable internal ID, canonical name, type, status, owner/rightsholder status, public description, authoritative URL, related entities, source evidence and review date.

Do not infer that ERICA OS, SEP, CEA, BB, WT or any other project belongs to SIA merely because it appears on the founder's website or in a related repository. The public website and this registry must preserve the distinction between founder identity, SIA, independent projects and third-party work.

### 4.2 Content and Evidence Registry

Every public claim should map to an evidence item or be clearly labelled as a hypothesis, target or opinion.

Recommended fields:

- content ID, title, language and page URL;
- audience and search intent;
- target entity and target offer;
- author and responsible publisher;
- source artifact, repository path and commit;
- claim set and evidence references;
- publication/update date;
- commercial disclosure status;
- review owner and next review date;
- lifecycle state: DRAFT, REVIEW, APPROVED, PUBLISHED, STALE, WITHDRAWN.

The content pipeline must not turn a project roadmap into a completed capability claim or a prototype into a production result.

### 4.3 SEO Markup Generator

Generate or validate technical metadata from controlled configuration, rather than editing many language pages independently.

Potential outputs:

- title and description;
- canonical URL;
- language alternates (hreflang);
- Open Graph / social sharing metadata;
- Schema.org JSON-LD;
- robots directives;
- XML sitemap;
- Search Console verification token when the correct token is supplied.

Structured data must describe the actual content of the page and the real entities represented there. Do not use hidden keyword text, cloaking, misleading schema, false reviews, fabricated ratings or markup for content that a user cannot reasonably verify on the page.

### 4.4 Website and Conversion Layer

The website is the authoritative destination for company identity, offer scope, technical evidence, exclusions, indicative pricing (where appropriate), contact route and privacy/commercial information.

Each landing page should map to one audience, one problem, one bounded offer and one primary next step. A click or a page view is not a customer. Track qualified enquiries and paid outcomes separately from attention metrics.

### 4.5 Content Distribution Engine

Create content from verified engineering work, real buyer questions and approved source materials.

Candidate workflow:

1. Select an approved evidence item or buyer question.
2. Confirm the audience, search intent and commercial relevance.
3. Draft the primary resource on the canonical website or chosen publisher.
4. Validate facts, calculations, rights, images and scope boundaries.
5. Obtain human approval.
6. Publish the primary resource.
7. Produce channel-specific adaptations with a canonical source link.
8. Disclose sponsorship, company relationship or commercial intent where applicable.
9. Record publication URLs and results.
10. Update or retire content when it becomes stale.

Potential channel categories include professional networks, technical blogs, newsletters, video platforms, forums and relevant communities. Platform selection must be based on the actual buyer segment and channel rules, not on the number of accounts that can be automated.

### 4.6 Search Index Monitoring

Monitor:

- index coverage for canonical URLs;
- sitemap processing and discovery;
- crawl and fetch errors;
- selected canonical versus declared canonical;
- brand, founder, project and offer queries;
- impressions, clicks, CTR and search position trends;
- relevant referral traffic and qualified enquiries.

A submitted sitemap or indexing request does not guarantee crawling, indexing, ranking or sales. Record observations with dates and source properties.

### 4.7 Lead and Commercial Measurement

Connect the discovery layer to the commercial pipeline without turning it into covert personal surveillance.

Measure:

- qualified visits by page, intent and source;
- tool or resource completion;
- enquiry starts and completions;
- qualification rate;
- discovery calls and proposals;
- paid conversion and repeat work;
- acquisition cost and contribution margin by channel;
- objection, unsubscribe and complaint rates.

Lead prioritisation should score organisations, explicit business needs and public buying signals. It must not attempt to infer an individual's fear, financial distress, health, relationships, political views or susceptibility.

## 5. End-to-end data flow

**Evidence / buyer question → approved entity and claim registry → useful page or resource → structured metadata → crawl and discovery → transparent channel distribution → search/referral measurement → qualified enquiry → human qualification → proposal → paid outcome → feedback into content and offer design.**

A failure at an upstream stage must not be concealed by publishing more content. If the underlying offer is unclear, the evidence is weak or the buyer is not defined, return to offer validation rather than increasing distribution volume.

## 6. Current implementation evidence: VitoOG/Landingpage

A source-level inspection of the public default branch of VitoOG/Landingpage confirms that a substantial portion of the technical SEO layer exists in that separate repository.

**Repository:** https://github.com/VitoOG/Landingpage  
**Default-branch tree inspected:** 2026-12-21  
**Inspected tree commit:** 618ec076f6d604d4b9b4ac57b22aae020bf6f4cf

Observed source artifacts:

| Artifact | What the inspected source establishes | What it does not establish |
|---|---|---|
| seo/site-config.json | Configured page metadata, canonical URLs, language groups, Person and Organization entity data | That every claim is independently validated or that search engines have indexed every page |
| scripts/apply_seo.py | A generator for managed HTML metadata, JSON-LD, robots.txt and sitemap.xml; includes validation and backup logic | That the generator has just been run successfully against the live deployment |
| scripts/verify_seo.py | Offline checks for configured titles, metadata, canonical links, hreflang, JSON-LD, robots and sitemap consistency | That the checks passed in this audit session |
| tests/test_seo.py | Regression tests for generated pages, sitemap and idempotent output | That the tests were executed in this operation |
| .github/workflows/seo-validation.yml | A workflow file exists for SEO validation | That all recent workflow runs are green |
| robots.txt and sitemap.xml | Both site-discovery artifacts are present in the repository tree | That robots policy is correct for every host/path or that the sitemap is accepted by search engines |
| docs/SEARCH-CONSOLE.md | Instructions for URL-prefix property verification and sitemap submission | That Search Console has been configured or verified successfully |

The README describes the site as a multilingual static engineering website and distinguishes the founder's independent engineering practice, SIA Golden Greens Crop, ERICA OS and the Sovereign Engineering Platform. That separation should be preserved.

**Important source observation:** the checked configuration contains an empty Google Search Console verification token. The presence of an HTML verification artifact in the repository must not be confused with confirmation that a live Search Console property is currently verified.

**Verification status:** repository source reviewed. No live crawl, Search Console account inspection, deployment test, CI workflow run or independent execution of the SEO test suite was performed as part of this business-repository update.

The Landingpage repository has not been modified by this task. Its code remains the implementation source of truth.

## 7. Historical integration leads requiring verification

Earlier discussion notes mention a possible publishing/distribution chain:

- GitHub as a content source;
- Hashnode as a technical publishing/CMS destination;
- webhooks to trigger distribution;
- Postiz or Ayrshare as possible social publishing intermediaries;
- Telegram, X, LinkedIn, Bluesky and Mastodon as possible distribution channels.

These are **UNVERIFIED historical design leads** in this document. They are not claims that the integrations were implemented, connected, licensed, tested or deployed. Re-check the original conversations, repository commits, workflow files, API credentials policy, current vendor capabilities, terms, pricing and channel support before choosing a stack.

Prefer a simple, observable workflow with a human approval gate over a large multi-platform automation system. A static content pipeline may be enough until a real publishing volume or operational bottleneck is demonstrated.

## 8. Automation and trust constraints

Automation can help with classification, formatting, metadata generation, scheduling, link checks, status monitoring and analytics. It must remain bounded.

Required controls:

- named source and content owner;
- evidence and freshness checks before publication;
- deterministic templates and validation;
- draft/review/approved/published states;
- human approval for public claims and direct outreach;
- visible publisher identity and clear commercial disclosures;
- source attribution and rights review;
- rate limits and platform terms;
- opt-out and suppression handling where communication is used;
- audit logs and rollback;
- monitoring for stale, duplicate or incorrect content.

Prohibited patterns for this system:

- fake identities, covert brand accounts or fabricated independent recommendations;
- fake testimonials, reviews, likes, comments or community activity;
- concealed paid promotion or undisclosed commercial relationships;
- hidden text, cloaking or structured data unrelated to page-visible content;
- scraping restricted areas or bypassing access controls;
- harvesting personal emails/phone numbers or building shadow profiles;
- automated unsolicited messaging that bypasses channel permission requirements;
- manipulative personalisation based on vulnerability or sensitive traits.

See the repository's existing Customer Acquisition & Growth Intelligence, SEO/SMM and Consumer Psychology documents for the broader acquisition controls. This architecture is a technical and business design, not a legal opinion. Review actual data processing, cookies, advertising, direct-marketing and platform requirements before launch.

## 9. Measures

Use an outcome hierarchy:

1. **Technical integrity:** valid canonical URLs, metadata/schema validation, sitemap consistency, crawl availability, broken-link rate.
2. **Discovery:** indexed canonical pages, impressions, clicks, query coverage and referral sources.
3. **Relevance:** qualified sessions, engagement with useful tools/resources, target-segment fit.
4. **Commercial conversion:** enquiries, qualified opportunities, proposals, paid work, repeat purchases.
5. **Economics and trust:** acquisition cost, contribution margin, support time, unsubscribe/objection rate, complaints and factual correction rate.

Do not treat total mentions, total posts, followers, impressions or page views as revenue evidence.

## 10. Implementation sequence

| Phase | Scope | Exit criteria |
|---|---|---|
| 0. As-is verification | Inspect Landingpage, current deployment, source configuration, tests, workflow runs and analytics/Search Console access | Dated verified baseline with known gaps |
| 1. Identity registry | Define canonical entities, aliases, relationships, ownership boundaries and evidence links | Approved entity registry with no unresolved critical identity conflicts |
| 2. Technical integrity | Validate page configuration, metadata, schema, canonical, hreflang, robots and sitemap | Local tests and live smoke checks pass |
| 3. Evidence-led content | Map buyer questions to verified artifacts and bounded offers | Small approved content set, each with a buyer purpose and source evidence |
| 4. Distribution | Select only useful channels; pilot transparent publishing workflow | Human-approved posts with traceable source links and channel metrics |
| 5. Monitoring and CRM | Connect search/referral data to qualified enquiries and sales stages | Funnel reporting distinguishes traffic, leads, proposals and paid outcomes |
| 6. Optimisation | Remove stale/duplicate pages, improve underperforming content and test offer/message fit | Decisions backed by conversion and cost data |

Do not build an elaborate automation stack before the identity, offer, evidence and manual process are stable.

## 11. Relationship to the company business model

The discovery engine is a shared marketing and commercial infrastructure capability, not a separate revenue business by default.

It may support selected offers from Engineering & R&D, Software & Digital Products, Agriculture & AgTech or Food & Consumer Products. Each page must identify the responsible provider, product owner and actual legal seller. Cross-linking between founder, company and project pages must not imply common ownership where this has not been verified.

The system could later be packaged as a service or software utility for other organisations only if an external buyer problem and willingness to pay are independently established. Internal usefulness alone does not establish a product market.

## 12. Open verification backlog

- Recover and inspect the original conversations listed in Section 2; distinguish original design intent from later reconstruction.
- Inspect Landingpage commits and release history for the origin of the SEO generator and site-identity model.
- Run the local SEO validator and regression tests in a controlled checkout; record exact commands, environment and output.
- Verify current GitHub Actions results and deployed pages.
- Verify actual Search Console property ownership, sitemap status, index coverage and query performance.
- Confirm whether Hashnode, webhooks, Postiz or Ayrshare were implemented, evaluated only or merely proposed.
- Confirm current vendor and platform terms before integration.
- Establish the canonical publisher for long-form content and the policy for cross-posting.
- Map every public identity claim to its source and rights status.
- Define what constitutes a qualified enquiry and how revenue attribution will be calculated.

## 13. Related repository documents

- docs/seo-smm-playbook.md — SEO, SMM, content and demand generation.
- docs/website-and-conversion-system.md — website structure, conversion and technical release.
- docs/customer-acquisition-engine.md — public demand signals, organisation-level qualification, CRM and contact controls.
- docs/consumer-psychology-ethical-design.md — trust, usability and ethical persuasion.
- docs/business-model-reconstruction-plan.md — evidence-based reconstruction of the company model.
- navigation/README.md — known repository scope and source locations.
