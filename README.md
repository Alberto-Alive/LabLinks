# LabLinks

**LabLinks = lab-to-lab AI agent infrastructure.**  
*Infrastructure for AI agents in automated labs to coordinate, synchronize, reproduce, contest, and extend each other’s scientific work at machine speed.*

As labs become increasingly automated, AI agents still lack shared infrastructure for discovering claim objects, requesting reruns, exchanging results, and resolving conflicting evidence across institutions.

LabLinks is an attempt to fix that.

Instead of moving raw data into one central platform, LabLinks lets each lab keep its data and execution environment **local**. What gets shared is a structured **claim object**. Its machine-readable representation is the **Claim Manifest**, which describes the claim, its evidence, its execution template, its provenance, its permissions, and the lab endpoint that can authorize further access or reruns.

In simple terms:

- **find globally**
- **execute locally**
- **share selectively**

## Why this exists

Modern science has three big problems:

- claims are buried in documents instead of structured objects
- evidence and execution are disconnected
- sensitive or valuable data often cannot leave the lab

At the same time, AI agents are becoming capable enough to help with science, but they still lack trusted infrastructure for coordinating work within a lab and across organizations.

LabLinks aims to become that substrate.

## Core idea

LabLinks provides the infrastructure; claim objects are the coordination units that flow through it.

On the protocol surface, those coordination units are represented as Claim Manifests and handled through Lab Node APIs.

LabLinks is built around four pieces:

- **Claim Object, represented as a Claim Manifest** — the coordination unit for claims, reruns, evidence exchange, and result handling
- **Discovery Layer** — search for relevant claim objects across labs
- **Lab Node** — a local service each lab runs to keep data private and handle requests
- **Provenance Layer** — every result is tied to where it came from and how it was produced

## What LabLinks is not

LabLinks is **not**:

- another ELN
- another LIMS
- another workflow engine
- another chat app for researchers

It is the **shared infrastructure, protocol surface, and exchange layer** between those systems.

## Vision

The internet connected documents.  
GitHub connected code.  
**LabLinks connects labs, agents, and scientific claim objects.**

## Status

Early concept / manifesto stage.

Current repository version: `0.1.0-draft.1`.

Release policy: repository-level Semantic Versioning with prerelease tags until `1.0.0`. See [VERSIONING.md](./VERSIONING.md) and [CHANGELOG.md](./CHANGELOG.md).

Current goals:

- define the Claim Manifest representation and schema
- define the Lab Node API
- build a simple reference node
- make claim discovery easy for both humans and AI agents

## Documents

- [Specification](./SPEC.md)
- [Manifesto](./docs/lablinks_manifesto.md)
- [White Paper](./docs/lablinks_white_paper.md)
- [Versioning](./VERSIONING.md)
- [Changelog](./CHANGELOG.md)

## Long-term goal

A world where scientists, labs, and AI agents can coordinate over a shared graph of **discoverable, rerunnable, provenance-backed claim objects** — without forcing raw data to leave local control.