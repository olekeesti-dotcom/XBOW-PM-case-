# Validation Semantics & Edge Cases
## Keep intent, scope, execution and proof separate

**Status:** Product proposal. Final semantics must be agreed with XBOW Engineering and Security Research.

## 1. Four independent dimensions

~~~mermaid
flowchart LR
 A["CUSTOMER INTENT<br/>Priority / Guidance"] --> B["MAPPING<br/>Discovered surface"]
 B --> C["SCOPE<br/>What may be tested"]
 C --> D["EXECUTION<br/>What was exercised"]
 D --> E["VALIDATION<br/>What was proven"]
~~~

A priority is not a test. An endpoint being discovered is not proof it was tested. A test being attempted is not proof it completed. A finding is not validated unless the product's validation requirements are satisfied.

## 2. State model

| Dimension | Values | Meaning |
|---|---|---|
| Mapping | Mapped / Partial / Unmapped | Relationship between customer priority and discovered surface |
| Scope | Attackable / Allow Visit / Blocked / Outside scope / Unknown | Authorised boundary for activity |
| Execution | Tested / Partial / Not tested / Unknown | What the run's authoritative events establish |
| Validation | Validated / Informational / No finding validated / Pending / N/A | Finding outcome based on authoritative result semantics |

Do not compute a single “coverage score” by blending these categories.

## 3. Decision table

| Condition | Display | Safe interpretation |
|---|---|---|
| Priority maps to an Attackable endpoint and test events exist | Mapped · Attackable · Tested | The endpoint was within approved active scope and has execution evidence |
| Validated exploit linked to the endpoint | Validated finding | A vulnerability was confirmed according to XBOW validation semantics |
| Test ran but no finding was validated | Tested · No finding validated | No exploitable finding was validated in this tested context |
| Endpoint is Allow Visit | Allow Visit · Not attacked | Endpoint may be visited to support flows but is not an active attack target |
| Endpoint is Blocked | Blocked · Not tested | Scope prohibits access; never count as tested |
| Endpoint is discovered but out of scope | Outside scope · Not tested | Customer must explicitly review scope if it should be tested |
| Customer priority cannot be associated with discovered surface | Unmapped | Do not infer test coverage from semantic similarity alone |
| Only some related endpoints were tested | Partial | Show tested and untested endpoint references separately |
| Assessment stopped or paused before test completion | Partial / Unknown | Use actual lifecycle and execution evidence |
| Informational finding exists | Informational | Potential issue or unusual configuration; distinct from validated exploit |
| Retest confirms fix | Retest outcome from source of truth | Link to original finding and retest evidence |
| Retest result unavailable or ambiguous | Pending / Unavailable | Do not call the issue fixed |

## 4. Edge cases

### E-01 — One priority maps to many endpoints

A customer prioritises “payment processing”; discovery identifies authorisation, capture, refund and status endpoints.

**Expected:** preserve one priority with multiple endpoint references. Show which endpoints were tested and which were not. Do not mark the priority fully tested because one endpoint was exercised.

### E-02 — One endpoint relates to multiple priorities

A shared API route supports account access and transaction approval.

**Expected:** allow multiple traceable priority associations, but avoid double-counting test execution in metrics. Evidence is linked to the same endpoint/test event.

### E-03 — API specification lists endpoints not discovered at runtime

**Expected:** show specification-sourced endpoint separately from discovered and exercised endpoints. An API specification is customer-provided context, not proof that the endpoint was reachable or tested.

### E-04 — Critical dependency is Allow Visit

An identity provider or payment provider must be reachable to complete a user flow but is not authorised for attack.

**Expected:** show Allow Visit and explain that it is not actively attacked. Never treat the dependency as attack coverage.

### E-05 — Endpoint is Blocked or protected

A sensitive production route is protected or explicitly blocked.

**Expected:** show the boundary and reason where available. Do not suggest removing protection automatically. A scope change requires explicit customer authorisation and applicable safety review.

### E-06 — Credentials fail or expire

A test account cannot authenticate or becomes invalid during execution.

**Expected:** distinguish preflight outcome from later execution outcome. Only associate a limitation with user contexts that were affected. Never expose secret values.

### E-07 — Rate limiting / WAF / asset instability

Target controls limit requests or an asset becomes unstable.

**Expected:** show the recorded constraint, affected test context and relevant events. Do not convert inability to test into a negative security result.

### E-08 — Autonomous agents run different methods in parallel

A priority relates to several endpoints and test methods; not every method applies to every endpoint.

**Expected:** represent test evidence at the correct granularity. Do not infer that every endpoint received every method. Product and Research must agree on the authoritative definition of “tested”.

### E-09 — A finding is validated but priority mapping is uncertain

A working exploit is proven, but the customer's priority label does not map cleanly to the affected endpoint.

**Expected:** show the validated finding independently and mark the priority association as uncertain or unmapped. Do not weaken finding proof because priority mapping is weak.

### E-10 — Retest after a fix

A customer re-tests selected findings.

**Expected:** maintain the original finding ID, retest assessment and authoritative retest outcome. Keep remediation workflow state from Jira separate from the technical verification result.

### E-11 — AEM target inventory changes

An asset is discovered after the customer approved the current target list.

**Expected:** do not include it as actively tested without the required customer approval. Its portfolio status is discovered / awaiting approval, not covered.

### E-12 — Report includes multiple assessments

The report can have a chosen scope across recent, all completed or selected assessments.

**Expected:** show which report scope and assessment references support the priority summary. Do not merge statuses from unrelated runs without an explicit time/scope rule.

## 5. Safety and trust invariants

1. Never turn Allow Visit, Blocked or out-of-scope into Attackable.
2. Never infer “tested” from discovered or specified.
3. Never infer security from “no finding validated”.
4. Never collapse informational findings into validated vulnerabilities.
5. Never claim an assessment has full coverage when relevant data is unknown.
6. Keep evidence, findings and retest lineage linked to authoritative records.
7. Do not expose credentials, tokens, private source code or sensitive payloads in summary or analytics.
8. Keep customer approval explicit for AEM target selection and scope changes.

## 6. Open technical questions

- What agent/event granularity can support an endpoint-level “tested” claim?
- How should applicable attack methods be represented?
- Can a priority be a structured object, free text, or both?
- What is the source of truth for the scope at execution time?
- How does the product express protected URLs and Auth-only paths?
- What is the authoritative relationship between assessment, finding, report and Jira issue?
- How should the interface behave when event ingestion is delayed or incomplete?
