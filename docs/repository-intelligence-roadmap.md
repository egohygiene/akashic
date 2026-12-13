# Native Roadmap evidence

Akashic's canonical plan remains [ROADMAP.md](../ROADMAP.md). Relay reads its
immutable Git object, validates the declaration through its pinned owners and
normalizes it before rendering `/intelligence/roadmap/`. Generated projection,
snapshot, receipt and HTML files are derived evidence, never another authored
roadmap. Akashic's existing Pages workflow remains the only deployer.

## Source reconciliation proposed in #197

The five stable IDs, outcomes, exit criteria, issue references and dependency
edges are preserved. The only proposed step-state change is `AKA-Q03` from
`ready` to `blocked`: its declared prerequisite `AKA-Q02` remains `active`, and
[#42](https://github.com/egohygiene/akashic/issues/42) explicitly keeps the
search research track paused. This does not resume that track or infer human
acceptance from completed provider issues.

Current public issue-state observations replace stale "remain open" statements,
but no unchecked criterion is checked and no other step is promoted. The
execution snapshot's intent clock remains **2026-09-22**. A new collection may
be current while that source intent remains visibly stale. EgoLint's incomplete
ADR/history conformance remains incomplete; collecting a roadmap does not make
other evidence domains observed.

The former `/roadmap/` declaration is aligned to the already implemented native
`/intelligence/roadmap/` route. This change creates no second projection or new
root alias. The eighteen native routes, contextual organization returns,
consumer baseline, branding and fixed rollback profile remain independently
enforced by the existing publisher.

## Repeatable local refresh

Use the immutable Relay revision selected in
[`intelligence-publication-profile.mjs`](../scripts/lib/intelligence-publication-profile.mjs)
and its locked Python dependencies and owner runtimes. Prepare trusted runtimes
outside the consumer checkout through that Relay revision's existing native
instructions; never substitute generated site output as an executable runtime.
For a bounded Roadmap/Journey/Search refresh from a clean represented checkout:

```sh
represented_revision="$(git rev-parse HEAD)"
observed_at="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
python -B -I "${relay_checkout}/actions/repository-intelligence/scripts/prepare_repository_sources_build.py" \
  --runtime "${trusted_source_runtime}" \
  --search-runtime "${trusted_search_runtime}" \
  --repository-root "${PWD}" \
  --repository egohygiene/akashic --visibility public \
  --source-commit "${represented_revision}" --observed-at "${observed_at}" \
  --collect-roadmap --collect-journey --search-attribution
```

The command owns the private, untracked
`.cache/repository-intelligence/sources/` namespace. Success writes
`projection.json`, `snapshot.json` and the completion receipt; failure writes a
separate sanitized denial. Preserve the failed result before another invocation.
Do not commit these generated files, retarget an older snapshot to a new source,
or use the standalone review envelope as a build snapshot.

Run the selected Relay action's checked-in stages to render and validate the
native site, and run Akashic's `node scripts/build-site.mjs`,
`node scripts/check-site.mjs` and `node scripts/check-intelligence.mjs` in the
same source checkout. The existing workflow performs two deterministic native
builds against the same captured inputs and enforces non-clobber composition.
Local stage replay is not GitHub scheduling, artifact, deployment or live proof.

## Existing deployed refresh path

After source review and merge, **Deploy akashic**, `mode=current`, uses the same
consumer-owned publisher. Read-only review and both current native calls select
`collect-roadmap`; fixed rollback does not. PR builds retain Roadmap and Journey
with attributed Search. Current push/manual builds additionally retain the
existing Work, Health, Releases and declared Dependencies source plan. The
strict consumer profile rejects a missing, mixed-source or overclaimed Roadmap
receipt; an empty or unavailable provider domain never becomes green.

Keep actual capture, duplicate-build, ordinary snapshot artifact, composed-site
artifact, deployment receipt, live verification and rollback records separate.
Public snapshot/provenance must identify the same represented commit as the
site. [#197](https://github.com/egohygiene/akashic/issues/197) cannot claim hosted
acceptance from local collection or a source proposal alone.

The native runtime lock and immutable owner revisions identify executable
source inputs. Relay compiles EgoLint on the trusted runner and records that
build's SHA-256 digest; a local executable checksum is not a portable release
checksum. The consumer requires the recorded digest while retaining the exact
runtime lock, owner, source, coverage and validation bindings. The
[2026-12-13 delivery record](evidence/akashic-roadmap-delivery-197-2026-12-13.json)
preserves the merged-source attempt that exposed this distinction, its retained
captures and snapshot, and the separate outstanding deployment/live gates.

## Maintainer review questions

- Keep the proposed `AKA-Q03: blocked` declaration while `AKA-Q02`'s criteria
  remain unchecked, or supply explicit step-level acceptance for a different
  prerequisite disposition? Issue closure alone is insufficient.
- The search track stays paused. Any later resume belongs to #42 and its
  existing independent human, device and model gates.
- Is a compatibility redirect from the old `/roadmap/` declaration needed?
  None is selected here; any new alias needs consumer-owned route review.

The source conflict and its proposal are distinct from the separate native
Identity pack's missing human source/rights/usage record in #235. This pilot
does not adopt a new pack or change the Mindgarden boundary.
