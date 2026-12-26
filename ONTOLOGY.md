---
schema: aether.architecture-document/v1
id: akashic-ontology
title: Akashic Ontology
kind: architecture-document
version: 0.1.0
status: draft
owners:
  - egohygiene
created: 2026-08-19
updated: 2026-12-26
governed_by:
  - architecture-ontology
depends_on:
  - akashic-purpose
  - akashic-vision
  - akashic-principles
  - akashic-epistemology
related:
  - akashic-pillars
  - akashic-manifesto
  - akashic-ai-constitution
  - akashic-personal-model
supersedes: []
---

# Akashic Ontology

## Domain scope

Akashic models the concepts needed for help people discover trustworthy, useful resources across technical, practical, creative, scientific, and human domains. The ontology names conceptual entities and relationships; it is not a source-code class model, API schema, or database design.

## Canonical concepts

| Concept | Meaning |
| --- | --- |
| Collection | A canonical concept in the Akashic domain whose exact fields belong to specifications or schemas, not this ontology. |
| List | A canonical concept in the Akashic domain whose exact fields belong to specifications or schemas, not this ontology. |
| Resource | A canonical concept in the Akashic domain whose exact fields belong to specifications or schemas, not this ontology. |
| Category | A canonical concept in the Akashic domain whose exact fields belong to specifications or schemas, not this ontology. |
| Jurisdiction | A canonical concept in the Akashic domain whose exact fields belong to specifications or schemas, not this ontology. |
| Audience | A canonical concept in the Akashic domain whose exact fields belong to specifications or schemas, not this ontology. |
| Curation state | A canonical concept in the Akashic domain whose exact fields belong to specifications or schemas, not this ontology. |
| Link health | A canonical concept in the Akashic domain whose exact fields belong to specifications or schemas, not this ontology. |
| Source | A canonical concept in the Akashic domain whose exact fields belong to specifications or schemas, not this ontology. |
| Discovery projection | A canonical concept in the Akashic domain whose exact fields belong to specifications or schemas, not this ontology. |

## Core relationships

- A repository or person provides source context to one or more domain artifacts.
- A specification constrains how an artifact is interpreted or produced.
- A plan separates proposed action from execution.
- Evidence supports a claim; a decision authorizes a durable direction.
- Provenance connects derived artifacts to their inputs and processing context.
- A consumer integrates through an explicit interface rather than internal structure.

## Boundaries

A resource ID names one public catalog entry. An Atlas applicability edge links a place to that ID. A private node can refer to the entry at a revision without inheriting its identity. A journey is a reader's ordered traversal, never a public resource relationship.

- Conceptual identity is distinct from filesystem path, database identifier, or display label.
- Observed state is distinct from desired state.
- Proposed relationships are not accepted facts.
- Neighboring repositories retain ownership of their domain concepts.

## Evidence and uncertainty

- **Observed:** The repository README and checked-in implementation establish a living constellation of curated, focused knowledge collections with an accessible discovery site.
- **Decided for this draft:** The repository owns the bounded concern described here and participates through versioned contracts.
- **Proposed:** Target systems and later roadmap phases remain proposals until accepted and implemented.
- **Open question:** Which parts of this draft should become active in the first independently versioned release?
