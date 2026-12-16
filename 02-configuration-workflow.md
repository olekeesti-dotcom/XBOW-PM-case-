# Experience Design
## From customer priority to verified proof

**Artifact:** User journey and conceptual information architecture  
**Status:** Independent proposal · December 2026

## 1. Experience premise

XBOW accepts context and guidance, discovers an application surface, coordinates autonomous agents, validates findings and supports remediation retests.

The experience challenge is to preserve customer intent through that process.

The proposed Priority-to-Proof View makes the relationship visible:

**What I prioritised → what XBOW discovered → what was in scope → what was tested → what was validated → what happens next.**

## 2. End-to-end journey

~~~mermaid
flowchart TD
 A["1. BRIEF<br/>Priorities · API specs<br/>Source · Documentation"] --> B["2. DISCOVER<br/>Assets · Endpoints<br/>Auth flows"]
 B --> C["3. APPROVE<br/>Target list · Scope<br/>Protected URLs"]
 C --> D["4. EXECUTE<br/>Autonomous agents<br/>Parallel testing"]
 D --> E["5. VALIDATE<br/>Independent proof<br/>Findings / informational"]
 E --> F["6. EXPLAIN<br/>Priority-to-Proof<br/>Coverage gaps"]
 F --> G["7. ACT<br/>Fix · Retest<br/>Jira / API"]
~~~

## 3. Example: a critical payment flow

**Scenario:** A security team provides an API specification and identifies the payment authorisation flow as a high-priority area. The application uses a web frontend, a separate API host and an external payment provider.

### Before the assessment

The customer supplies context and guidance:
- Priority: payment authorisation and transaction state changes.
- API specification: relevant routes and request schemas.
- Authentication: approved test-user context.
- Scope: approved application and API domains; external provider treated according to the customer's authorised scope.
- Safety: protected production-sensitive endpoints and execution constraints.

### During the assessment

XBOW discovers endpoints, maps the application and coordinates testing. The product should preserve enough provenance to connect discovered surface with the priority where the association is reliable.

### After the assessment

The proposed view might show:

| Customer priority | Discovered surface | Scope | Test disposition | Validation |
|---|---|---|---|---|
| Payment authorisation | 3 endpoints | Attackable | Tested | Validated finding |
| Refund workflow | 2 endpoints | Attackable | Partial | Known execution limitation |
| Provider redirect | External host | Allow Visit | Not attacked | Not applicable |
| Admin settlement route | No reliable mapping | Unknown | Not mapped | Unknown |

All names and states are **synthetic example data**. They are not XBOW product output, customer information or real findings.

## 4. Proposed screen: Priority-to-Proof

### Summary header
- Asset / assessment
- Assessment type
- Assessment lifecycle state
- Count of priorities: validated finding / tested no finding / partial / not tested / unmapped
- Link to existing Coverage Gap Map and report

### Priority table

| Priority | Mapped surface | Scope | Test | Outcome | Next action |
|---|---|---|---|---|---|
| Payment authorisation | 3 endpoints | Attackable | Tested | 1 validated | Review finding |
| Refund workflow | 2 endpoints | Attackable | Partial | Limitation | Investigate |
| Identity provider | 1 host | Allow Visit | Not attacked | N/A | No action |
| Admin settlement | Unmapped | Unknown | Unknown | Unknown | Review mapping |

The table is a concept, not a proposal to expose raw attack details to every role. Sensitive evidence should remain behind existing permissions and finding detail views.

## 5. Status language

Use separate columns rather than one composite colour:

**Mapping**
- Mapped
- Partially mapped
- Unmapped

**Scope**
- Attackable
- Allow Visit
- Blocked
- Outside scope
- Unknown

**Test disposition**
- Tested
- Partial
- Not tested
- Not available

**Validation**
- Validated finding
- Informational
- No finding validated
- Pending / unavailable
- Not applicable

The user must never interpret “No finding validated” as “the area is secure.”

## 6. Progressive disclosure

The top-level table answers “what happened to each priority?”

Selecting a row opens details:
1. Original customer priority / guidance source.
2. Related discovered endpoints and mapping reason.
3. Effective scope and protected URL state.
4. Relevant testing events or evidence references.
5. Findings, severity, exploit proof and mitigation where authorised.
6. Known gaps and recommended next action.

Keep low-level agent traces and technical evidence one level deeper. Security engineers need detail; security leaders need a clear decision summary.

## 7. AEM / portfolio extension

Do not start with a portfolio-wide dashboard. Once the single-assessment experience is validated, extend the same semantics to AEM:

- AEM discovers an external application estate.
- The customer approves the target list before testing.
- Each approved asset receives one or more assessments.
- The portfolio view aggregates priority dispositions by asset.
- The user can drill down to the asset, assessment, endpoint and finding.

AEM aggregation must preserve asset-level provenance. An application with unknown or partial priority coverage must not be counted as fully covered.

## 8. Usability test

Give a participant the synthetic payment-flow example and ask:

1. Which customer priority has a validated finding?
2. Was the refund workflow fully tested?
3. Is the external provider actively attacked?
4. What can you conclude about the admin settlement route?
5. Which action should happen first?

Measure correctness, time to decision, confidence, false assumptions about “tested” and “secure”, and ability to find underlying evidence.

The key usability result is not whether users like the table. It is whether they make more accurate decisions.
