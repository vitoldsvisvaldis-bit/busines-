# Low-Friction Product Validation Plan

**Document ID:** GGC-COM-002  
**Version:** 1.0.0  
**Status:** PROPOSED EXPERIMENT / NOT STARTED  
**Reference date:** 2026-12-21

## 1. Objective

Test whether a defined group of greenhouse or hydroponic operators has a recurring cost-calculation problem and will pay for a simple tool that helps solve it.

The candidate is a Greenhouse Cost Calculator. The first experiment is deliberately narrow: validate the problem and output before building a web app, integrating sensors or buying hardware.

This plan is a proposal. Interview counts, experiment durations and decision thresholds below are targets for the first test, not statistically representative market estimates.

## 2. Initial hypothesis

**Target segment hypothesis:** small greenhouse and hydroponic operators who need to estimate the operating cost of a crop cycle or saleable kilogram but currently use fragmented notes, spreadsheets, rough estimates or no consistent calculation.

**Problem hypothesis:** the operator cannot easily combine resource, labour and consumable costs into an understandable cost for a defined production period and saleable output.

**Value hypothesis:** a transparent calculator that requires a small number of inputs and shows the cost breakdown could reduce manual work and improve decisions.

**Payment hypothesis:** some operators may pay a small one-time amount for a reliable, editable and understandable calculator if it is more useful than their current workaround or available free alternatives.

Each statement remains HYPOTHESIS until supported by observed customer evidence.

## 3. Phase A — customer discovery

### Proposed sample

Target 8–12 exploratory conversations with people who operate or manage relevant small-scale greenhouse/hydroponic activities. This is a qualitative discovery target, not a statistically representative sample.

### Interview objective

Understand the actual calculation workflow, not obtain approval for a predetermined product.

### Questions

1. How do you currently calculate the cost of a crop cycle?
2. Which cost categories do you record regularly?
3. When did you last calculate cost per kg or per batch?
4. Which inputs are missing, estimated or difficult to obtain?
5. What decision did the last calculation support?
6. What happens when the estimate is wrong?
7. Do you use a spreadsheet, software, accountant, consultant or manual notes?
8. What did you last pay for a similar tool, template or service?
9. Who decides whether to buy a tool like this?
10. What would make you reject it?

Record specific examples, dates and current workarounds. Do not convert polite interest into a demand claim.

### Evidence record

For each conversation record:
- segment and role;
- date and interview method;
- problem event and frequency;
- existing process and alternatives;
- confirmed time or cost impact, if supplied;
- buying authority and budget route;
- exact language used to describe the problem;
- contradictory evidence;
- permission and lawful basis for retaining any personal or business data;
- evidence status: FACT / INFERENCE / HYPOTHESIS / UNVERIFIED.

## 4. Phase B — manual MVP

Build a spreadsheet first.

Minimum functions:
- input period and saleable output;
- input energy, water, nutrients, labour and consumable costs;
- separate variable and fixed cost categories;
- calculate total cost and cost per saleable kg;
- show formulas and all assumptions;
- allow optional costs to be added or removed;
- identify missing data and excluded categories;
- export or print a clear result.

Do not include:
- automatic sensor ingestion;
- cloud accounts;
- AI-generated recommendations;
- crop-yield promises;
- automatic tax/accounting classification;
- claims of complete cost accounting unless the model supports them.

### Verification

Before user testing:
1. create at least three representative test cases;
2. calculate the same cases independently by hand or in a separate verified workbook;
3. compare every output and rounding rule;
4. test zero, missing, negative and implausible inputs;
5. confirm units and time periods;
6. verify that saleable output is not confused with harvested biomass;
7. record limitations and known defects.

A calculation error affecting cost per unit blocks external use until fixed and retested.

## 5. Phase C — usability and utility test

### Proposed pilot

Ask 3–5 target users to enter their own or representative operating data and complete one real calculation. This is an initial usability sample only.

Observe:
- whether users understand the task without a live explanation;
- how long completion takes;
- where users stop or enter incorrect values;
- whether the result answers a real decision question;
- which fields are unavailable;
- whether the user trusts and can explain the result;
- what the tool fails to represent.

