# Customer Acquisition & Growth Intelligence

**Document ID:** GGC-MKT-004  
**Version:** 1.0.0  
**Status:** TARGET ARCHITECTURE / NOT IMPLEMENTED  
**Reference date:** 2026-12-21

## 1. Purpose

Design a controlled system that discovers likely commercial demand, matches public or properly obtained signals to an offer, prioritises accounts, prepares relevant content and moves qualified enquiries into a sales process.

The system reduces manual searching and repetitive administration. It is not a covert social-engineering platform, a fake-persona network, an unsolicited-message blaster or an automated manipulation engine.

Preferred terminology:
- Intent-Based Marketing
- Growth Intelligence
- Demand Generation
- Marketing Automation
- Account-Based Marketing (ABM)
- Lead Intelligence and Scoring
- Behaviour-Informed UX

In cybersecurity, social engineering usually describes deception or manipulation to obtain access, information or an action. Do not use that attack model as a customer-acquisition method.

## 2. Operating principle

**Detect demand signals; do not invent demand or fabricate relationships.**

A useful growth system should identify a narrow buyer segment, observe relevant company-level events and public requests, connect signals to a real problem, rank opportunities with explainable rules, create useful public content or a transparent offer, capture voluntary enquiries, route communications through a permitted channel, preserve provenance and opt-outs, and measure qualified opportunities, paid conversion and contribution.

Automation should make the process consistent and observable. It should not remove accountability for whom the company contacts or what it claims.

## 3. Reference architecture

    PUBLIC / FIRST-PARTY INPUTS
      ├─ Search queries and aggregate search trends
      ├─ Public procurement and tender notices
      ├─ Public company websites and news
      ├─ Publicly available product/service requests
      ├─ Relevant public community questions
      ├─ Partner and referral introductions
      └─ Voluntary website forms, downloads and subscriptions
                        |
                        v
    SOURCE REGISTRY + COLLECTION POLICY
      ├─ Source URL / API / feed
      ├─ Terms and permitted access method
      ├─ Collection purpose and data class
      └─ Last checked / retention rule
                        |
                        v
    NORMALISE → DEDUPLICATE → VERIFY
                        |
                        v
    INDUSTRY / ICP / PROBLEM CLASSIFICATION
                        |
                        v
    EXPLAINABLE ACCOUNT-LEVEL SCORING
                        |
                        v
    HUMAN REVIEW + OPPORTUNITY DECISION
              /                     \
             v                       v
    PUBLIC CONTENT / SEO      PERMITTED DIRECT CONTACT
             |                       |
             v                       v
    WEBSITE / UTILITY          APPROVAL + IDENTITY + OPT-OUT
             |                       |
             +-----------+-----------+
                         v
                       CRM
                         |
                         v
           QUALIFICATION → PROPOSAL → PAYMENT
                         |
                         v
           ATTRIBUTION / ECONOMICS / IMPROVEMENT

## 4. Discovery inputs and signal classes

Prefer business-level signals and voluntary first-party interactions.

| Signal class | Example | Why it can matter | Handling |
|---|---|---|---|
| Search intent | Aggregated queries about greenhouse costs, monitoring or automation | A buyer is actively researching a problem | Aggregate query data; do not identify individual searchers |
| Procurement intent | Public tender, RFI or supplier search | A formal buying process may exist | Store notice URL, buyer entity, scope, date and deadlines |
| Operational change | Public announcement of facility expansion or equipment upgrade | A new operational requirement may emerge | Verify against the original company source |
| Explicit demand | Publicly stated request for a provider, tool or technical solution | Direct evidence of a current problem | Preserve the source and context; review before contact |
| Content engagement | Voluntary download, form submission or newsletter registration | A person has chosen to interact with GGC | Apply stated purpose, preference and retention rules |
| Referral | Introduction by a partner or existing contact | A relevant relationship or context may exist | Record who introduced whom and contact expectations |
| Existing customer activity | Support request, repeat order or service renewal | A continuing need may exist | Use data only for compatible and disclosed purposes |

