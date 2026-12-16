# Discovery & Prioritisation
## Validate the gap before designing the solution

**Status:** Proposed discovery plan · Independent portfolio case study

## 1. Discovery objective

Validate whether customers have difficulty connecting the priorities they provide to XBOW with the discovered surface, actual test execution, validated findings and known limitations.

The goal is not to prove that Priority-to-Proof is a good idea. It is to find:
- whether the problem exists;
- which user role feels it;
- how often it happens;
- what it costs in time, decisions or support;
- whether an improved existing view would solve it better than a new one.

## 2. Opportunity tree

~~~mermaid
flowchart TD
  O["OUTCOME<br/>Confident, evidence-based security decisions"]
  O --> A["Know whether critical areas were considered"]
  O --> B["Understand what was actually tested"]
  O --> C["Trust the validation outcome"]
  O --> D["Move from proof to action"]
  A --> A1["Priority-to-surface mapping"]
  B --> B1["Scope and execution disposition"]
  B --> B2["Partial / untested reasons"]
  C --> C1["Validated vs informational"]
  C --> C2["Evidence and agent trace"]
  D --> D1["Finding → remediation"]
  D --> D2["Retest → Jira / API"]
  A1 --> S["Priority-to-Proof View"]
  B1 --> S
  B2 --> S
  C1 --> S
  C2 --> S
  D1 --> S
  D2 --> S
~~~

This is a working opportunity tree, not a result of completed customer interviews.

## 3. Assumption map

| Assumption | Importance if false | Current confidence | Cheapest useful test |
|---|---|---|---|
| Customers cannot easily connect priority guidance to assessment outcomes | High | Low | Observe recent assessment-review workflow |
| This problem occurs frequently | High | Low | Support-ticket and assessment sample analysis |
| Existing coverage and result views do not fully answer the priority question | High | Low | Comparative usability test |
| Relevant mapping and execution events are available | High | Low | Engineering data feasibility session |
| Users benefit from a priority-level summary | Medium | Low | Clickable prototype |
| The experience can be extended to AEM without misleading aggregation | Medium | Low | Portfolio data model review |

Test the highest-risk assumptions first: problem frequency, existing product coverage and event availability.

## 4. Research plan

### Participants

Proposed sample:
- 4–5 Application Security Leads / programme owners.
- 4–5 hands-on Security Engineers.
- 2–3 Customer Success / Support team members.

These are recruitment targets, not interviews already completed.

### Interview prompts

Ask about actual recent behaviour before showing the concept.

1. Think about the last assessment where you supplied priorities or special guidance. What were you most concerned about?
2. After results arrived, how did you check whether those priorities had been addressed?
3. How did you determine which endpoints or flows were tested?
4. Tell me about a time a priority was only partly covered or not tested.
5. How did you know whether the issue was scope, authentication, asset stability, protection or test support?
6. What evidence did you need to explain the result to an engineering team or leadership?
7. Did you need to move information into Jira, a report or another system?
8. What did you have to reconstruct manually?
9. How often does this happen and what is the consequence?
10. What would you change about the workflow?

Avoid leading questions such as “Would a Priority-to-Proof dashboard be useful?”

### Evidence to collect

- Customer's original priority / guidance.
- Discovered endpoints or assets associated with it.
- Scope state and configuration warnings.
- Evidence that testing actually ran.
- Finding validation state.
- Coverage gap or limitation reason.
- Customer time spent locating this information.
- Follow-up action or support request.

## 5. Research synthesis

Cluster observations by customer outcome, not requested feature.

| Observation | Possible opportunity | Alternative to consider |
|---|---|---|
| Customer cannot find which endpoints relate to a priority | Priority-to-surface traceability | Improve Assessment Guidance endpoint references |
| Customer can see endpoints but not whether tests ran | Execution disposition | Improve assessment event timeline |
| Customer sees a result but not why testing was limited | Constraint explanation | Improve existing Coverage Gap Map |
| User can locate all data but navigates too many places | Information continuity | Deep links / improved IA instead of a new page |
| Current experience already answers the question | No meaningful gap | Do not build |

## 6. Prioritisation

Use RICE-style reasoning for feature opportunities, but keep safety risk as a separate veto.

**Opportunity score = Reach × Impact × Confidence ÷ Effort**

Rate each input on a 1–5 scale for discussion. These scores are illustrative pre-discovery assumptions.

| Opportunity | Reach | Impact | Confidence | Effort | Score | Initial view |
|---|---:|---:|---:|---:|---:|---|
| Show priority-to-endpoint references | 4 | 5 | 3 | 2 | 30.0 | Explore first |
| Show test disposition per priority | 4 | 5 | 2 | 3 | 13.3 | Validate event feasibility |
| Link validated finding evidence | 4 | 4 | 4 | 2 | 32.0 | Reuse existing detail |
| Aggregate AEM portfolio priorities | 3 | 5 | 2 | 5 | 6.0 | Defer |
| AI infers authoritative coverage without review | 3 | 3 | 1 | 5 | 1.8 | Do not build |

The high score for evidence links does not mean building a new evidence system; use existing findings and trace data if possible.

## 7. Build / no-build gate

Proceed to prototype only if:
- more than one user role reports the same problem independently;
- observed workflows show meaningful time or decision cost;
- the current Coverage Gap Map / findings / reports do not fully solve the specific priority question;
- Engineering confirms sufficient provenance for a defensible disposition;
- the read-only concept can be tested without changing scope or execution.

Stop or reframe if the current product already solves the job or the underlying data is not reliable enough.

## 8. Product leadership demonstrated

- Discovery before solution.
- Jobs-to-be-done and opportunity mapping.
- Explicit assumptions and confidence.
- Transparent prioritisation.
- Willingness to stop work when evidence is weak.
- Cross-functional problem framing across Product, Engineering, Security Research and Customer Success.
