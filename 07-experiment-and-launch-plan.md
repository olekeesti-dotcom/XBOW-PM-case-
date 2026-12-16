# Experiment & Launch Plan
## Test decision quality, not dashboard engagement

**Status:** Proposed experiment · Not run

## 1. Hypothesis

If security teams can trace a customer-defined priority through mapping, approved scope, test execution and validation evidence, they will identify what was and was not established more accurately and with less effort.

## 2. Prototype experiment

### Design

Use a clickable prototype with synthetic data based on a realistic web application and API assessment.

Compare:
- **Baseline:** information distributed across existing documented concepts, represented without inventing unavailable product behaviour.
- **Concept:** proposed Priority-to-Proof View using the same underlying facts.

The experiment tests comprehension and workflow clarity, not the detection accuracy of XBOW's AI agents.

### Participants

- Round 1: 5–7 security practitioners.
- Iterate based on observed errors.
- Round 2: 5–7 different practitioners if the first round identifies significant usability issues.

This sample is suitable for formative usability work, not statistical proof of broad business impact.

### Tasks

1. Identify which business-critical priority has a validated finding.
2. Explain whether the refund flow was fully tested.
3. Determine whether the identity provider was actively attacked.
4. Identify what remains unknown about the admin settlement path.
5. Open the evidence for one validated finding.
6. Explain the next action and how a fix would be verified.

### Measures

- Task success and error rate.
- Time to reach a correct interpretation.
- Incorrect claims that an area is covered or secure.
- Ability to find authoritative evidence.
- Number of navigation/context switches.
- User confidence, compared with correctness.

Do not treat confidence as success when the interpretation is wrong.

## 3. Success criteria

**Proceed to technical discovery if:**
- participants correctly distinguish mapping, scope, execution and validation;
- they identify unknown and partial areas without moderator hints;
- they can reach the relevant proof;
- the concept improves task accuracy or reduces interpretation time;
- no high-severity false-confidence issue is introduced.

**Iterate if:**
- mapping is understood but test disposition is unclear;
- users confuse Allow Visit with Attackable;
- summary language overstates what the agents proved;
- information is useful but is duplicated from existing screens.

**Stop if:**
- the current experience already supports the tasks;
- required event data is unavailable;
- the concept encourages overconfident coverage claims.

## 4. Production evaluation

After an MVP, compare treatment with baseline using agreed cohorts and guardrails.

Primary:
- Priority Traceability Rate.
- Time to understand a priority's outcome.
- Critical priority unknown rate.

Secondary:
- Evidence drill-down rate.
- Priority follow-up rate.
- Scope / coverage support contacts per 100 assessments.

Guardrails:
- Out-of-scope actions.
- False-tested classifications.
- Confusion between no finding and secure.
- Validated / informational confusion.
- Credential or source-code exposure.
- Incorrect retest or Jira linkage.

## 5. Rollout stages

### Stage 0 — Internal validation
- Synthetic scenarios covering mapping, scope, auth, partial execution, validation and retest.
- Confirm source of truth for every displayed state.
- Security review of access control, data minimisation and scope semantics.

### Stage 1 — Design partner beta
- Small cohort of customers with recurring assessments and explicit priorities.
- Read-only view; no ability to change scope.
- Structured feedback and observed task testing.

### Stage 2 — Controlled expansion
- Expand by account cohort only after quality and guardrail review.
- Monitor mapping errors, unknown states and interpretation failures.
- Retain links to existing detailed surfaces.

### Stage 3 — General availability
- Update documentation and Customer Success playbooks.
- Explain the meaning and limits of each state.
- Review impact after 2 and 6 weeks.

### Stage 4 — AEM extension decision
- Reconcile asset-level states to portfolio totals.
- Require explicit approval state for target inventory.
- Keep unknown and awaiting-approval assets outside any tested count.

## 6. Pause / rollback criteria

Pause immediately if:
- the view indicates active testing outside approved scope;
- an untested priority is displayed as covered;
- a result is presented as secure solely because no finding was validated;
- sensitive credentials or customer source material are exposed;
- the view links findings to the wrong assessment or retest;
- status freshness is too poor to support a reliable decision.

## 7. Post-launch review

At the end of the measurement window, ask:
1. Did users get a more accurate answer?
2. Which role benefited most?
3. What remains unmapped or unknown, and why?
4. Did support effort fall?
5. Did we introduce any false confidence or safety risk?
6. Should we expand, revise, simplify or remove the feature?

**The launch decision is a learning milestone, not the end of product ownership.**
