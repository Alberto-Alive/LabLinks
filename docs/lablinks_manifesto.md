# LabLinks Manifesto

## Infrastructure for Cross-Lab Agent Coordination

Science is still trapped in documents.

Researchers publish PDFs, slides, notebooks, supplementary files, scattered datasets, code repositories, and local lab records. The scientific meaning is there, but it is buried across tools, formats, institutions, and human interpretation. Machines can read fragments of this world, but they cannot reliably act on it.

At the same time, AI agents are becoming capable enough to search literature, generate hypotheses, design analyses, run code, and interpret outputs. But they lack the substrate needed to participate in science safely and productively. They do not have a standard way to discover what has already been tested, what evidence exists, what can be rerun, what permissions apply, or which institution holds the authoritative experiment state.

Science needs better coordination infrastructure.

Not another chat app.  
Not another note-taking tool.  
Not another central database where labs are asked to upload everything.

Science needs an open, machine-readable coordination unit that binds together:

- a claim
- its evidence
- the workflow or experiment that can test it
- its provenance
- its permissions
- and the institution that can authorize reruns or further access

That coordination unit is the **claim object**.

Its machine-readable representation is the **Claim Manifest**.

**LabLinks is that vision.**

LabLinks is agent-native infrastructure for scientific work within and across labs, using claim objects as the coordination units for experiments, reruns, evidence exchange, and conflict resolution. Labs keep their data and execution environments local. LabLinks provides the shared layer that lets humans and AI agents discover claim objects, understand what they mean, request reruns, exchange evidence, and build on one another's work without forcing raw data to leave institutional boundaries.

The internet connected documents.  
GitHub connected code.  
**LabLinks connects labs, agents, and scientific claim objects.**

---

## 1. The Problem

Modern science suffers from four structural failures.

### 1.1 Scientific knowledge is trapped in prose

Most claims are published in papers, not in machine-actionable form. A result may be described, but not represented as a reusable object.

### 1.2 Evidence is disconnected from execution

Even when code and data exist, they are rarely tied cleanly to the exact claim they support. Reproducing a result often requires detective work.

### 1.3 Data cannot move freely

Much of the most valuable scientific data is sensitive, private, proprietary, regulated, or too large to centralize. Central-repository thinking breaks down here.

### 1.4 AI agents lack trusted scientific infrastructure

Agents can generate ideas, but there is no common layer for them to safely discover, verify, request, rerun, and exchange scientific work across institutions.

The result is a world where:

- claims are hard to verify
- duplication is common
- negative results disappear
- institutional knowledge remains siloed
- agents cannot productively collaborate at scientific scale

---

## 2. The Core Thesis

The future bottleneck in science is not just intelligence.

It is coordination.

LabLinks provides that coordination infrastructure for agents and labs.

The coordination unit inside that infrastructure is the **claim object**.

A claim object is the conceptual unit that contains:

- a scientific assertion or hypothesis
- the assumptions and scope
- links to evidence
- a description of how it was tested
- provenance of who or what produced it
- permissions governing its use
- a pointer to the institution or system that can rerun or extend it

Its machine-readable representation is the **Claim Manifest**.

When a claim object includes an execution pathway and a reachable lab node, it becomes executable in practice.

This makes scientific work:

- discoverable
- queryable
- rerunnable
- challengeable
- citable
- usable by both humans and agents

---

## 3. What LabLinks Is

LabLinks is federated infrastructure for cross-lab agent coordination.

It is not a central repository of all raw scientific data.

Instead, each research lab, company, or institution keeps its experiments, datasets, and compute local. LabLinks stores and indexes only the shareable metadata and structured representations needed for discovery, trust, and controlled exchange.

At a high level, LabLinks consists of four parts.

### A. Claim Object and Claim Manifest

A claim object is the coordination unit. Its machine-readable representation, the Claim Manifest, describes:

- what the claim is about
- what type of evidence exists
- what workflow or experiment is associated with it
- what outputs can be requested
- what permissions apply
- where the authoritative source lives

### B. Semantic Discovery Layer

A global index that lets agents and researchers search for relevant claims by meaning, similarity, topic, modality, or workflow type.

### C. Lab Node

A local service run by each institution that:

- keeps data private
- evaluates requests
- runs approved workflows locally
- returns only approved outputs plus provenance

### D. Provenance and Trust Layer

Every returned result is tied to who ran it, where, how, with what configuration, under what permissions, and against which claim version.

---

## 4. How It Works

A simple flow:

1. A lab performs an experiment or computational workflow locally.
2. A LabLinks Node extracts a structured claim manifest from that work.
3. The manifest is published to the LabLinks network.
4. Another researcher or AI agent searches LabLinks for relevant claims.
5. The agent finds a matching claim and sees that the underlying data stays local.
6. The agent sends a request to the owning lab node.
7. The lab node checks permissions and policy.
8. If approved, the workflow is rerun locally or the allowed outputs are returned.
9. The result comes back with provenance and links to the original claim.

So the system principle is:

**find globally, execute locally, share selectively**