A generic social-media like, profile view or follow is not a reliable buying signal. Public availability alone does not grant unlimited rights to collect, enrich, store or use personal data.

## 5. Source registry

Every automated source must be registered before collection.

Minimum fields:
- source ID and name;
- source URL or API;
- source owner and type;
- access method;
- terms reviewed on;
- permitted purpose;
- data categories;
- whether personal data is present;
- collection frequency;
- retention period;
- rate limit;
- last successful fetch;
- failure state;
- review owner.

Use official APIs, public RSS feeds, public procurement portals, permitted search tools and manually reviewed public pages. Respect access controls, platform terms, rate limits and robots instructions where relevant.

Do not bypass login, access controls, CAPTCHAs or technical restrictions; scrape private groups, private messages or restricted profiles; harvest lists of personal emails or phone numbers; purchase questionable lead lists; build shadow profiles from unrelated data; collect special-category or sensitive personal data for marketing; or evade platform spam controls and rate limits.

## 6. Account classification and scoring

Score organisations and opportunities, not a person's susceptibility or vulnerability.

Example 0–100 prioritisation model:

| Factor | Maximum points | Evidence |
|---|---:|---|
| ICP / industry fit | 30 | Sector, operating model, company size band where legitimately available, geography |
| Problem evidence | 25 | Explicit request, tender scope, documented operational need |
| Intent recency | 20 | Date and current status of the public signal |
| Commercial readiness | 15 | Procurement route, budget signal, active project or defined next step |
| Source reliability | 10 | Original source, corroboration, accuracy and context |

The score is an internal prioritisation heuristic, not a prediction that a person will buy. Store the reason for every factor and allow a reviewer to correct it.

Example recency bands for the intent component may be configured as:
- 0–7 days: full weight;
- 8–30 days: 75%;
- 31–90 days: 40%;
- older than 90 days: 10% or revalidate.

These weights are starting assumptions. Calibrate only with real outcomes and preserve the scoring version.

Do not include or infer health, ethnicity, religion, political beliefs, sexuality or other sensitive traits; financial distress or emotional vulnerability; private relationship information; presumed fear, loneliness, addiction or susceptibility; or hidden psychological profiles derived from unrelated browsing behaviour.

Channel permission is not a score component. It is an independent gate. A high-fit account cannot be contacted through a channel that is not permitted.

## 7. Deterministic opportunity workflow

Suggested state model:

    DISCOVERED
      → SOURCE_VERIFIED
      → ACCOUNT_CLASSIFIED
      → SCORED
      → NEEDS_HUMAN_REVIEW
      → QUALIFIED_FOR_CONTENT
      → CONTACT_POLICY_CHECK
          ├─ NOT_ALLOWED → PUBLIC_CONTENT_ONLY / HOLD
          └─ ALLOWED → HUMAN_APPROVAL
                             ├─ REJECTED → HOLD
                             └─ APPROVED → CONTACTED
                                            → RESPONDED
                                            → DISCOVERY
                                            → QUALIFIED_OPPORTUNITY
                                            → PROPOSAL
                                            → WON / LOST

Additional states: OPTED_OUT, DO_NOT_CONTACT, SOURCE_STALE, DUPLICATE, INVALID and ARCHIVED.

Every transition should record timestamp, source, actor, rule version and reason. Opt-out and do-not-contact states override any later positive score.

## 8. Matching a signal to an offer

| Buyer problem / signal | Candidate content or offer | Next step |
|---|---|---|
| Unclear greenhouse operating cost | Greenhouse Cost Calculator | Try an example or request a calculation review |
| Manual pH/EC/temperature logs | Hydroponic Logbook | View a sample log or download a template |
| Repeated environmental uncertainty | Simple Greenhouse Monitor concept | Review requirements / request a technical discussion |
| High equipment electricity cost | Electricity Cost Estimator | Run a calculation |
| Maintenance inconsistency | Maintenance Checklist Pack | View the scope and sample |
| Integration problem across sensors and controllers | Bounded engineering assessment | Submit an enquiry with system context |
| Published automation / CEA procurement | Tender review and bid/no-bid assessment | Review official procurement documents |

