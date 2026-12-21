# Low-Friction Utility Business

**Document ID:** GGC-COM-001  
**Version:** 1.0.0  
**Status:** COMMERCIAL HYPOTHESIS / VALIDATION REQUIRED  
**Reference date:** 2026-12-21  
**Owner context:** SIA Golden Greens Crop

## 1. Strategic thesis

A buyer does not need to understand the internal engineering complexity of a product in order to value its outcome. The commercial interface should communicate a specific result, while the implementation may contain substantial engineering, software, data processing, automation or systems integration.

The working thesis is:

> Do not sell complexity as a feature when the buyer is trying to remove effort, uncertainty, time loss or operational risk. Package the engineering into a simple, honest and measurable outcome.

This is a product and positioning hypothesis, not proof that a mass market exists or that a low-priced product will sell.

### What the buyer may actually purchase

- less time spent on a task;
- fewer avoidable mistakes;
- a clearer decision;
- lower uncertainty or operating cost;
- a repeatable result without specialist knowledge;
- convenient access to a tool, consumable or service;
- confidence that an important process is being observed or completed.

The buyer's motive must be discovered from actual behaviour, previous purchases, workarounds, budget and operating context. Do not assign motives to a customer based only on demographic assumptions or a marketer's intuition.

## 2. Frontstage and backstage

| Layer | Design objective | What it contains |
|---|---|---|
| Customer-facing product | Make value understandable and use easy | Problem statement, interface, workflow, price, instructions, result and support path |
| Internal delivery system | Produce a reliable result | Engineering, calculations, software, electronics, data validation, infrastructure, testing and operations |

The customer-facing layer should expose only the complexity necessary for correct use and informed decisions. Do not hide material limitations, assumptions, safety constraints, recurring charges or data use.

A technically complex backend does not automatically create differentiated value. The difference must appear in reliability, accuracy, convenience, support, integration or another benefit the buyer recognizes.

## 3. Candidate product families

These are hypotheses for discovery and testing. None is a validated product or confirmed source of demand.

| Product hypothesis | Buyer outcome | Potential delivery form | Main uncertainty |
|---|---|---|---|
| Greenhouse Cost Calculator | Understand operating cost and cost per saleable kg | Spreadsheet or simple web utility | Whether growers have this problem, trust the inputs and will pay |
| Hydroponic Logbook | Keep pH, EC, temperature, irrigation and crop-cycle records together | Spreadsheet or local-first web app | Whether existing logs are inadequate and repeat use is frequent |
| Simple Greenhouse Monitor | See a small set of environmental readings and clear status | Standalone sensor device | Hardware cost, installation, calibration and support burden |
| Electricity Cost Estimator | Estimate daily/monthly equipment operating cost | Web calculator or spreadsheet | Whether the task is frequent and underserved by free calculators |
| Maintenance Checklist Pack | Perform routine equipment checks consistently | Downloadable templates and checklists | Willingness to pay and repeat demand |

Do not build all five. Choose one problem only after comparing evidence, buyer accessibility, cost of delivery and support burden.

## 4. First candidate: Greenhouse Cost Calculator

### Proposed user promise

**Know what your greenhouse really costs to operate.**

The promise is an estimate based on inputs supplied by the user. It is not an audited accounting result, agronomic recommendation or guarantee of profitability.

### Minimum input model

- electricity tariff and measured or estimated kWh consumption;
- water consumption and tariff;
- nutrient solution and fertilizer costs;
- seed, seedlings and propagation material;
- substrate and consumables;
- labour hours and an explicit labour cost rate;
- packaging and other post-harvest costs;
- saleable output for the selected period;
- optional rent, depreciation, equipment service and other fixed costs.

### Minimum outputs

- total cost for the selected period;
- variable and fixed cost breakdown;
- cost per kg of saleable product, not only harvested biomass;
- cost contribution by resource category;
- sensitivity to electricity price, saleable yield and labour;
- visible list of excluded, estimated or missing cost categories.

The calculation must distinguish entered values, defaults, assumptions and derived results. Every default must be editable and explained. Avoid double-counting costs. Allow the user to see the formula and period represented.

### Explicit limitations

The first version should not claim to calculate a complete cost of production unless the model includes all relevant costs and the user supplies reliable data. It should not imply that a lower calculated cost guarantees market competitiveness or profit. Results depend on input quality, allocation method, accounting period and the definition of saleable output.

A spreadsheet is an acceptable MVP. No hardware, sensor integration, cloud account or automated data collection is required for the first validation step.

## 5. Low-ticket does not mean low-effort business

A low price may reduce the buyer's perceived commitment, but it does not eliminate acquisition cost, payment fees, support, refunds, updates, taxes, platform dependence or competition from free alternatives.

Illustrative gross revenue at a hypothetical €9 price:

| Paid transactions per month | Gross transaction value |
|---:|---:|
| 10 | €90 |
| 100 | €900 |
| 500 | €4,500 |
| 1,000 | €9,000 |

These are arithmetic scenarios, not a forecast, sales target or evidence of demand. They exclude all costs and taxes.

At minimum, model:

