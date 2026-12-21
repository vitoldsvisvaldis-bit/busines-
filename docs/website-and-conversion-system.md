# Website & Conversion System

**Document ID:** GGC-MKT-003  
**Version:** 1.0.0  
**Status:** IMPLEMENTATION PLAYBOOK / VALIDATION REQUIRED  
**Reference date:** 2026-12-21

## 1. Purpose

Build a website that helps a defined buyer discover a relevant solution, understand its value and limits, verify the provider, and take one useful next step.

A website is not only a digital business card. It can act as a search-intent capture point, a trust and proof surface, a product interface, a conversion path and an analytics source.

Traffic, impressions and clicks are intermediate events. Qualified enquiries, paid orders, retained users and contribution margin are commercial evidence.

## 2. Start with an existing-asset inventory

Before creating another site, inspect the existing public web asset: the VitoOG/Landingpage repository, an existing public landing-page asset associated with the founder/company profile.

This document does not modify that project or assume that it is already a conversion-ready GGC sales website. First audit its current purpose, audience, claims, navigation, domain, analytics, forms, privacy information, deployment process and evidence.

Reuse and extend it if the audience, identity and lifecycle are compatible. Create a dedicated product landing page if a specific utility needs its own buyer journey. Create a separate website only when there is a clear brand, product, operational or technical reason.

Do not mix the founder profile, company identity, SEP, ERICA OS, CEA assets or other projects into one ambiguous offer. A page must make clear which legal entity and project is responsible.

## 3. Website structure

| Page / section | Purpose | Required content |
|---|---|---|
| Home | Explain who is served and the outcome | Audience, problem, outcome, proof, primary CTA |
| Product/service landing page | Convert one defined use case | Problem, workflow, deliverables, exclusions, price, CTA |
| How it works | Reduce uncertainty | Inputs, steps, outputs, requirements |
| Calculator/utility | Let the user experience value | Inputs, units, output, assumptions and limits |
| Evidence/examples | Establish credibility | Real demonstrations, test notes, verified results and dates |
| About/provider | Establish responsibility | Company/project identity, scope and contact |
| Resources | Capture search intent | Original guides, explainers, templates and FAQs |
| Contact/enquiry | Enable a next step | Minimal fields, response expectation, privacy notice |
| Legal and privacy | Explain provider, terms and data use | Company data, commercial conditions, privacy, cookies |

Do not create a large generic site before the offer and target customer are clear. A single focused landing page can be a valid MVP.

## 4. Message architecture

For each landing page use this sequence:

1. Audience: who the page is for.
2. Problem: a concrete task, cost or uncertainty the buyer recognises.
3. Outcome: what changes after using the product or service.
4. Mechanism: a short explanation of how it works.
5. Evidence: a real demo, calculation, reference, test or example.
6. Boundaries: exclusions, required inputs and what is not guaranteed.
7. Offer: deliverable, price or pricing basis, timing and support.
8. Action: one primary next step.

Example for the candidate calculator:

**Headline:** Know what your greenhouse really costs to operate.

**Supporting statement:** Estimate operating cost from electricity, water, nutrients, labour and saleable output. See the included cost categories and assumptions before using the result.

**Primary action:** Try the calculator / See an example.

Do not promise guaranteed profit, guaranteed savings or a complete accounting result unless the model and evidence support that exact claim.

## 5. Low-friction conversion design

Reduce avoidable steps without hiding material information.

Recommended patterns:
- one primary CTA per page;
- short forms that request only what is needed;
- visible price or clear explanation of how price is determined;
- clear indication of what happens after submitting a form;
- examples of the output before requesting detailed user data;
- accessible labels, keyboard navigation and readable contrast;
- error messages next to the relevant field;
- honest testimonials and case studies only with permission;
- confirmation and next-step message after a form submission;
- no forced account creation for a simple one-off calculation unless technically necessary.

Reject fake scarcity, fake countdowns, fabricated user activity, hidden recurring charges, confusing consent design, obstructive cancellation and dark patterns.

## 6. Search and content discovery

### Search intent

Create content around tasks the target buyer is already trying to complete: understand a cost or process, compare alternatives, diagnose an operational issue, calculate a quantity, prepare a purchase specification or find a provider.

Map each important query group to one useful page. Avoid mass-producing near-duplicate doorway pages.

### Search-engine fundamentals

- descriptive page titles and URLs;
- logical page hierarchy and internal links;
- unique, useful and current content;
- crawlable text and accessible page resources;
- XML sitemap where appropriate;
- canonical URLs where duplicate paths exist;
- descriptive image alt text;
- Search Console for indexing and search performance;
- structured data only where page content genuinely supports it.

