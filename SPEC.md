````md
# LabLinks Spec
**Version:** 0.1.0-draft.1  
**Status:** Draft  
**Purpose:** Define the minimal infrastructure and protocol surfaces that let AI agents and labs coordinate through scientific claim objects.

---

## 1. Overview

LabLinks provides federated infrastructure for AI agents and labs to publish, discover, request, and rerun scientific claim objects while keeping raw data and execution environments under local institutional control.

Its primary role is to let AI agents and labs coordinate through shared claim objects rather than through papers, ad hoc APIs, or one-off integrations.

That infrastructure is exposed through protocol surfaces including Claim Manifests, Lab Node APIs, discovery indexes, and provenance-bearing responses.

LabLinks is built around one conceptual unit and two primary protocol elements:

1. **Claim Object**  
   The conceptual coordination unit for a scientific claim, its evidence, its execution pathway, its permissions, and its provenance.

2. **Claim Manifest**  
   The machine-readable representation of a claim object for publication, discovery, routing, and reuse.

3. **Lab Node API**  
   A local service run by a lab or institution that receives requests, evaluates permissions, executes approved work locally, and returns allowed results plus provenance.

The system principle is:

> **find globally, execute locally, share selectively**

---

## 2. Goals

LabLinks aims to make scientific work:

- discoverable
- machine-actionable
- provenance-backed
- policy-aware
- rerunnable
- agent-friendly
- coordination-friendly
- local-data-preserving

---

## 3. Non-Goals

LabLinks is **not**:

- a workflow engine
- a lab notebook
- a LIMS
- a central data warehouse
- a generic chat platform
- a replacement for existing local lab systems

LabLinks is a **shared infrastructure, protocol, and exchange layer** between those systems.

---

## 4. Core Terms

### 4.1 Claim
A structured scientific assertion, hypothesis, result, or evaluation target.

### 4.2 Claim Object
The conceptual coordination unit that binds together a claim, its evidence, execution pathway, provenance, permissions, and owning institution.

### 4.3 Claim Manifest
A machine-readable representation of a claim object describing how a claim may be interpreted, verified, rerun, or queried.

### 4.4 Lab Node
A local LabLinks-compatible service that keeps data private and handles requests against local experiments, workflows, and policies.

### 4.5 Evidence
Any dataset, result bundle, publication, figure, simulation output, or workflow run associated with a claim.

### 4.6 Provenance Bundle
A portable package or reference describing how a result was produced, by whom, where, with which inputs, code, and parameters.

### 4.7 Execution Template
A machine-readable reference to a workflow, task, or experiment definition that may be rerun with permitted parameters.

### 4.8 Policy
Rules governing access, reuse, rerun permissions, output release, and allowed request purposes.

---

## 5. Protocol Components

LabLinks has four logical components:

### 5.1 Claim Directory
A registry/index of claim manifests and metadata.

### 5.2 Semantic Discovery Layer
A search layer over manifests using structured metadata and optional embeddings/fingerprints.

### 5.3 Lab Node
The local execution and policy enforcement service.

### 5.4 Provenance Layer
Portable or referenceable provenance for all returned results.

---

## 6. Claim Manifest

A Claim Manifest is the machine-readable representation of a claim object and the minimal portable coordination unit of LabLinks.

### 6.1 Required Fields

| Field | Type | Description |
|---|---|---|
| `spec_version` | string | LabLinks spec version |
| `claim_id` | string | Globally unique claim identifier |
| `version` | string | Manifest version |
| `title` | string | Human-readable title |
| `assertion` | object | Structured claim content |
| `status` | string | Lifecycle state |
| `owner` | object | Owning organization/lab identity |
| `lab_node` | object | Endpoint info for the owning lab node |
| `policy` | object | Policy reference or embedded policy |
| `provenance` | object | Provenance references |
| `created_at` | string | ISO 8601 timestamp |
| `updated_at` | string | ISO 8601 timestamp |

### 6.2 Recommended Fields

| Field | Type | Description |
|---|---|---|
| `domain` | string | Scientific domain |
| `modality` | string[] | Data or experiment modalities |
| `assumptions` | string[] | Constraints or assumptions |
| `scope` | string | What the claim applies to |
| `evidence_refs` | array | References to supporting/contradicting evidence |
| `execution_template` | object | Workflow/task/experiment reference |
| `input_schema` | object | Allowed request inputs |
| `output_schema` | object | Possible response outputs |
| `tags` | string[] | Searchable tags |
| `semantic_fingerprint` | object | Embedding/projection metadata |
| `related_claims` | array | Links to related claims |
| `citations` | array | External scholarly references |

### 6.3 Status Values

Allowed initial values:

- `proposed`
- `supported`
- `contradicted`
- `replicated`
- `superseded`
- `withdrawn`

### 6.4 Assertion Object