- net selling price after discounts and applicable transaction taxes;
- payment and platform fees;
- refunds and chargebacks;
- customer acquisition cost (CAC);
- content, advertising and channel cost;
- hosting, software and maintenance;
- support time per customer;
- product updates and defect correction;
- repeat-purchase or subscription retention where relevant;
- contribution margin per transaction and per customer.

For a one-off product:

Contribution per sale = net revenue − variable payment, fulfilment and support cost.

For paid acquisition:

CAC = attributable acquisition spend / number of acquired paying customers.

Do not scale an offer while contribution margin is unknown or negative under realistic assumptions.

A subscription is justified only when the customer receives continuing value. Do not turn a one-time calculation into a recurring charge merely to manufacture retention.

## 6. Mass market versus narrow reachable market

A consumer product can require large audience reach, frequent marketing, marketplace access and low-cost support. A narrow B2B utility may have fewer potential buyers but a clearer business problem and a higher willingness to pay. B2B procurement can, however, introduce longer sales cycles and additional proof requirements.

Therefore compare markets using evidence, not the label “mass market”.

| Dimension | Broad consumer market | Narrow professional/B2B market |
|---|---|---|
| Potential audience | Potentially large | Smaller and more identifiable |
| Price per transaction | Often lower | Can be higher if business value is clear |
| Distribution | Audience, search, marketplaces, partners or paid channels | Direct outreach, professional communities, integrators and procurement |
| Support expectation | Low-touch, but potentially many users | More detailed, sometimes bespoke |
| Buying process | Individual decision | May involve user, evaluator and budget owner |
| Main economic risk | CAC and scale | Sales-cycle length and service effort |

A low-friction product is not necessarily a mass-market product. Start with the easiest reachable buyer segment that has a real, repeated and economically meaningful problem.

## 7. Relationship to engineering services

The commercial model may contain two distinct offer layers:

**Utility layer:** small, understandable tools, templates, calculators or devices that solve a bounded task.

**Engineering layer:** paid assessments, integration, R&D, prototypes or other individually scoped work for buyers with a more complex need.

A utility may create awareness or trust, but it does not automatically convert users into engineering customers. Treat that conversion as a separate hypothesis and measure it. Do not use a low-cost tool as a disguised lead-generation trap; disclose what is free, what is paid and what data is collected.

## 8. Product selection scorecard

Score candidate products only after gathering evidence. Use a simple 0–2 scale: 0 = weak or absent evidence, 1 = partial evidence, 2 = strong evidence.

| Criterion | Evidence to seek |
|---|---|
| Pain frequency | The problem occurs repeatedly in a real workflow |
| Existing cost | Buyer spends money, time or resources on a workaround |
| Buyer access | A defined buyer can be reached through a realistic channel |
| Outcome clarity | The user can understand the output without a consultation |
| MVP simplicity | A minimal version can be tested without major capital expense |
| Delivery reliability | The result can be reproduced and verified |
| Low support burden | Normal use does not require continuous personal assistance |
| Willingness to pay | A buyer has made or is prepared to make a real payment |
| Unit economics | Contribution remains positive after realistic variable costs |
| Legal and data scope | Product role, data use, claims and applicable requirements are understood |

The score is a prioritisation aid, not a statistical validation or substitute for a paid test. Record evidence and uncertainty beside each score.

## 9. Product validation gates

- **G1 — Problem:** the target user describes a recent real occurrence and current workaround.
- **G2 — Buyer:** the person who uses the tool, pays for it and approves it is identified.
- **G3 — Utility:** a working prototype completes the intended task using real or representative inputs.
- **G4 — Trust:** calculations, assumptions, limitations, data handling and claims are understandable.
- **G5 — Payment:** at least one genuine paid test or purchase confirms willingness to pay; verbal enthusiasm is insufficient.
- **G6 — Economics:** price, acquisition, fulfilment and support produce an acceptable contribution under a realistic scenario.
- **G7 — Repeatability:** usage, repeat purchase or continuing value is observed where the product's use case implies it.

A product can pass technical testing and fail commercially. Do not skip gates because implementation is interesting.

## 10. Decision rule for Golden Greens Crop

The first experiment should minimise capital, implementation time and irreversible commitments. A spreadsheet-based Greenhouse Cost Calculator is a reasonable candidate because it connects existing CEA knowledge to economics while avoiding the need to manufacture equipment.

It remains only a candidate until:
1. a specific grower segment is identified;
2. interviews confirm the real calculation workflow and missing capability;
3. the MVP reproduces its results against independent manual calculations;
4. prospective users test it on their own data;
5. a real payment test provides evidence of willingness to pay;
6. cost-to-serve and acquisition assumptions are measured.

Use GO / HOLD / NO-GO. A technically interesting tool is not a reason to continue if no buyer problem or viable economics appear.

## 11. Related knowledge

- [Consumer psychology and ethical design](consumer-psychology-ethical-design.md)
- [Low-friction product validation plan](low-friction-product-validation.md)
- [Commercial model](commercial-model.md)
- [Learning curriculum](learning-curriculum.md)
- [Topic catalogue](../topics/README.md)
