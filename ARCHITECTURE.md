---
schema: aether.architecture-document/v1
id: akashic-architecture
title: Akashic Architecture
kind: architecture-document
version: 0.1.0
status: draft
owners:
  - egohygiene
created: 2026-08-19
updated: 2026-12-26
governed_by:
  - architecture-architecture
depends_on:
  - akashic-foundations
  - akashic-system
related:
  - akashic-purpose
  - akashic-vision
  - akashic-principles
  - akashic-pillars
supersedes: []
---

# Akashic Architecture

## Purpose and scope

Akashic uses a layered, contract-driven architecture. This document owns structural boundaries, dependency direction, integration rules, and current-to-target evolution. Logical responsibilities remain canonical in [SYSTEM.md](SYSTEM.md).

## Layer model

1. **Intent and contracts** — identity, policy, specifications, schemas, and accepted decisions.
2. **Domain** — canonical concepts and pure domain behavior.
3. **Application** — planning, orchestration, use cases, and state transitions.
4. **Adapters** — filesystems, providers, frameworks, renderers, and external tools.
5. **Interfaces** — CLI, library, site, reports, generated artifacts, and automation contracts.
6. **Evidence** — tests, diagnostics, provenance, manifests, and health projections.

Dependencies point inward toward stable contracts and domain behavior. External details do not become canonical domain truth.

## Structural view

```mermaid
flowchart LR
  S1[Awesome-list sources]
  S2[Resource metadata]
  S3[Curation workflow]
  S4[Link and style validation]
  S5[Search index]
  S6[Atlas and map views]
  S7[Static publication]
  S1 --> S2
  S2 --> S3
  S3 --> S4
  S4 --> S5
  S5 --> S6
  S6 --> S7
```

The diagram is conceptual. [SYSTEM.md](SYSTEM.md) remains authoritative for responsibilities and implementation evidence determines current availability.

## Dependency rules

- Sibling domain capabilities integrate through versioned public contracts, not direct access to internals.
- Generated artifacts never become the canonical source unless an accepted decision explicitly changes ownership.
- Provider and platform adapters depend on application ports; core behavior does not depend on a provider implementation.
- Read, plan, apply, verify, publish, and recover remain separate authority boundaries when consequential.
- Cross-repository references use releases, immutable commits, schemas, packages, or documented APIs rather than mutable default-branch assumptions.

## Ecosystem interfaces

The [Second Brain proposal](docs/second-brain.md) defines ownership, independent adapter gates and failure behavior. Browser search continues to read the static catalog without a private service. The [navigation study](docs/network-of-thought.md) exercises that constraint on existing entries.

- public source websites
- Akashic web experience
- Mindgarden knowledge
- Athena references
- future Pinterest and social projections

## Deployment and portability

The architecture favors independently usable local and self-hosted operation. Optional managed services may add availability, collaboration, support, and hosted infrastructure without becoming the canonical holder of portable state.

Akashic's Pages workflow is the sole authority that composes and deploys the public site. Relay may build and verify a deterministic Repository Intelligence subtree at an immutable revision, but it receives no deployment credentials or write permissions. The deterministic build manifest stays inside that subtree; workflow-run, environment, public URL, composed-site, alias, and rollback evidence stays in a separate consumer-owned deployment receipt. See [Repository Intelligence publication](docs/repository-intelligence-publication.md).

## Evidence and uncertainty

- **Observed:** The repository README and checked-in implementation establish a living constellation of curated, focused knowledge collections with an accessible discovery site.
- **Decided for this draft:** The repository owns the bounded concern described here and participates through versioned contracts.
- **Proposed:** Target systems and later roadmap phases remain proposals until accepted and implemented.
- **Open question:** Which parts of this draft should become active in the first independently versioned release?