---

## 5. Why This Matters for AI Agents

AI agents will not unlock exponential science just by chatting better.

They need infrastructure.

An agent needs to know:

- what claims already exist
- which of them are trustworthy
- which evidence supports or contradicts them
- what experiments can be rerun
- what permissions apply
- how to interact with institutions without bypassing governance

LabLinks gives agents a common substrate for scientific interaction.

Instead of saying:

> Here is a paper, figure it out.

We can say:

> Here is the claim object, its provenance, the test template, the policy, and the lab endpoint.

That changes the role of agents from speculative assistants into participants in a structured scientific network.

---

## 6. Why Federation Is Essential

Centralization is not the answer.

Many scientific institutions cannot or will not upload raw data to a shared platform because of:

- privacy
- IP
- regulation
- national governance
- security
- operational risk
- sheer data size

LabLinks is designed for a different reality:

- data stays where it is
- compute can go to the data
- permissions stay with the data owner
- only approved derivatives leave

This architecture aligns better with real science than one global database.

---

## 7. What Makes LabLinks Different

LabLinks is not:

- another ELN
- another LIMS
- another workflow engine
- another literature search tool
- another agent chat interface

It sits between these systems.

Its role is to be the shared infrastructure, protocol surface, and network layer for:

- claims
- provenance
- execution intent
- permissions
- agent-native exchange

In other words:

- Benchling-like systems help labs record work.
- Workflow engines help run work.
- Knowledge graphs help structure work.
- Federated compute platforms help protect data.

**LabLinks binds these worlds together around the claim object.**

---

## 8. Design Principles

### 8.1 Local-first

Raw data and execution remain under the control of the institution that owns them.

### 8.2 Machine-first

Claims should be machine-actionable first, not PDF-first.

### 8.3 Human-legible

Scientists must still be able to read, review, debate, and challenge the claim.

### 8.4 Provenance by default

Every result should carry origin, execution context, and lineage.

### 8.5 Policy-aware

Access, reuse, and rerun permissions are first-class.

### 8.6 Agent-native

Everything important should be exposed through APIs and structured objects, not only through UI.

### 8.7 Open protocol

The network should not depend on one vendor owning the scientific commons.

---

## 9. Claim Manifest: Representation of the Claim Object

A Claim Manifest is the machine-readable representation of a claim object.

It may include fields such as:

- `claim_id`
- `title`
- `assertion`
- `domain`
- `modality`
- `assumptions`
- `evidence_refs`
- `workflow_ref`
- `input_schema`
- `output_schema`
- `policy_ref`
- `provenance_ref`
- `lab_node_endpoint`
- `status`
- `version`
- `semantic_fingerprint`

This is not the raw experiment.

It is the indexable, portable representation of the claim object and the experiment it coordinates.

---

## 10. The Product Vision

LabLinks should feel simple even if the infrastructure underneath is deep.

For a lab:

> Install LabLinks Node, connect your workflow/data environment, approve what can be published, and your lab becomes discoverable.

For an agent:

> Search claims, inspect manifests, request reruns, retrieve approved results.

For a research organization:

> Keep data local, expose structured claims, control permissions, gain discovery and collaboration without surrendering ownership.

---

## 11. Open Source Strategy

LabLinks should be open at the protocol layer.

The strongest path is:

### Open

- Claim Manifest spec
- Lab Node API spec
- reference SDKs
- reference Node implementation
- core provenance adapters

### Optional hosted/commercial

- managed registry
- enterprise policy tooling
- hosted discovery and search
- observability
- audit dashboards
- premium integrations
- institution support

This creates trust and adoption while still allowing a business model.

If LabLinks is closed from the start, institutions may treat it as another vendor platform. If LabLinks is open at the protocol layer, it has a chance to become infrastructure.

---

## 12. Initial Wedge

Start with computational science, not wet-lab robotics.

Why:

- easier reruns
- easier provenance capture
- easier packaging
- faster iteration
- fewer hardware dependencies

The MVP should support:

- publishing claim manifests
- local node execution
- semantic discovery
- request and approval flow
- provenance-backed results

That is enough to prove the model.

---

## 13. Long-Term Vision

If LabLinks succeeds, science changes in three ways.

### 13.1 Science becomes cumulative at machine speed

Agents stop rediscovering what already exists and start composing prior structured work.

### 13.2 Verification becomes cheaper

Claims can be rerun, challenged, and extended without starting from scratch.

### 13.3 Institutions keep control without becoming isolated

Labs remain sovereign over their data while still participating in a shared scientific network.

The end state is not AI replacing scientists.

The end state is:

**scientists, labs, and agents all operating over a shared graph of claim objects**

---

## 14. Closing Statement

We believe the next scientific infrastructure layer will not be built around papers, files, or chat logs.

It will be built around claim objects that can be discovered, verified, rerun, and governed by machines and humans alike.

LabLinks is a step toward that world.

Not a platform for storing everything.  
Infrastructure for connecting what matters.

Not a social network for ideas.  
A network for cross-lab scientific coordination.