Do not coach users through every step and then claim that the interface is self-explanatory. Record assisted and unassisted completion separately.

## 6. Phase D — willingness-to-pay test

After users have seen and used the tool, present a transparent offer with:
- exact deliverable and file format;
- included calculations and exclusions;
- price and any applicable tax treatment;
- licence/use conditions;
- support level;
- update policy;
- refund and cancellation terms where applicable.

Test one clear price or a small number of explicitly stated price options. Do not use fake discounts, fabricated scarcity, hidden recurring charges or misleading countdowns.

Strong evidence includes a paid order, deposit or purchase through a real process. “I like it”, a survey answer or an uncommitted promise is weaker evidence.

A price range such as €5–15 can be considered as an experimental range for a basic digital utility, not as a recommended or validated price. The right price depends on buyer value, alternatives, support cost, channel, taxes and willingness to pay.

## 7. Funnel and economics

Track the actual path:

Target user reached → product page understood → tool started → task completed → result accepted → paid offer made → payment received → support or repeat use.

For each stage record the denominator. A conversion percentage without a known denominator or channel is not useful.

Minimum economic model:

Net revenue per paid unit
− payment/platform fees
− variable delivery cost
− expected refunds
− variable support cost
= contribution per paid unit.

For paid acquisition, include campaign cost divided by paying customers acquired. Include founder time in acquisition and support scenarios even if it is not initially paid as a salary.

Measure:
- qualified traffic by channel;
- start and completion rate;
- paid conversion rate;
- average acquisition cost;
- refunds and complaints;
- support time per sale;
- contribution margin;
- repeat use or repeat purchase where the use case implies it.

## 8. GO / HOLD / NO-GO proposal

These are proposed initial decision rules. Change them only with a recorded reason.

### GO to a second iteration

- the same material problem appears independently in multiple target-user conversations;
- users can complete the basic task without continuous assistance;
- calculation outputs pass independent verification;
- at least one target buyer completes a real paid test or purchase;
- expected contribution remains positive under a conservative support and acquisition scenario;
- product limitations and data handling are understood.

GO means proceed to a bounded next experiment, not launch at scale.

### HOLD and revise

- the problem exists but the chosen output, workflow or segment is wrong;
- users find the tool useful but cannot supply required inputs;
- the value is clear but the tested price or channel is not viable;
- buyers require a different deliverable, such as a custom calculation or assisted setup.

Record the changed hypothesis and retest. Do not silently widen scope.

### NO-GO

- target users do not experience the problem often enough;
- free alternatives solve it adequately;
- no buyer can be identified or reached economically;
- the output is not trusted or cannot be verified;
- support requirements exceed likely revenue;
- no real willingness to pay appears after a fair test.

Stopping an unsupported product hypothesis is a valid result and protects company resources.

## 9. Data and research safeguards

- Collect only data necessary for the test.
- Avoid requesting personal financial data or identifiable farm operating records unless genuinely required.
- Explain the purpose of data collection and retention.
- Obtain consent for recordings, quotes and testimonials where required.
- Anonymise research notes where practical.
- Do not publish customer data or screenshots without permission.
- Use representative or synthetic data for public demonstrations unless the source has approved publication.

## 10. Experiment record

For each iteration store:
- experiment ID and date;
- hypothesis;
- target segment and recruitment channel;
- product version and calculation version;
- interview or test protocol;
- observed behaviour and evidence;
- sample size and limitations;
- defects and corrections;
- economics and assumptions;
- decision and next action.

Use the repository's [customer interview template](../templates/CUSTOMER_INTERVIEW.md), [commercial experiment template](../templates/COMMERCIAL_EXPERIMENT.md) and [learning note template](../templates/LEARNING_NOTE.md).

## 11. Related documents

- [Low-Friction Utility Business](low-friction-utility-business.md)
- [Consumer Psychology and Ethical Design](consumer-psychology-ethical-design.md)
- [Commercial Model](commercial-model.md)
