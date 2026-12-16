# System Behaviour & Data Contract
## Product semantics before implementation

**Audience:** Product, Engineering, Design, Security Research, Product Analytics  
**Status:** Conceptual interface contract — not an XBOW API schema

## 1. Why this matters

Priority-to-Proof crosses multiple product domains: customer guidance, discovered surface, approved scope, autonomous execution, validation, findings, retests and integrations.

A PM should not jump straight to a database or API design. First define:
- what the customer needs to understand;
- what each state means;
- which system is authoritative;
- how stale, missing or contradictory data is represented;
- which data must never be exposed.

## 2. Conceptual system map

~~~mermaid
flowchart TD
  U["Security team"] --> UI["Priority-to-Proof experience"]
  UI --> G["Assessment Guidance<br/>priority and context"]
  UI --> D["Discovery<br/>assets and endpoints"]
  UI --> S["Scope / protection<br/>approved boundary"]
  UI --> E["Agent execution<br/>test events"]
  UI --> V["Validation<br/>finding proof"]
  UI --> R["Findings / reports / retests"]
  UI --> I["API / webhooks / Jira"]
  G --> M["Priority disposition model"]
  D --> M
  S --> M
  E --> M
  V --> M
  R --> M
  I --> M
  M --> UI
~~~

This is a conceptual responsibility map. It does not claim to describe XBOW's internal microservices or data architecture.

## 3. Domain model

| Entity | Product meaning | Example reference |
|---|---|---|
| Priority | Customer-defined area or risk focus | Priority ID / guidance source |
| Asset | Application or API in an organisation's inventory | Asset ID |
| Target | Approved target within an assessment or AEM engagement | Target ID |
| Endpoint | Discovered or customer-specified application/API surface | Endpoint ID / URL reference |
| Scope rule | Attackable, Allow Visit, Blocked or protected designation | Rule ID / configuration version |
| Assessment | Comprehensive assessment or retest | Assessment ID |
| Execution event | Relevant test attempt, interruption or completion event | Event ID / timestamp |
| Validation result | Authoritative finding classification and proof | Finding ID / validation state |
| Retest | Follow-up assessment linked to selected findings | Retest / assessment ID |
| Work item | Jira issue or downstream ticket reference | External issue key |
| Report | Point-in-time report and its assessment scope | Report ID / generated timestamp |

## 4. Proposed data contract

The shape below is illustrative. It is intended to start an Engineering conversation, not prescribe the actual API.

~~~json
{
  "priority_id": "priority-payment-authorisation",
  "source": {
    "type": "assessment-guidance",
    "reference": "guidance-reference",
    "version": "guidance-version"
  },
  "title": "Payment authorisation",
  "criticality": "customer_defined_high",
  "asset_id": "asset-example",
  "mappings": [
    {
      "endpoint_reference": "endpoint-example-1",
      "mapping_state": "mapped",
      "mapping_basis": "customer_spec_and_discovery"
    }
  ],
  "scope": {
    "state": "attackable",
    "configuration_reference": "scope-config-version"
  },
  "execution": {
    "state": "tested",
    "assessment_id": "assessment-example",
    "event_references": ["event-example-1"]
  },
  "validation": {
    "state": "validated-finding",
    "finding_references": ["finding-example-1"]
  },
  "limitations": [],
  "next_action": {
    "type": "review-finding",
    "reference": "finding-example-1"
  },
  "freshness": {
    "source_updated_at": "2026-12-16T10:00:00Z",
    "computed_at": "2026-12-16T10:02:00Z"
  }
}
~~~

All identifiers and values are synthetic placeholders.

## 5. Data and state rules

### A. Provenance
Every displayed fact should identify its source and timestamp. If data comes from a different assessment or an older report, the interface must say so.

### B. Mapping
A priority-to-endpoint association may come from:
- a customer-specified endpoint;
- an API specification;
- a known discovery reference;
- a human-reviewed association.

Semantic similarity alone must not create an authoritative mapping. AI may suggest a candidate association, but the product should show its basis and request review when confidence is insufficient.

### C. Execution
A discovered endpoint or configured endpoint is not automatically a tested endpoint. Engineering and Security Research must define the event or evidence that supports a “tested” disposition.

### D. Validation
Use the existing finding classification and validation source of truth. Do not invent a second validator or reinterpret an informational finding as a validated vulnerability.

### E. Integrations
If an associated Jira issue exists, show the external reference and the latest known synchronisation time. Jira workflow state and technical retest outcome are separate facts.

## 6. Freshness and failure behaviour

| Situation | Product behaviour |
|---|---|
| Execution events delayed | Show “Updating” or “Unknown”; never infer tested |
| Scope snapshot unavailable | Show “Scope unavailable” and link to source assessment |
| Priority mapping ambiguous | Show “Needs review” |
| Finding validation pending | Show “Pending validation” if supported by source |
| Jira sync delayed | Show last sync time; do not imply ticket status is current |
| Report scope differs from assessment | Explain the report's selected assessment scope |
| Historical data predates feature | Show “Not available for this assessment” |

## 7. Security and privacy

- Never place passwords, API tokens, cookies, auth headers or raw secrets in the view model.
- Do not use private source code or exploit payloads as analytics properties.
- Follow existing asset and assessment permissions for every deep link.
- Do not expose one customer's priority or evidence to another tenant.
- Use minimal metadata for aggregate analytics.
- Keep sensitive evidence in existing authorised finding views.

## 8. Questions for Engineering

1. What is the authoritative source for Assessment Guidance and its version?
2. Can guidance priorities be referenced independently from free-form text?
3. What is the smallest reliable execution event that supports an endpoint-level “tested” claim?
4. Can execution events be linked to endpoint IDs and applicable attack methods?
5. How are protected URLs and scope changes versioned?
6. Which validation state and evidence references are available to the customer?
7. What API/webhook payloads can support this view without leaking sensitive details?
8. How should stale or missing data affect the UI and metrics?

The PM should leave this session with a confirmed source-of-truth map, not an invented architecture.