These offers are candidates only. A matching signal indicates relevance to investigate, not proof that the buyer wants the GGC offer.

## 9. Content and distribution engine

Create content from real questions and verified expertise.

Repeatable pipeline:
1. Collect a problem or query from a registered source.
2. Verify the source and identify the intended audience.
3. Match the problem to a topic and an existing offer.
4. Draft one useful answer, tool, checklist or demonstration.
5. Verify facts, calculations, limitations and claims.
6. Publish under the real company or author identity.
7. Adapt the content for relevant professional channels.
8. Disclose commercial relationships, sponsorship or promotion where applicable.
9. Measure qualified visits, useful engagement and enquiries.
10. Update or retire content when it becomes stale.

Permitted distribution examples include SEO, transparent founder-led posts, expert comments that answer real questions, opt-in newsletters, webinars, partner referrals, clearly labelled sponsored/native content, relevant communities subject to their rules, contextual advertising and consent-based remarketing where permitted.

Do not simulate independent word-of-mouth, fabricate a community, buy fake engagement, seed undisclosed testimonials or use covert accounts to manufacture consensus.

## 10. Personalisation without manipulation

Personalisation should use relevant, verifiable business context.

A good message can contain the sender's real identity and company, the specific public business context that made the offer relevant, one concrete problem addressed, a short explanation of the service or utility, a useful resource, a clear low-pressure next step and an appropriate way to decline further contact.

Do not pretend to have a prior relationship, imply a referral that did not happen, hide the commercial purpose, manufacture urgency or exploit a recipient's distress.

Use AI to draft or classify; verify every factual claim and require human approval before initiating direct outreach to a named person.

## 11. Channel permission and privacy control plane

Separate two questions:

1. **May the company process this data for this purpose?** This requires an assessed lawful basis, purpose limitation, data minimisation, transparency, security and retention controls.
2. **May the company use this specific communication channel for this commercial message?** Channel-specific rules may require prior consent even where a separate GDPR lawful basis exists for some processing.

For Latvia, the Law on Information Society Services:
- Section 8 requires commercial communications to be recognisable as such and the person on whose behalf they are distributed to be identifiable; it also requires clear offer information and a means to refuse further communications.
- Section 9 regulates commercial communications through electronic mail, automated calling systems, fax and other publicly available electronic communications services, including prior consent requirements and a limited existing-customer exception. Section 9(6) specifies the application of these provisions to natural persons.

The Latvian State Data Inspectorate (DVI) explains that a GDPR lawful basis and the rules governing the use of email, telephone or SMS for commercial communications must both be considered. Do not assume that a general B2B label automatically resolves the rules where a named person or personal contact data is involved.

