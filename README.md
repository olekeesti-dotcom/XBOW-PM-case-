# XBOW Core — From Priority to Proof

### An independent Product Management case study by Oleksii Sanakuiev
**AI-native security · Product strategy · Technical workflows · Evidence-led decisions**  
*December 2026*

> **The product question**
>
> When a security team tells XBOW what matters most, how can it clearly show what the agents actually tested, what was proven, and what remains unknown?

<sub>Independent portfolio concept based on public XBOW product materials. Not commercial work for, affiliated with, or endorsed by XBOW.</sub>

---

## Executive view

| | |
|---|---|
| **Product area** | Assessment Guidance → discovery → autonomous testing → validation → findings / retest |
| **Primary users** | AppSec leads, security engineers, security programme owners |
| **Customer context** | One asset or a portfolio managed through Autonomous Exposure Management (AEM) |
| **Opportunity** | Make customer-defined priorities traceable to discovered attack surface, executed tests, validated findings and known gaps |
| **Proposed concept** | **Priority-to-Proof View** — an evidence-linked view from what the customer prioritised to what XBOW actually established |
| **Expected outcome** | Better assessment decisions, less interpretation effort and fewer false assumptions about untested areas |

## 01 — Why this is specific to XBOW

XBOW is not a conventional dashboard wrapped around a scanner. Its public product story describes an autonomous offensive-security workflow:

**Learn → Map → Coordinate → Attack → Validate → Retest.**

Customers can provide source code, documentation, credentials, API specifications and assessment guidance. XBOW maps applications, endpoints and authentication flows, coordinates agents, attacks in parallel, validates exploitability and supports retesting fixes.

That creates an important product challenge: **the customer's intent must survive a complex, partially non-deterministic execution process and remain understandable in the final evidence.**

## 02 — The opportunity

XBOW already has:
- Assessment Guidance for attack surface, priorities, attack strategy and validation.
- Configuration checks, authentication setup and explicit Attackable / Allow Visit / Blocked scope rules.
- Coverage information, findings with evidence and traces, retesting and reports.
- AEM for portfolio-scale discovery and approved target lists.
- API, webhooks and Jira integration for downstream workflows.

The proposal is not to recreate these capabilities.

The opportunity explored here is to connect them around a question customers care about:

**“We told XBOW these areas were critical. What happened to each one?”**

A priority may map to multiple discovered endpoints. Some endpoints may be out of scope, unreachable, unsupported, protected or only partially exercised. A validated finding is different from a test that ran but produced no validated exploit. Those distinctions should be explicit.

## 03 — Product thesis: Priority-to-Proof

A proposed result experience that maps each customer-defined priority to its path through the assessment:

~~~mermaid
flowchart LR
  A["CUSTOMER INTENT<br/>Priorities · API specs<br/>Guidance · Scope"] --> B["DISCOVERED SURFACE<br/>Assets · Endpoints<br/>Auth contexts"]
  B --> C["EXECUTED TESTING<br/>Methods · Attempts<br/>Constraints"]
  C --> D["VALIDATION<br/>Exploit evidence<br/>Independent verdict"]
  D --> E["CUSTOMER ACTION<br/>Finding · Retest<br/>Jira · API"]
~~~

For every priority, the user should be able to understand:
1. What they asked XBOW to focus on.
2. Which discovered assets/endpoints were associated with it.
3. Whether those surfaces were in scope and actually tested.
4. What the validation process established.
5. What remains unknown or requires action.

## 04 — A critical product distinction

Do not reduce the outcome to a simplistic coverage percentage or green/red badge.

| Status in the proposed view | What it means |
|---|---|
| **Validated finding** | XBOW confirmed an exploitable vulnerability and provides evidence |
| **Tested — no finding validated** | Testing was performed, but no exploitable finding was validated in that tested context |
| **Partial / constrained** | Some relevant testing occurred, but a documented limitation remains |
| **Not tested** | No relevant test was performed; show the reason |
| **Not mapped** | The customer priority could not be reliably associated with discovered surface |

“Tested — no finding validated” must never be phrased as “secure”. A missing or untested area must never be silently counted as covered.

## 05 — Work included in this case study

| Product craft | Artifact |
|---|---|
| Executive product narrative | [Executive brief](./00-executive-brief.md) |
| Problem discovery, assumptions and prioritisation | [Discovery plan](./06-discovery-and-prioritisation.md) |
| Requirements and trade-offs | [PRD](./01-product-requirements.md) |
| Journey and information architecture | [Workflow](./02-configuration-workflow.md) |
| Evidence states, validation logic and edge cases | [Validation catalogue](./03-validation-rules-and-edge-cases.md) |
| Metrics and guardrails | [Measurement plan](./04-success-metrics.md) |
| Prioritised delivery strategy | [Roadmap](./05-roadmap.md) |
| System boundaries and data model | [System model](./08-system-behaviour-and-data-contract.md) |
| Experiment and rollout | [Experiment plan](./07-experiment-and-launch-plan.md) |
| Interview-ready narrative | [Case walkthrough](./09-interview-walkthrough.md) |
| Visual concept | [Prototype](./prototype/priority-to-proof.html) |

## 06 — Success

**Primary outcome:** increase the share of customer-defined critical priorities that have a clear, evidence-backed assessment disposition.

Supporting measures:
- Priority traceability rate
- Time to understand a priority's disposition
- Critical priority areas left unknown / unmapped
- Support contacts about coverage and assessment interpretation
- Customer comprehension of the difference between tested, validated and untested

Guardrails:
- No out-of-scope testing
- No unsupported claim of complete coverage
- No confusion between “no finding validated” and “secure”
- No loss of finding evidence or validation provenance
- No leakage of credentials, source code or sensitive assessment context

## 07 — Product principles

- **Intent must be traceable:** preserve the customer's stated priorities and approved scope.
- **Proof over probability:** distinguish validated exploits from informational signals.
- **Unknown is a valid state:** do not manufacture completeness.
- **Safety is a product requirement:** never silently broaden scope or relax protections.
- **Evidence should travel:** preserve the path from assessment to finding, report, retest and downstream ticket.
- **Build on the platform:** connect existing capabilities before proposing new infrastructure.

## Sources

Public XBOW materials reviewed **16 December 2026**:
- [XBOW platform](https://xbow.com/platform)
- [Autonomous Exposure Management](https://xbow.com/platform/autonomous-exposure-management)
- [Provide asset context and assessment guidance](https://docs.xbow.com/console/how-to/provide-asset-context/)
- [Security expert introduction](https://docs.xbow.com/console/get-started/security-expert-introduction/)
- [Console quickstart](https://docs.xbow.com/console/get-started/console-quickstart/)
- [Scope configuration](https://docs.xbow.com/console/reference/scope-configuration/)
- [Interpreting results](https://docs.xbow.com/console/guidance/interpreting-results/)
- [Retesting findings](https://docs.xbow.com/console/how-to/retest-findings/)
- [API and integrations](https://xbow.com/api)
- [Automate assessments and notifications, including Jira](https://docs.xbow.com/console/organization-admin/automate-events/)

**Evidence discipline:** This is an independent concept, not a claim about XBOW's internal roadmap, customer research, architecture or measured results. Assumptions are labelled and require validation.