Google Search Central emphasises helpful, reliable, people-first content and makes clear that there is no secret guaranteed ranking method. Search results and indexing are not guaranteed. See [Google SEO Starter Guide](https://developers.google.com/search/docs/fundamentals/seo-starter-guide).

### Content formats

Use formats that solve a buyer task: calculators, estimators, checklists, worked examples, technical explainers, comparison guides, demonstrations, FAQs based on real enquiries and case studies with verifiable data and permission.

Content should be useful without requiring the reader to submit personal data. A lead magnet may be optional, not a deceptive gate around information promised as free.

## 7. Social distribution and community presence

Repeatable process:
1. publish one original, useful resource on the company site;
2. create short adaptations for relevant professional channels;
3. disclose the company relationship and commercial purpose where a post promotes a product or service;
4. participate in relevant communities by answering the actual question;
5. link to the resource only when it adds value and community rules permit it;
6. record referral source and resulting qualified enquiries.

Trust-building techniques include expert commentary, genuinely helpful demonstrations, transparent founder-led posts, webinars, partner referrals, opt-in newsletters and clearly labelled sponsorships.

Do not create fake customers, fake independent reviewers, covert brand accounts, undisclosed paid endorsements, artificial discussion threads or automated comments pretending to be human community members.

## 8. Technical implementation options

Start with the least complex architecture that meets the requirement.

### Static site / low-operations MVP

Suitable for company information, landing pages, articles, resources, downloadable products and simple client-side calculators that do not need private data or server secrets.

Possible approaches:
- existing GitHub Pages project;
- static HTML/CSS/JavaScript;
- a static site generator such as Astro or Hugo.

### Dynamic application

Use a backend only where required for customer accounts, saved calculations, payments, server-side integrations, protected customer data, CRM synchronisation or transactional notifications.

Never place API secrets, CRM credentials, private tokens or privileged keys in browser JavaScript or a public repository. Use server-side secrets, least-privilege credentials and access logs.

### Forms and CRM integration

A form should validate fields server-side as well as client-side, state the purpose of collection, transmit only necessary fields, record source and timestamp, handle errors, and avoid sending personal data to analytics tools unnecessarily.

Do not connect a public form directly to a CRM with exposed write credentials.

## 9. Analytics and conversion instrumentation

Define events before installing analytics.

Minimum event model:
- landing view;
- primary CTA click;
- tool start and completion;
- example view;
- enquiry start and submit;
- qualified enquiry;
- proposal sent;
- paid conversion.

Events should not contain names, email addresses, phone numbers, free-text personal data or other identifiers unless a separately reviewed, necessary and lawful design requires them.

Track qualified sessions by source and page, CTA rate, tool completion, enquiry completion, proportion of enquiries that qualify, proposal-to-sale conversion, revenue and contribution by acquisition source, support effort, refunds and acquisition cost.

Do not optimise only for traffic or low-quality lead volume.

## 10. Website legal and trust checklist

Before launch, verify requirements for the actual activity, provider, audience, technology and jurisdiction.

For Latvia, the Law on Information Society Services contains requirements concerning provider information and commercial communications. It addresses provider identity and contact information, recognition of commercial communications, identification of the person on whose behalf they are distributed, offer terms and the ability to refuse further commercial communications.

Primary sources:
- [Latvia — Law on Information Society Services, Sections 4, 8 and 9](https://likumi.lv/ta/en/id/96619-law-on-information-society-services)
- [Latvia — Advertising Law](https://likumi.lv/ta/en/id/163-advertising-law)
- [EU — GDPR, Regulation 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng/)
- [EU — Digital Services Act, Regulation 2022/2065](https://eur-lex.europa.eu/eli/reg/2022/2065/oj/eng)

Operational controls:
- clearly identify the service provider and company responsible;
- make commercial content recognisable as commercial;
- distinguish sponsored/paid content from independent editorial content;
- publish accurate terms, prices and applicable taxes;
- explain data collection, purposes, retention and contact details;
- review cookie and other tracking technologies before enabling them;
- provide a working route to exercise applicable privacy rights;
- test unsubscribe and suppression controls;
- avoid dark patterns and misleading claims.

The DSA interface provisions apply within their defined scope, including to providers of online platforms; do not assume Article 25 has identical application to every website. This document is a technical preparation checklist, not a legal opinion.

## 11. Build and release method

Use the controlled change method:

**INVENTORY → BACKUP → STAGE → BUILD → VERIFY → ACTIVATE → COMMIT**

Checks:
- links and navigation;
- mobile and desktop layout;
- accessibility and keyboard operation;
- page load and image size;
- form validation and failure handling;
- TLS/HTTPS and security headers where available;
- privacy/cookie behaviour;
- analytics event correctness;
- robots, sitemap and canonical URLs;
- backup and rollback of deployment;
- proof that no secret or customer data is committed.

Record page version, source commit, deployment time, tests and rollback route.

## 12. Minimum practical sequence

1. Audit the existing VitoOG/Landingpage asset and define the target buyer.
2. Select one offer: Greenhouse Cost Calculator or a narrowly scoped engineering service.
3. Produce one landing page and one useful demonstration.
4. Add legal identity, contact, privacy and commercial disclosures.
5. Add Search Console and minimal, privacy-reviewed analytics.
6. Publish a small set of useful content pieces based on real buyer questions.
7. Test with target users and measure qualified enquiries and paid outcomes.
8. Expand only when the page produces evidence of buyer interest.

Related documents:
- [Customer Acquisition & Growth Intelligence](customer-acquisition-engine.md)
- [Low-Friction Utility Business](low-friction-utility-business.md)
- [Consumer Psychology and Ethical Design](consumer-psychology-ethical-design.md)
- [Product Validation Plan](low-friction-product-validation.md)
