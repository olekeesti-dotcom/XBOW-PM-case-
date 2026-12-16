# Product Requirements Document
## Priority-to-Proof View

**Author:** Oleksii Sanakuiev  
**Status:** Independent concept proposal · December 2026  
**Product area:** Assessment Guidance, results and portfolio workflows

---

## 0. Executive decision

**Proposal:** explore a result experience that traces customer-defined priorities through discovered assets and endpoints, executed tests, validation outcomes and next actions.

**Why XBOW:** customers can brief the platform with attack-surface guidance, priorities, attack strategy, source code, documentation, API specifications and credentials. XBOW then discovers the application surface, coordinates autonomous agents, validates findings and supports retesting. At portfolio scale, AEM adds target discovery and approval before testing.

The product question is whether customers can easily see what happened to the specific areas they asked XBOW to prioritise.

**Decision requested:** validate this need and data feasibility. Do not commit to a new coverage engine or scoring model before discovery.

## 1. Problem statement

A security team may prioritise a critical payment flow, authentication path, administrative function or API. The customer gives XBOW relevant context and guidance. The platform discovers a surface, chooses applicable tests and produces validated findings and other assessment results.

The customer then needs to connect their original intent to the outcome.

A priority may:
- map to one or more discovered endpoints;
- be in scope and tested;
- be tested without a validated finding;
- be only partially tested;
- remain untested due to scope, access, protection, support or execution constraints;
- fail to map clearly to discovered surface.

If these states are difficult to reconcile, users may overestimate coverage or spend time manually connecting guidance, maps, findings and reports.

### Job to be done

“When I ask XBOW to focus on a business-critical part of my application or portfolio, help me see what was discovered, tested and proven for that priority — and what still needs attention — so I can make a defensible security decision.”

## 2. Product opportunity

### Proposed concept: Priority-to-Proof

A new view or connected layer, not a replacement for existing assessment guidance, coverage maps or findings.

For each customer-defined priority, show:
1. Original priority and supporting context.
2. Related discovered assets, endpoints or functions.
3. Approved scope disposition.
4. Test execution disposition.
5. Validation outcome and linked evidence.
6. Known limitations and recommended next action.

### What this is not

- Not a claim that a customer priority can always be mapped automatically to an endpoint.
- Not a new vulnerability detector or validator.
- Not a new attack coverage score.
- Not a replacement for the existing Coverage Gap Map.
- Not an automatic scope-expansion mechanism.
- Not an assertion that “no finding” means “secure”.

## 3. Target users

| Persona | Main job | Decision supported |
|---|---|---|
| AppSec Lead | Ensure the highest-risk application areas receive appropriate assessment attention | Where is the evidence, and what remains unknown? |
| Security Engineer | Investigate why a priority was only partly tested | Which endpoint, auth context or constraint explains the disposition? |
| Security Programme Owner | Compare priorities across an application portfolio | Which assets or critical functions need follow-up? |
| Engineering Lead | Fix validated issues and verify remediation | What is proven, what should be fixed, and what can be retested? |

## 4. Product principles

1. **Evidence-led:** statuses are derived from authoritative product events, not inferred from a prompt or priority label.
2. **Explainable:** every disposition has a reason and a path to detail.
3. **Safe by default:** preserve approved scope, protected URLs and execution constraints.
4. **Non-deterministic aware:** represent partial, unknown and unmapped states explicitly.
5. **Portfolio scalable:** support an individual assessment first; aggregate later for AEM use cases.
6. **Composable:** connect to existing coverage, findings, reports, API and Jira workflows.

## 5. Proposed information architecture

### Priority summary

| Field | Purpose |
|---|---|
| Priority title | Human-readable customer intent |
| Source | Assessment Guidance card, API input or customer-defined priority |
| Business context | Why this area matters, if supplied |
| Asset / target references | Discovered assets associated with the priority |
| Endpoint / function references | Mapped discovered surface |
| Scope disposition | Attackable, Allow Visit, Blocked, outside scope or unknown |
| Test disposition | Tested, partial, not tested, not mapped |
| Validation outcome | Validated finding, informational, no finding validated, pending or unavailable |
| Evidence | Finding, trace, report or execution event references |
| Limitation reason | Access, auth, scope, protection, unsupported test, execution or mapping limitation |
| Next action | Review, adjust approved scope, supply context, investigate, remediate or retest |

### Disposition model

Keep the following dimensions distinct:

- **Mapping:** mapped / partially mapped / unmapped
- **Scope:** Attackable / Allow Visit / Blocked / outside scope / unknown
- **Execution:** tested / partially tested / not tested / unavailable
- **Validation:** validated finding / informational / no finding validated / pending / not applicable

A single badge must not collapse these dimensions into a misleading binary result.

## 6. Functional requirements