Sources:
- [Latvia — Law on Information Society Services, Sections 4, 8 and 9](https://likumi.lv/ta/en/id/96619-law-on-information-society-services)
- [Latvia DVI — Advice on using customer data for direct marketing](https://www.dvi.gov.lv/lv/jaunums/karlis-datins-padomi-klienta-datu-izmantosanai-lai-izveidotu-uznemuma-tiesa-mārketinga-kampanju)
- [Latvia DVI — Rights of the data subject](https://www.dvi.gov.lv/en/rights-data-subject)
- [EU — GDPR, Articles 5, 6, 13–14 and 21](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
- [EU — Digital Services Act, Articles 25–26](https://eur-lex.europa.eu/eli/reg/2022/2065/oj/eng)

Minimum technical controls:
- purpose and data-source record;
- lawful-basis and channel-permission review fields;
- consent record where consent is required;
- unsubscribe/objection capture;
- central suppression list;
- immediate stop on objection;
- retention and deletion schedule;
- role-based access and audit log;
- approved message templates;
- periodic review of source terms and platform rules.

This document is not a Latvian legal opinion. Verify channel rules, business-to-business scope, cookies, tracking pixels, platform terms and actual processing before launch.

## 12. CRM data model

Minimum organisation/opportunity fields:
- account ID and organisation name;
- website domain, industry ID and country/region;
- buyer problem, signal type and source ID;
- signal URL, signal date and source verification;
- ICP fit, problem evidence, intent recency, readiness and source reliability scores;
- total score and scoring version;
- review status and channel permission status;
- contact policy result and next action;
- owner, pipeline stage and outcome;
- do-not-contact status and retention review date.

Keep personal contact details in a separate, access-controlled section only where needed. Do not store unnecessary personal notes or speculative psychological descriptions.

## 13. Core performance measures

Measure outcomes, not activity volume.

Acquisition:
- qualified target accounts discovered;
- percentage with verified original sources;
- proportion accepted after human review;
- qualified website sessions by source;
- opt-in conversion rate;
- enquiry qualification rate;
- meeting and proposal conversion;
- paid-customer conversion.

Economics:
- acquisition cost by channel;
- research and qualification time per opportunity;
- cost per qualified opportunity;
- revenue and contribution margin by source;
- support and fulfilment cost;
- time from first signal to payment;
- repeat-purchase or renewal rate where applicable.

Trust and quality:
- unsubscribe and objection rate;
- complaints and bounced messages;
- duplicate and stale-signal rate;
- inaccurate-personalisation incidents;
- correction and deletion requests;
- source and consent record completeness.

Do not optimise for maximum messages sent, maximum profile views or maximum emotional engagement.

## 14. Phased implementation

### Phase 0 — manual process baseline

Use one buyer segment, one offer, one landing page and one CRM register. Check sources manually, score and qualify manually, and document the communication policy. Measure research time and conversion before automation.

### Phase 1 — discovery automation

Add permitted RSS/API feeds and public procurement notices; scheduled source checks; normalisation and deduplication; provenance and stale-signal detection; suggested ICP/topic classification; human review. No automatic direct messages.

### Phase 2 — website and CRM integration

Add website forms, preference records, enquiry routing, CRM stage updates, event analytics, automated confirmations for user-initiated submissions, and opt-out/deletion workflow.

### Phase 3 — content and nurture workflows

Draft content from verified buyer questions; require human approval and publication; schedule opt-in newsletters; follow preferences; track experiments and attribution.

### Phase 4 — controlled scoring improvement

Use historical qualified opportunities and paid outcomes to evaluate whether scoring improves prioritisation. Maintain a simple baseline, version rule changes and check false positives, false negatives and segment bias.

Do not deploy black-box individual persuasion scores or automate sensitive inferences.

## 15. Acceptance criteria before activation

- Every source has an owner, purpose and access method.
- No restricted or private source is collected.
- Organisation matching and deduplication are tested.
- Every score can be explained from stored features.
- Human review can reject or correct a candidate.
- Channel permission is checked separately from lead score.
- Opt-outs suppress further marketing activity.
- No fake identities, testimonials or hidden sponsorships are used.
- Outbound drafts require human approval.
- All actions are logged and auditable.
- Data retention and deletion are operational.
- Automation can be disabled without losing the CRM record.
- A tested rollback path exists.

## 16. First implementation target for GGC

Do not begin with social-media bots or a complex AI agent network.

Build a small deterministic pipeline:

**Public signal → verified company/account → ICP fit → problem evidence → human review → relevant website content or permitted contact → CRM → measured outcome.**

For the first test, use one segment and one offer. The Greenhouse Cost Calculator is a possible entry offer; an engineering assessment is a separate offer for qualified technical opportunities.

Target outcome: fewer irrelevant conversations, more relevant inbound enquiries, lower research time per qualified opportunity and a measured path from discovery to payment.

Related documents:
- [Website & Conversion System](website-and-conversion-system.md)
- [Consumer Psychology and Ethical Design](consumer-psychology-ethical-design.md)
- [Low-Friction Utility Business](low-friction-utility-business.md)
- [Product Validation Plan](low-friction-product-validation.md)
- [Commercial Model](commercial-model.md)
