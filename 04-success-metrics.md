# Product Measurement
## Do customer priorities reach evidence-backed outcomes?

**Status:** Proposed metrics framework · No XBOW internal analytics available

## 1. Desired outcome

Help security teams determine what happened to each customer-defined critical priority, make a more accurate security decision and take the appropriate next action.

## 2. North-star candidate

### Priority Traceability Rate

**Definition:** Percentage of customer-defined priority items with a reliable, reviewable disposition across mapping, scope, execution and validation.

A disposition can be:
- validated finding;
- tested — no finding validated;
- partial / constrained;
- not tested with a known reason;
- unmapped / unknown.

**Important:** The metric measures traceability, not security or vulnerability coverage. A priority with a known “not tested” status can be traceable while still requiring follow-up.

Formula:

Priority Traceability Rate = priorities with a reliable disposition / total customer-defined priorities

Only count a priority as traceable if the disposition is supported by authoritative references and the status is not stale or inferred.

## 3. Supporting metrics

| Metric | Definition | What it tells us |
|---|---|---|
| Priority mapping rate | Priorities linked to one or more discovered surface references / total priorities | Whether customer intent can be connected to the mapped application |
| Critical priority unknown rate | Critical priorities with unmapped or unknown disposition / total critical priorities | Where customers still lack an answer |
| Time to priority disposition | Median time from results available to a user opening a supported disposition | How quickly the product helps users understand outcomes |
| Evidence drill-down rate | Priority rows that lead to a finding, trace, coverage reference or documented limitation | Whether summaries connect to useful evidence |
| Support contacts per 100 assessments | Scope, coverage or priority-interpretation tickets / assessments × 100 | Whether friction is reducing |
| Priority follow-up rate | Priorities with a customer action (review, scope update, remediation or retest) | Whether the view supports meaningful action |

## 4. Guardrail metrics

| Guardrail | Why it matters |
|---|---|
| Out-of-scope testing incidents | Scope boundaries are a hard product safety requirement |
| False “tested” classifications | Avoid representing an attempt or discovery as meaningful test completion |
| False “fully covered” interpretation | Avoid overclaiming on partial or unknown data |
| Confusion: no finding = secure | Prevent false confidence |
| Validated vs informational confusion | Preserve the product's proof standard |
| Credential / secret exposure | Protect customer data |
| Incorrect Jira / retest linkage | Preserve remediation traceability |

## 5. Instrumentation plan

Suggested events (conceptual; agree with Analytics and Engineering before implementation):

| Event | Safe properties |
|---|---|
| priority_view_opened | assessment_type, user_role, priority_count |
| priority_item_opened | priority_category, mapping_state |
| priority_mapping_viewed | mapped_endpoint_count, mapping_state |
| scope_disposition_viewed | attackable_count, allow_visit_count, blocked_count |
| execution_disposition_viewed | tested_count, partial_count, not_tested_count |
| validation_evidence_opened | validation_class, evidence_type |
| coverage_gap_opened | gap_category, source_freshness |
| priority_action_selected | action_type |
| retest_link_opened | selected_finding_count |
| jira_reference_opened | ticket_state_category |

Do not collect raw target URLs, credentials, tokens, exploit payloads, private source code or sensitive API request bodies as analytics properties.

## 6. Baseline plan

Before setting numerical targets:
1. Align what “priority”, “mapped”, “tested” and “disposition” mean.
2. Establish whether source events can support those definitions.
3. Review recent assessment and support data, segmented by account type and assessment type.
4. Sample priority statements and map them manually to endpoint and evidence records.
5. Measure the current time and error rate for users answering the core questions.

## 7. Experiment targets — illustrative only

Once the baseline and sample sizes are known, consider:
- 10 percentage-point improvement in priority traceability.
- 15% relative reduction in time to understand a critical priority's outcome.
- 10% relative reduction in support contacts related to scope/coverage interpretation.

These are discussion targets, not XBOW forecasts or achieved results.

## 8. Decision rule

Expand rollout only if:
- priority dispositions are based on reliable source data;
- users interpret the difference between tested, validated and unknown correctly;
- time-to-answer or support burden improves;
- safety, privacy and validation guardrails remain within agreed limits.

A higher traceability score is not success if it is achieved by converting unknown items into misleading “covered” states.
