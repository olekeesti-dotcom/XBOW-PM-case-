# Product Roadmap
## Priority-to-Proof — prove the product opportunity before scaling it

**Horizon:** Illustrative 90-day sequence  
**Status:** Proposal, not XBOW's actual roadmap or delivery commitment

## Strategy

Start with one assessment and a read-only experience. Validate whether customers need better traceability from assessment guidance to results. Extend to AEM only when the underlying semantics are reliable.

~~~mermaid
flowchart LR
 A["DISCOVER<br/>Validate pain + data"] --> B["MVP<br/>Single assessment"]
 B --> C["CONNECT<br/>Evidence + retest"]
 C --> D["SCALE<br/>AEM portfolio"]
~~~

## Phase 0 — Discovery (Weeks 1–2)

**Outcome:** evidence that the priority-to-proof problem exists and matters.

- Interview AppSec leads and hands-on security engineers.
- Review support issues related to scope, assessment guidance, incomplete testing and results interpretation.
- Observe how users track critical priorities today.
- Select a sample of historical assessments and manually map priority → discovered endpoint → execution evidence → finding / gap.
- Ask Engineering and Security Research what events reliably support a “tested” claim.
- Check whether existing Coverage Gap Map and reports already answer the customer question.

**Deliverables:** validated problem statement, user journey, data map, baseline and MVP decision.

**Gate:** stop or reframe if existing tools solve the need or the data cannot support trustworthy traceability.

## Phase 1 — MVP: Single-assessment Priority-to-Proof (Weeks 3–6)

**Outcome:** a user can see what happened to each priority in one assessment.

In scope:
- Priority source and original wording.
- Mapping to discovered endpoints where evidence exists.
- Scope disposition: Attackable / Allow Visit / Blocked / outside scope / unknown.
- Execution disposition: tested / partial / not tested / unknown.
- Validation outcome and deep links to findings/evidence.
- Explicit unmapped / unknown reasons.

Out of scope:
- New scanning or validation logic.
- Automatic scope changes.
- New portfolio-level scoring.
- New Jira workflow management.
- Generative inference presented as authoritative mapping.

**Gate:** users correctly interpret each status in usability tests; source events and mapping semantics are agreed.

## Phase 2 — Close the evidence loop (Weeks 7–10)

**Outcome:** users can move from priority to proof and remediation.

- Add finding evidence, exploit trace and mitigation links.
- Connect retest records to original findings.
- Show report references and relevant scope context.
- Add downstream Jira/API references where existing integration data supports them.
- Improve explanations for informational and unknown states.

**Gate:** no increase in incorrect “secure / fully covered” assumptions; users can explain what proof supports each disposition.

## Phase 3 — AEM portfolio extension (Weeks 11–13)

**Outcome:** security programme owners can understand priority disposition across an approved target portfolio.

- Aggregate priority states by approved asset.
- Show assets discovered but awaiting approval separately from approved assets.
- Preserve drill-down to the assessment and endpoint evidence.
- Highlight high-priority unknown or partial areas.
- Use stable rules for deduplication and freshness.

**Gate:** portfolio aggregation reconciles exactly with asset-level records and never counts unapproved targets as tested.

## Prioritisation framework

For each opportunity, score:
- Impact (1–5)
- Frequency (1–5)
- Confidence (1–5)
- Effort (1–5)

Opportunity score = Impact × Frequency × Confidence ÷ Effort

Safety risk is a separate veto, not just a score penalty.

| Opportunity | Impact | Frequency | Confidence | Effort | Indicative score | Priority |
|---|---:|---:|---:|---:|---:|---|
| Single-assessment priority mapping | 5 | 4 | 3 | 2 | 30.0 | MVP |
| Link mapped items to execution evidence | 5 | 3 | 3 | 3 | 15.0 | MVP / Phase 2 |
| Finding-to-retest lineage | 4 | 3 | 4 | 2 | 24.0 | Phase 2 |
| AEM portfolio aggregation | 5 | 3 | 2 | 5 | 6.0 | Phase 3 |
| AI-generated priority mapping without human confirmation | 3 | 2 | 1 | 5 | 1.2 | Do not build in MVP |

Scores are illustrative assumptions, not validated customer data or engineering estimates.

## Dependencies

- Assessment Guidance source and versioning
- Asset / endpoint discovery references
- Scope and protected URL source of truth
- Agent execution event taxonomy
- Finding validation and evidence links
- Retest and report references
- AEM approval and portfolio identity
- Jira/API permissions and integration data
- Product Analytics event definitions

## Roadmap risks

- **Weak mapping confidence:** show unmapped state; do not infer.
- **Insufficient execution event granularity:** start with a coarser assessment-level disposition.
- **AEM complexity:** defer portfolio aggregation.
- **Duplicate coverage surfaces:** integrate with existing Coverage Gap Map.
- **Metric gaming:** separate traceability from tested coverage and validation.
- **Safety regression:** no feature in this roadmap automatically expands scope or relaxes protections.
