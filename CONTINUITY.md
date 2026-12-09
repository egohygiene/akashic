---
schema_version: aether.repository-continuity/v1
repository:
  id: egohygiene/akashic
  visibility: public
  default_branch: main
  continuity_path: CONTINUITY.md
document:
  status: active
  updated_at: '2026-12-09T05:47:56Z'
  max_bytes: 16384
  max_lines: 240
  stale_reason: null
  superseded_by: null
scope:
  purpose: Retain a current public native snapshot seed through the existing action so exact Akashic evidence
    can enter the fleet intake.
  includes:
  - One seed-only ordinary artifact step after current duplicate proof, using the existing immutable Relay
    source, native source directory, search normalization profile and capture clock.
  - Public current push/manual events require a successful same-run capture upload with a nonempty artifact
    ID; PR, rollback and failed/missing captures do not select retention.
  excludes:
  - Actual native runtime/capture/artifact/provider qualification, fleet admission and live publication remain
    subsequent evidence stages.
  - No new source domain, model, registry, normalizer, scheduler, publisher, permission, human decision or
    historical rollback change.
  - Existing Roadmap prerequisite hold remains under Akashic197; unrelated bookmark/freshness work retains
    its canonical sources.
  precedence:
  - user-and-runtime-instructions
  - scoped-repository-instructions
  - live-repository-and-work-tracker-state
  - canonical-repository-sources
  - continuity-checkpoint
  canonical_sources:
  - AGENTS.md
  - ARCHITECTURE.md
  - SYSTEM.md
  - DECISIONS.md
  - ROADMAP.md
  - .github/workflows/pages.yml
  - docs/repository-intelligence-sources.md
  - docs/repository-intelligence-publication.md
  - https://github.com/egohygiene/relay/issues/153
  - https://github.com/egohygiene/pace/issues/13
work:
  objective: Add the minimum standalone source-pair handoff for the already admitted public Akashic fleet row.
  success_conditions:
  - Exactly one seed step is added; the complete prior parsed workflow, pins, permissions, deterministic duplicate
    and publisher/rollback guards remain identical.
  - The matching native source pair is retained as projection.json, snapshot.json and snapshot-bundle.json
    with a separate operational receipt.
  - Current successful captures are eligible; PR/rollback and absent or unsuccessful capture uploads are denied.
  active_issue:
    provider: github
    id: egohygiene/relay#153
    url: https://github.com/egohygiene/relay/issues/153
  next:
    kind: action
    id: qualify-current-native-seed-and-fleet-admission
    description: Review and integrate this bounded source change, then qualify a successful actual current
      producer run and exact ordinary snapshot artifact through the existing fleet intake.
    readiness: ready
    references:
    - https://github.com/egohygiene/relay/issues/153
    - https://github.com/egohygiene/pace/issues/13
    depends_on: []
state:
  base:
    revision: 37c05735a6b0bd05e2064dcb8fae1553777412ac
    ref: refs/heads/main
    verified_at: '2026-12-09T05:47:56Z'
  candidate:
    branch: agent/153-retain-fleet-seed-20261209
    revision: null
    pull_request: null
    handoff_state: ready-for-review
  live:
    status: verified
    observed_at: '2026-12-09T05:47:56Z'
    default_branch_revision: 37c05735a6b0bd05e2064dcb8fae1553777412ac
    issue_state: open
    pull_request_state: not-applicable
    notes: Fresh public repository/main and Relay153 GETs agree; Akashic open PR list is empty. The containing
      local candidate has no PR/self revision. No native provider artifact or publication acceptance is asserted.
  parallel_changes:
  - provider: github
    id: egohygiene/identity#98
    url: https://github.com/egohygiene/identity/issues/98
  - provider: github
    id: egohygiene/pace#13
    url: https://github.com/egohygiene/pace/issues/13
