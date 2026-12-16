# Interview Walkthrough
## How I would present this case to XBOW

**Audience:** Senior Product Manager, Product Leadership, Engineering  
**Suggested length:** 7–10 minutes  
**Purpose:** Explain product judgement, not pretend to have built the feature.

## 1. Opening — 30 seconds

“I looked at XBOW's public product workflow and wanted to focus on a problem that is specific to autonomous security testing: preserving customer intent through discovery, autonomous execution and validation.

My case is called Priority-to-Proof. It explores how a customer can trace a business-critical priority they gave XBOW to the surface that was discovered, what was actually tested, what the platform validated and what remains unknown.”

## 2. Show that you understand the product — 60 seconds

“XBOW is not just a scanner. Customers provide source code, documentation, credentials, API specifications and Assessment Guidance. The system maps applications and endpoints, coordinates autonomous agents, validates exploitability and supports retesting. AEM extends this to an approved portfolio of applications. Findings can also move into reports, API and Jira workflows.

That means the product challenge is not simply to show more findings. It is to make the relationship between the customer's priorities and the evidence produced by the autonomous process clear.”

## 3. Define the user problem — 60 seconds

“Imagine a security team tells XBOW that payment authorisation and refunds are critical. Discovery finds multiple endpoints. Some are Attackable, some may be Allow Visit, and some are blocked or outside scope. The agents run applicable tests, validators confirm findings, and the team receives results.

The customer still needs a clear answer for each priority: was it mapped, was it in scope, did testing actually run, what was proven and what needs follow-up?

I would validate whether this is a frequent and costly problem before assuming a new interface is needed.”

## 4. Explain the solution — 90 seconds

“My proposal is a Priority-to-Proof View. It is a connected layer over existing guidance, discovery, scope, execution, findings and retest data — not a new scanner or replacement coverage engine.

The core design decision is to keep four dimensions separate:
- mapping;
- approved scope;
- actual test execution;
- validation outcome.

A validated finding is not the same as a test with no validated finding. Neither is the same as a surface that was never tested. Unknown and partial are valid states.”

Show the HTML prototype and walk through one row.

## 5. Explain prioritisation — 60 seconds

“I would start with a single-assessment MVP. The first version would show customer priority, associated endpoints where mapping is reliable, scope state, test disposition and links to existing evidence.

I would defer AEM portfolio aggregation because aggregation makes mapping, freshness and permissions harder. I would also defer AI-generated authoritative mapping. AI may suggest associations, but evidence or human review should support the displayed result.”

## 6. Explain measurement — 60 seconds

“I would measure Priority Traceability Rate, but I would be careful: this is not a vulnerability coverage score. A priority with a known ‘not tested’ state is traceable, but it is not covered.

I would also measure time to understand a priority's outcome and the rate of critical priorities remaining unknown. Guardrails would include out-of-scope testing, false ‘tested’ classifications, confusion between no finding and secure, and evidence provenance.”

## 7. Explain trade-offs — 60 seconds

“The hardest product question is what qualifies as ‘tested’. An endpoint being discovered or present in an API spec is not proof that an applicable test ran. I would work with Engineering and Security Research to define the authoritative event and granularity.

If the data cannot support an endpoint-level statement, I would use a coarser assessment-level status rather than invent precision.”

## 8. Close — 30 seconds

“The point of this case is not to add another dashboard. It is to help customers make a more defensible security decision from the autonomous work XBOW already performs. I would first validate the problem, then ship the smallest trustworthy experience, measure comprehension and safety, and only then extend it to AEM.”

---

## Likely interview questions

### “Why is this not just the existing Coverage Gap Map?”

The existing map provides coverage-related information. The proposed view starts from the customer's own priorities and connects them to the discovered surface, scope, test disposition and validated evidence. The discovery phase must test whether this is a distinct user need or whether improving the existing map is the better answer.

### “How would you know an endpoint was actually tested?”

I would not infer it from discovery, an API specification or the fact that an assessment completed. I would ask Engineering and Security Research which execution events prove that a relevant test ran against the endpoint, and at what granularity. If the source data cannot support the claim, the UI must show unknown or a coarser status.

### “Would you use AI to map free-text priorities to endpoints?”

AI could suggest candidate mappings and explain why, using customer guidance and discovered surface. But it should not silently create authoritative coverage claims. Low-confidence matches should be reviewed by the user or shown as unmapped.

### “How would this work with AEM?”

I would not start at portfolio level. First make the single-assessment model trustworthy. Then aggregate by approved asset while preserving drill-down and keeping discovered-but-unapproved assets separate from tested targets.

### “What if customers do not need this?”

Then do not build it. Discovery could show that the existing Coverage Gap Map, findings and reports already solve the problem. An effective PM should be willing to improve an existing surface or stop the initiative.

### “What is the biggest technical risk?”

The event model and data provenance. If we cannot reliably associate customer priority, endpoint, scope, execution and validation, the product can create false confidence. I would treat that as a prerequisite, not a detail to solve after UI design.

---

## Be transparent about the case

This is an independent portfolio exercise based on public XBOW materials. It demonstrates how I approach product discovery, requirements, workflow design, prioritisation, metrics, safety and technical collaboration. It does not represent shipped product work, penetration-testing expertise, or access to XBOW's internal systems, customer data or roadmap.