| ID | Requirement | Priority |
|---|---|---|
| P2P-01 | Preserve the customer-defined priority and its source | Must |
| P2P-02 | Link a priority to related discovered assets/endpoints where a reliable mapping exists | Must |
| P2P-03 | Show mapping confidence or unmapped state where association is uncertain | Must |
| P2P-04 | Display the effective approved scope for the related surface | Must |
| P2P-05 | Show whether related testing ran, partially ran or did not run | Must |
| P2P-06 | Link validated findings to exploit evidence, trace and remediation details | Must |
| P2P-07 | Distinguish “tested, no finding validated” from “not tested” | Must |
| P2P-08 | Explain material reasons for partial or missing test execution where available | Must |
| P2P-09 | Link to existing coverage-gap information and reports instead of duplicating them | Should |
| P2P-10 | Link remediation and retest outcomes to original findings | Should |
| P2P-11 | Aggregate priority dispositions across AEM-approved targets | Could |
| P2P-12 | Expose priority disposition through API or webhook for downstream workflows | Could |

## 7. User stories and acceptance criteria

### Story A — Track a critical priority

As an AppSec Lead, I want to see which discovered endpoints are associated with a priority I supplied so that I can confirm whether the intended area was considered.

**Acceptance criteria**
- The priority is shown with its original wording/source.
- Related endpoint links are shown only when mapping evidence exists.
- Unmapped or ambiguous associations are labelled explicitly.
- The customer can inspect the underlying discovered surface.

### Story B — Understand test disposition

As a Security Engineer, I want to know whether the mapped surface was tested and what constrained testing so that I can decide whether follow-up is needed.

**Acceptance criteria**
- Tested, partial, not tested and unknown are distinct states.
- Scope state is visible separately from execution state.
- Any known constraint links to the relevant configuration or execution detail.
- Unknown data is not silently counted as tested.

### Story C — Understand proof

As an AppSec Lead, I want to distinguish validated findings from other outcomes so that I can prioritise issues based on evidence.

**Acceptance criteria**
- Validated findings link to exploit, reproduction steps, impact, severity, mitigation and trace where available.
- Informational findings remain clearly separate.
- “No finding validated” is never described as proof of security.
- Evidence is traceable to the relevant assessment.

### Story D — Close the remediation loop

As an Engineering Lead, I want to see whether a validated finding was retested so that I can track remediation with evidence.

**Acceptance criteria**
- Retest records link to original finding identifiers.
- The retest outcome is displayed using authoritative product status.
- Unavailable or inconclusive evidence is not presented as a verified fix.
- Downstream ticket references are displayed where available.

## 8. MVP scope

### In
- One assessment / one asset.
- Customer-defined priorities already represented in assessment guidance or input.
- Manual or rule-assisted mapping to discovered endpoints only where evidence supports it.
- Scope and test disposition.
- Links to findings, trace, existing coverage information and report.
- Explicit unknown/unmapped states.

### Out
- Portfolio-wide priority scoring.
- Automatic mapping based on generative inference alone.
- New attack methods or validators.
- Auto-expansion of scope.
- New Jira workflow or ticket state management.
- Security posture score based on priority coverage.

## 9. Dependencies and ownership

| Domain | Partner | Product responsibility |
|---|---|---|
| Assessment guidance | Product / Engineering | Preserve source and customer intent |
| Discovery / asset mapping | Engineering / Security Research | Define mapping evidence and uncertainty |
| Scope and protected URLs | Engineering | Display authoritative scope disposition |
| Agent execution | Engineering / Research | Define what “tested” means from events |
| Validation and findings | Security Research / Engineering | Preserve independent proof semantics |
| AEM target inventory | Product / Engineering / Customer Success | Extend after single-assessment MVP |
| API / Jira | Integrations / Engineering | Define downstream references and event contract |
| UX and content | Design / Product | Make state distinctions understandable |
| Metrics | Product Analytics | Instrument without collecting sensitive payloads |

## 10. Risks and trade-offs

| Risk | Mitigation |
|---|---|
| Priority-to-endpoint mapping is unreliable | Show confidence and unmapped state; allow human review |
| “Tested” is mistaken for “secure” | Pair test disposition with validation outcome and explicit wording |
| Scope state is confused with execution | Use separate fields and visual encoding |
| Duplicates the existing Coverage Gap Map | Link to existing map; keep this view focused on customer priorities |
| AEM scale creates too much detail | Start with one assessment; progressively aggregate |
| Metrics reward breadth over quality | Track proof and unknowns separately; retain safety guardrails |
| Agent execution is non-deterministic | Preserve event/provenance references and avoid deterministic promises |

## 11. Open questions

- How are customer priority statements stored and versioned today?
- Can guidance cards be linked to endpoint IDs or discovered functions?
- Which agent events reliably indicate that a particular endpoint or priority was exercised?
- Can the product distinguish an attempted test from a meaningful completed test?
- How should multiple endpoints map to one priority?
- How should AEM aggregate an asset-level disposition?
- Which data is available via API and webhook today?
- What level of detail do AppSec leads need versus hands-on practitioners?

## 12. Definition of done

- Discovery validates a real customer problem.
- Product and Engineering define reliable mapping and execution semantics.
- Unknown and partial states are represented explicitly.
- No automatic scope expansion is introduced.
- Findings link to authoritative proof and retest records.
- Analytics and safety guardrails are in place.
- Usability testing confirms customers understand the difference between priority mapping, test execution and validation.