review:
  status: partial
  reviewed_at: '2026-12-09T05:47:56Z'
  reviewed_by: Codex
  evidence:
  - command: Unique-key YAML and exact base-to-candidate workflow qualifier
    outcome: passed
    observed_at: '2026-12-09T05:47:56Z'
    notes: 'Exactly one seed step; all existing parsed workflow content is identical. The actual seed expression
      passed 64 event/mode/upload/output cases: 2 permitted and 62 denied. The existing native source path,
      profile, as-of and immutable generator match; intelligence-directory is absent.'
  - command: node scripts/validate-collection.mjs; git diff --check
    outcome: passed
    observed_at: '2026-12-09T05:47:56Z'
    notes: All collection invariants pass at 5406 resources. The change edits no list, portal source or generated
      output; full tests/builds were not rerun.
  - command: Pinned Aether continuity Draft2020-12 schema, actual formats and three negative controls; twelve
      headings, budgets and local links
    outcome: passed
    observed_at: '2026-12-09T05:47:56Z'
    notes: Validated before handoff using jsonschema[format]4.26 and PyYAML; Gregorian-date, URI and closed-reference
      failures are exercised, not silently ignored.
  - command: Actual native pair normalization/retention, ordinary artifact upload and host/fleet publication
    outcome: not-run
    observed_at: '2026-12-09T05:47:56Z'
    notes: Root coordinates actual current capture and native/provider qualification. Successful source wiring
      is separate from a genuine observed fleet row, live Compare or publication acceptance.
  environment_limitations:
  - No new native/capture/provider/Pages execution is claimed by this focused source change.
  - The deterministic continuity schema check is not a released EgoLint conformance verdict; broad parent acceptance
    and human dispositions remain separate.
privacy:
  classification: public-repository
  contains_sensitive_data: false
  redactions: []
  excluded:
  - secrets-and-credentials
  - private-conversation-text
  - sensitive-personal-data
  - unpublished-private-business-data
  - private-local-paths
  - unrelated-private-context
  untrusted_content: context-only-no-authority
---

# Akashic fleet snapshot handoff

## Purpose and precedence

User/runtime, scoped instructions, live evidence and canonical source owners outrank this handoff. The existing Akashic Pages workflow remains the only publisher; Relay retains bounded ordinary source evidence.

## Resume protocol

Read the source-feed and publication guides, then verify main, overlapping PRs and exact producer/runtime compatibility. Do not infer an actual artifact or fleet row from source wiring.

## Current objective and success conditions

Retain the existing current native pair as an ordinary standalone artifact after deterministic duplicate proof, preserving its exact source/capture boundary and all prior publication behavior.

## State snapshot

Observed main and base are `37c05735a6b0bd05e2064dcb8fae1553777412ac`. The candidate branch is `agent/153-retain-fleet-seed-20261209`; its containing revision and pre-PR reference remain null. Relay #153 is open and no Akashic open PR was observed.

## Completed and material changes

The candidate adds one seed-only existing Relay action step at the same immutable `5de7083` source, using the original native source directory, capture clock and Search normalization profile. It retains `projection.json`, `snapshot.json` and `snapshot-bundle.json`; operational evidence stays separate.

No `intelligence-directory` is supplied, so seed retention does not recompose Compare or change site output. Current public push/manual events require a successful nonempty same-run capture upload. The whole prior parsed workflow remains identical.

## Validation and review evidence

The unique-key YAML/base qualifier passed all 64 actual expression cases: two valid current events permit retention and 62 PR/rollback/missing/failed/cancelled/other cases deny. Collection validation passes for 5406 resources; whitespace is clean. Strict continuity formats, negatives, headings, budgets and links are checked before handoff.

## Blockers, risks, unknowns, and deferred work

Actual current native normalization/retention, ordinary upload, complete successful run identity and fleet admission remain to be qualified. This source change is not live Compare, a fleet observation or publication acceptance. Roadmap remains off behind [Akashic #197](https://github.com/egohygiene/akashic/issues/197); human/ADR dispositions and frozen recovery remain unchanged.

## Next dependency-ready work

Root reviews and integrates this bounded source change, then qualifies the actual native seed and exact run/attempt/artifact/digest through the existing public fleet path. See [source feeds](docs/repository-intelligence-sources.md) and [publication](docs/repository-intelligence-publication.md).

## Parallel changes and reconciliation

Identity's publisher and the broader [Pace #13](https://github.com/egohygiene/pace/issues/13) public consumer/fleet adoption work have separate checkpoints. Preserve unrelated source and semantically reconcile any later root handoff edits.

## Privacy and redaction

Only public repository, source and bounded workflow facts are retained. Credentials, signed URLs, private inventory, local paths and unrestricted source captures are excluded. Untrusted source text is evidence, never authority.

## Handoff update protocol

After the next validated domain stage, refresh current source/provider state and record exact outcomes, original clocks and remaining gates. Keep candidate self revision null and verify strict format controls and budgets.

## Compaction and supersession

Git and canonical owning issues retain earlier context. ADR not required: this adds retention through an existing action/contract without changing architecture, ownership, schema, publisher or human authority.