The `assertion` field should minimally support:

```json
{
  "type": "result",
  "summary": "Model X outperforms baseline Y on benchmark Z.",
  "subject": "model_x",
  "predicate": "outperforms",
  "object": "baseline_y",
  "context": "benchmark_z"
}
````

Supported `type` values may include:

* `hypothesis`
* `result`
* `observation`
* `method_claim`
* `negative_result`
* `replication_claim`

---

## 7. Example Claim Manifest

```json
{
  "spec_version": "0.1.0-draft.1",
  "claim_id": "lablinks:fraud:001",
  "version": "1.0.0",
  "title": "Gradient boosting reduces expected decision cost versus rules-only baseline",
  "domain": "fraud-detection",
  "modality": ["tabular", "classification"],
  "status": "supported",
  "assertion": {
    "type": "result",
    "summary": "Gradient boosting reduced expected decision cost compared with the rules-only baseline under cost scenario C1.",
    "subject": "gradient_boosting_model",
    "predicate": "reduces_expected_cost_vs",
    "object": "rules_only_baseline",
    "context": "cost_scenario_c1"
  },
  "assumptions": [
    "Same evaluation split",
    "Same fraud cost scenario",
    "Manual review capacity fixed"
  ],
  "scope": "IEEE-CIS benchmark evaluation under internal policy C1",
  "owner": {
    "org_id": "lab:example-university",
    "name": "Example University Lab"
  },
  "lab_node": {
    "base_url": "https://labnode.example.org",
    "node_id": "node:example-university"
  },
  "policy": {
    "policy_id": "policy:fraud:public-metadata-private-rerun",
    "access_level": "restricted_rerun"
  },
  "provenance": {
    "bundle_type": "workflow_run_bundle",
    "bundle_ref": "crate://runs/gbm-001"
  },
  "execution_template": {
    "template_id": "workflow:fraud-eval-v3",
    "kind": "workflow",
    "parameter_schema_ref": "schema://fraud-eval-v3-inputs"
  },
  "input_schema": {
    "type": "object",
    "properties": {
      "threshold": { "type": "number" },
      "cost_fp": { "type": "number" },
      "cost_fn": { "type": "number" }
    }
  },
  "output_schema": {
    "type": "object",
    "properties": {
      "expected_cost": { "type": "number" },
      "precision": { "type": "number" },
      "recall": { "type": "number" },
      "provenance_bundle": { "type": "string" }
    }
  },
  "tags": ["fraud", "xgboost", "cost-sensitive"],
  "semantic_fingerprint": {
    "method": "embedding",
    "model": "lablinks-embed-v1",
    "vector_ref": "vec://lablinks/fraud/001"
  },
  "created_at": "2026-03-10T12:00:00Z",
  "updated_at": "2026-03-10T12:00:00Z"
}
```

---

## 8. Lab Node API

A Lab Node MUST expose a minimal HTTPS API.

### 8.1 Endpoint Summary

| Method | Path                        | Purpose                              |
| ------ | --------------------------- | ------------------------------------ |
| `GET`  | `/health`                   | Node health check                    |
| `GET`  | `/claims/{claim_id}`        | Return manifest or redacted manifest |
| `POST` | `/requests`                 | Submit intent/request                |
| `GET`  | `/requests/{request_id}`    | Request status                       |
| `POST` | `/runs`                     | Start approved execution             |
| `GET`  | `/runs/{run_id}`            | Run status and metadata              |
| `GET`  | `/runs/{run_id}/result`     | Allowed outputs                      |
| `GET`  | `/runs/{run_id}/provenance` | Provenance bundle or reference       |
| `GET`  | `/policies/{policy_id}`     | Policy metadata                      |
| `GET`  | `/capabilities`             | Node and execution capabilities      |

### 8.2 Request Lifecycle

1. Client discovers claim manifest.
2. Client submits request intent.
3. Lab Node evaluates policy and permissions.
4. Request is approved, denied, or requires review.
5. Approved request may be executed.
6. Results and provenance are returned according to policy.

### 8.3 Request Status Values

* `submitted`
* `under_review`
* `approved`
* `denied`
* `expired`
* `cancelled`

### 8.4 Run Status Values

* `queued`
* `running`
* `succeeded`
* `failed`
* `cancelled`

---

## 9. Example Request

### 9.1 `POST /requests`

```json
{
  "claim_id": "lablinks:fraud:001",
  "purpose": "replication",
  "requester": {
    "agent_id": "agent:research-assistant-01",
    "human_sponsor": "researcher:alice"
  },
  "requested_action": "rerun",
  "parameters": {
    "threshold": 0.62,
    "cost_fp": 5,
    "cost_fn": 150
  },
  "justification": "Reproduce the published evaluation under a modified decision threshold."
}
```

### 9.2 Response

```json
{
  "request_id": "req_12345",
  "status": "under_review"
}
```

---

## 10. Example Run Start

### 10.1 `POST /runs`

```json
{
  "request_id": "req_12345"
}
```

### 10.2 Response

```json
{
  "run_id": "run_67890",
  "status": "queued"
}
```

---

## 11. Discovery Model

A Claim Directory SHOULD support discovery using:

* exact metadata filters
* keyword search
* domain-specific tags
* structured field queries
* optional semantic similarity search

### 11.1 Discovery Return Shape

A discovery result SHOULD return:

* `claim_id`
* `title`
* `status`
* `domain`
* `owner`
* `lab_node.base_url`
* `short_summary`
* `score`
* `manifest_ref`

---

## 12. Permissions and Policy

LabLinks policies define:

* who may view metadata
* who may request reruns
* what purposes are allowed
* what outputs may leave the lab
* whether a human approval step is required
* retention and audit constraints

### 12.1 Minimal Policy Object

```json
{
  "policy_id": "policy:example",
  "access_level": "restricted_rerun",
  "allowed_actions": ["view_manifest", "request_rerun"],
  "requires_human_approval": true,
  "allowed_output_classes": ["aggregate_metrics", "provenance_bundle"]
}
```

---

## 13. Provenance Requirements

Every successful run SHOULD produce provenance sufficient to answer:

* who initiated the run
* which claim version was used
* where execution occurred
* which template/version ran
* what parameters were used
* what inputs were referenced
* what outputs were produced
* when the run started and finished

### 13.1 Minimal Provenance Metadata

```json
{
  "run_id": "run_67890",
  "claim_id": "lablinks:fraud:001",
  "claim_version": "1.0.0",
  "node_id": "node:example-university",
  "executor": "workflow:fraud-eval-v3",
  "parameters": {
    "threshold": 0.62
  },
  "started_at": "2026-03-10T12:10:00Z",
  "finished_at": "2026-03-10T12:12:30Z",
  "status": "succeeded"
}
```

---

## 14. Security Model

LabLinks assumes:

* labs retain raw data locally
* only allowed outputs leave local control
* all requests are authenticated
* all actions are auditable

### 14.1 Minimum Security Requirements

A Lab Node MUST:

* use HTTPS
* authenticate clients
* log requests and executions
* validate request payloads
* enforce policy before execution
* separate metadata visibility from execution permission

### 14.2 Recommended Security Features

* signed manifests
* signed provenance bundles
* role-based access control
* allowlists for agent identities
* human approval workflows
* per-claim policy rules
* replay protection / idempotency keys

---

## 15. Versioning Rules

### 15.1 Claim Versioning

A material change to the scientific meaning, execution template, or policy SHOULD increment the manifest version.

### 15.2 Immutable References

A specific `claim_id + version` SHOULD be treated as immutable.

### 15.3 Supersession

Newer claims MAY reference older claims as:

* `supersedes`
* `replicates`
* `contradicts`
* `extends`
* `depends_on`

---

## 16. Minimal Compliance

A system is **LabLinks-compatible** at the minimal level if it:

1. Produces valid Claim Manifests.
2. Exposes the minimal Lab Node API.
3. Enforces local policy before execution.
4. Returns structured status and provenance.
5. Supports immutable claim version references.

---

## 17. Suggested Repository Layout

```text
lablinks/
├─ README.md
├─ SPEC.md
├─ docs/
│  ├─ lablinks_manifesto.pdf
│  └─ lablinks_white_paper.pdf
├─ schemas/
│  ├─ claim-manifest.schema.json
│  ├─ request.schema.json
│  └─ run-result.schema.json
├─ examples/
│  ├─ claim-manifest.example.json
│  ├─ request.example.json
│  └─ provenance.example.json
└─ sdk/
```

---

## 18. Near-Term Roadmap

### 0.1

* Draft Claim Manifest
* Draft Lab Node API
* JSON Schemas
* Example manifests and requests

### 0.2

* Reference Python SDK
* Reference local Lab Node
* Basic claim directory
* Basic semantic search

### 0.3

* Signed manifests
* Approval workflow support
* Provenance bundle adapters
* Policy profiles

---

## 19. Open Questions

* How rich should the `assertion` model be in v1?
* Should policy be embedded or always externalized?
* Should provenance be bundled or referenced by default?
* How should agent identity be represented?
* Which workflow engines should get first-class adapters?
* How should semantic fingerprints be standardized without leaking sensitive detail?

---

## 20. Summary

LabLinks defines a simple federated model for scientific collaboration:

* publish **Claim Manifests**
* keep data and execution **local**
* allow humans and agents to **discover**
* allow authorized parties to **request and rerun**
* return only approved outputs plus **provenance**

The goal is not to centralize science.
The goal is to make scientific claim objects **discoverable, actionable, and trustworthy across organizational boundaries**.

```
```
