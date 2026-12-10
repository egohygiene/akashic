# Repository Intelligence publication

Akashic owns the composition and deployment of its GitHub Pages site. Relay is an immutable, read-only artifact builder and provenance verifier; it never receives Pages or OpenID Connect write authority and never deploys Akashic.

## Publication contract

`.github/workflows/pages.yml` is the sole deployment workflow. It keeps the existing portal build, captures a byte-level baseline of consumer-owned files and routes, composes Relay's generated `/intelligence/` subtree, verifies that the baseline survived unchanged, and uploads the final `dist/` tree as the Pages artifact.

Akashic has file/directory prefix siblings such as `i18n.js` with `i18n/` and `search-lab.js` with `search/`. After Relay captures the baseline, the consumer workflow canonically sorts only the baseline's file records by their public relative paths. This semantics-preserving compatibility step satisfies Relay v1.6's closed verifier ordering without changing captured bytes, digests, routes, or deployed content.

The earlier navigation checkpoint selected reviewed immutable Relay
`a9417ae087f6ff179342c86d34022ed074d4e3de` from Akashic main base
`ffc841f1311471e991fed5b7af9bd47de39c05fd`. The earlier Journey/Search and public
source checkpoint selected `5de708368b42601e140c58f4ab8f305fe2dc5c82`. The
[public-source handoff](repository-intelligence-sources.md) adds bounded
Work/Health/Releases captures and declared Dependencies on current push/manual
builds. Read-only review, controlled failure, current composition and provenance
verification retain that same selected Relay source; frozen recovery keeps its
separate v1.3 pin. This is an implementation candidate without deployment or
acceptance proof for this new source.

## Organization-return adoption — 2026-12-09

The [reviewed functional source](https://github.com/egohygiene/akashic/commit/08e6fc0b0dc7a1fc16446f2d4900452bd4302a38)
aligns all thirteen current owner bindings and explicitly supplies
`https://egohygiene.github.io/.github/intelligence/` to both deterministic native
builds. Each of the eighteen published Intelligence routes receives one
repository/view-bound organization return. The complete current-entry check
admits exactly the native navigation CSS, JavaScript and JSON; its strict
equality and all existing manifest/source checks remain enabled.

Local exact R2 native generation, closed bundle validation and the actual
consumer checker pass on all 33 output files. The separate reusable review path
uses R2's own actions in default site mode; its called-workflow metadata has
its own provenance contract. The [dated proof](evidence/akashic-intelligence-navigation-2026-12-09.json)
separates those local checks from pending actual capture, whole publisher and
canonical live acceptance. Frozen rollback inputs and the existing portal are
unchanged. The earlier frozen organization fleet/map keeps its original source
and evaluation clock; this consumer update does not retime it.

The existing native favicon remains selected. A full Identity pack is a
separate unmet gate in [#235](https://github.com/egohygiene/akashic/issues/235):
the existing pink infinity SVG and repository CC0 declaration are documented in
the [carry-forward facts](work/235/README.md), but the required same-subject human
source/usage decision, reviewer, review time and rights review are absent.
No missing compiler/model inputs or inferred approval are supplied to Pages.

## Reusable caller permissions — 2026-12-09

Actual push [48310709869/1](https://github.com/egohygiene/akashic/actions/runs/48310709869)
at source `ffc841f1311471e991fed5b7af9bd47de39c05fd` was rejected before jobs
started: R2's nested snapshot jobs request `actions: read`, while the caller
allowed `actions: none`. GitHub validates this allowance even when default site
mode leaves those jobs inactive. The two existing reusable callers now declare
only `contents: read` and `actions: read`. No write permission, job condition,
native owner, deployment gate or source interface changes.

The [bounded correction proof](evidence/akashic-reusable-permissions-2026-12-09.json)
preserves that failed outcome. Earlier local native/F1 and nested-metadata
proofs remain dated; actual whole-publisher and live acceptance require a new
automatic main-push run after this correction.

## Immutable nested provenance correction — 2026-12-09

The permission-corrected PR run `48311953765/1` reached native generation but
failed the wrapper with `RIW-005`: the hosted own-action context supplied the
exact R2 SHA, while the wrapper expected the full called-workflow reference.
That failed PR and its synthetic merge source remain distinct from its branch
head and from the earlier local empty-action-ref metadata check.

Merged [Relay #212](https://github.com/egohygiene/relay/pull/212) supplies the
reviewed successor selected by [this functional source](https://github.com/egohygiene/akashic/commit/1b85006826f122314f95be2066db5c543fcf0831).
All thirteen current bindings use that exact owner. The added literal-SHA form
requires the exact immutable called-workflow pin, owner, commit, closed generator
fields and true immutable flag; the existing full-reference form is preserved.
No native model, collector, runtime, permission or publication gate is widened.

At `2026-12-09T13:42:10Z`, actual R3 PR run `48315003152/1` had passed its
nested generation job; current/rollback builds were queued. This is hosted
nested acceptance, not whole PR, main publication or live acceptance. The
[successor source proof](evidence/akashic-native-owner-successor-2026-12-09.json)
keeps both original failures and prior native/seed clocks unchanged.

Later in that same PR run, frozen rollback succeeded but the direct current
build failed before rendering with `Source build: acquisition: denied` (exit 2).
Its branch head was `1b850068`; the represented PR merge was `32122caf`. The
acquisition subcause remains unknown. Nested success does not erase this failed
whole PR. The necessary final-source run must pass the unchanged acquirer; any
later success does not diagnose or relabel this original failure.

Pull requests run with read-only repository and Pages access. They build and validate the complete composed site and retain `akashic-composed-site-<revision>-<attempt>` plus `akashic-composition-evidence-<revision>-<attempt>` for 30 days. The deploy and live-verification jobs are structurally excluded from pull requests, including untrusted forks.

Pushes to `main` and manual `current` rebuilds use Akashic's existing `actions/deploy-pages` job. That privileged job contains only the pinned official deployment action and holds only `pages: write` and `id-token: write`. A subsequent job with read-only contents and Actions permissions downloads the exact provenance handoff produced in the same workflow run, records the separate receipt against the Pages action's reported public URL when available, and reasserts both results. Relay therefore never executes with Pages or OpenID Connect write authority.

## Evidence boundary

The deterministic bundle contains `dist/intelligence/build-manifest.json`. It binds the represented Akashic revision, immutable Relay revision and version, input/schema contracts, source epoch, enabled routes, payload file inventory, and bundle digest. Building the same declared inputs twice must reproduce the exact manifest and bundle digest.

Deployment-specific state is deliberately outside `dist/`:

- `.relay/repository-intelligence-deployment/consumer-route-baseline.json` inventories unrelated consumer-owned files and routes before composition.
- `.relay/repository-intelligence-deployment/composition-verification.json` binds the build manifest to the final composed-site digest and proves preserved consumer routes.
- `.relay/repository-intelligence-deployment/deployment-receipt.json` binds that verification to the workflow run and attempt, Pages environment, canonical public URL, deployment conclusion, published route inventory, local aliases, and rollback point.
- `.akashic-local/repository-intelligence/live-verification.json` records the canonical route responses and the redirect-only GitHub Pages fallback aliases after deployment.

These retained files contain only public repository identifiers, immutable revisions, tagged digests, route paths, run identifiers, timestamps, and public URLs. Tokens, headers, environment dumps, private payloads, commit messages, contributor identities, and runner filesystem roots are not included.

## Required routes and live origins

The composed site must retain `/` and all generated Repository Intelligence routes:

- `/intelligence/`
- `/intelligence/audits/`
- `/intelligence/compare/`
- `/intelligence/dashboard/`
- `/intelligence/decisions/`
- `/intelligence/dependencies/`
- `/intelligence/diagnostics/`
- `/intelligence/distribution/`
- `/intelligence/health/`
- `/intelligence/hygiene/`
- `/intelligence/identity/`
- `/intelligence/journey/`
- `/intelligence/now/`
- `/intelligence/releases/`
- `/intelligence/roadmap/`
- `/intelligence/sanity/`
- `/intelligence/search/`
- `/intelligence/work/`

The canonical origin is `https://akashic.egohygiene.io/`. `https://egohygiene.github.io/akashic/` is a redirect-only fallback alias: every required route must redirect to its exact canonical counterpart rather than serving an independent mutable copy.

The current bundle includes Relay's repository-profile `routes.json`, shared branding assets and graph enhancement. The six additional routes expose their explicit unsupported source boundaries; their presence does not establish conformance, ratification, audit completion, Identity adoption or channel delivery. `/intelligence/identity/` is the Intelligence evidence view; Relay does not take ownership of a consumer `/identity/` product. Declared aliases in the route manifest are metadata and do not create new redirects or overwrite Akashic routes.

`scripts/lib/intelligence-publication-profile.mjs` binds the current 18-route inventory and current artifact entries to this exact Relay revision. The live verifier requires `--expected-relay-revision`: the current pin selects the registered repository profile, while only Relay `55587de4ff322931d401e964f5af0716633dd675` paired with Akashic `cfa0cb3a948cf57eac9503604c5d19fa42178b2b` selects the frozen 12-route recovery profile. Served provenance must identify that exact generator, source and version. Current publication also verifies the served build manifest and route registry binding. A current generator cannot satisfy the historical profile merely because its routes return HTTP 200. The live report records bounded evidence hashes and the manifest's declared bundle digest; the existing build-time checks remain responsible for complete payload inventory verification.

## December 6 CI repair

Actual public CI on Akashic `4982c4bf5affdf306909285c4d680b1fcbb95e8c`
selected 256 original Journey commits but the previous native workspace exposed
only 253. Schema, represented repository/revision, catalog and contract bindings
all matched; the unchanged gate correctly denied incomplete native inspection.
[The bounded diagnostic](https://github.com/egohygiene/akashic/actions/runs/47632419917)
retains counts and equality checks without commit prose or identities.

The current source adopts the reviewed repairs in
[Relay #183](https://github.com/egohygiene/relay/pull/183) and
[#184](https://github.com/egohygiene/relay/pull/184). They inspect every selected
original through disjoint native histories and restore Hygiene's existing
`(occurred_at, id)` composition order. Logical/object/deadline bounds, native
owner validation and the legacy/Search normalization profiles remain unchanged.
The coordinated public catalog is `627b448f655afb2f4366654ba3ca3050389e464a`,
artifact SHA-256 `f398684be3786b580d36aa3b93bbada70b98f08bd06c7d0f3e3e5efa8d3844c1`.
Akashic's repository record and zero declared outgoing edges are unchanged.

[Fresh native replay](https://github.com/egohygiene/akashic/actions/runs/47632842021)
passes Journey plus Dependencies and attributed Search on that exact Akashic
source. Hygiene and coverage remain valid and Observatory remains normalized.
This replay does not include provider captures, Pages deployment or live-route
verification. Exact-tree PR checks and the ordinary captured push path retain
their independent gates; frozen recovery source and digest are unchanged.

## Roadmap source pilot — 2026-12-10

The [#197 pilot guide](repository-intelligence-roadmap.md) proposes the minimum
canonical declaration correction and opts into the existing `collect-roadmap`
interface in read-only review and both current native calls. Relay `a9417ae`
remains the selected immutable owner; no future unmerged SHA or new deployer is
introduced. Fixed rollback receives no new source flag.

The current consumer profile requires Roadmap/Journey/Search in no-capture
review and the additional existing captured source domains on current
push/manual publication. It rejects missing or mixed Roadmap source receipts,
wrong owner pins, dropped coverage, invented provider inventory and truncated
diagnostics. Stale canonical intent and incomplete EgoLint conformance remain
explicitly admissible without promotion.

[Local proof](evidence/akashic-roadmap-197-2026-12-10.json) binds exact functional
source `55d7a0f021ac6701d00fb7ed170f75cb58d00d1c`: two real eight-stage native
action runs produced equal manifests and bundles, eighteen native routes, and
non-clobber preservation of 72 consumer files and six existing consumer routes.
Eighteen focused Node checks and populated desktop/mobile/noJS checks pass.
This is local acceptance of a reviewable source proposal; actual final-head PR,
main capture, artifacts, publisher, deployment/live and recovery are separate.
No new human approval, research resume or completion is inferred.

## Historical source-feed adoption checkpoint

This section retains that earlier checkpoint's source selection and validation
limits. The Roadmap pilot above supersedes only its Roadmap opt-in and receipt
requirements; it does not rewrite earlier evidence or claim those deferred
provider/recovery gates have run.

This change advances the shared publisher and its matching local admission metadata. It preserves the portal build, canonical and fallback origins, sole deployer, job conditions, deterministic double build, baseline sorting, existing evidence retention and frozen recovery inputs. The current build additionally has only the read permissions required for bounded source capture and exact artifact intake. It overlaps the older independent pin bumps in [Akashic #220](https://github.com/egohygiene/akashic/pull/220) and [#221](https://github.com/egohygiene/akashic/pull/221); those proposed `b4a88db` pins should be reconciled during review rather than merged over this newer candidate.

All current generators retain `collect-journey: true` and
`search-attribution: true`. On actual current push/manual paths, the source
producer supplies one exact same-run capture artifact and actual `as-of` to both
generator calls; those paths also enable `collect-dependencies`. No-capture PR
and read-only review paths retain their original Journey/Search-only selection.
The same immutable Relay revision appears in every current builder/provenance
call and `CURRENT_RELAY_REVISION`. Generic Git titles remain the default;
bounded ancestry can be partial, and semantic history always is. Commit bodies,
subjects, identities, paths and unresolved trailers do not become public graph
or Search facts. Search attribution remains supplied by Observatory owner fields.
The source producer's explicitly selected public issue/PR/release titles and
check names use its separate bounded sanitization.

The current consumer check and current live profile require matching Journey
and Search normalization receipts in public provenance. Captured build/live
profiles additionally require exactly the five selected source receipts with
matching source/evaluation bindings; no-capture paths still require Journey
alone. Original domain
collector pins stay independent of the newer final Search normalization profile.
The registered 18 routes and 30 top-level artifact entries remain unchanged;
there is no additional Search asset. The exact frozen recovery profile bypasses
these new adoption requirements and keeps its original generator and bytes.

Roadmap, ADR, external snapshots and comparison inputs remain unselected.
Deployments and install verification remain explicitly uncollected. Work,
commit-matched Health and published Releases use the real bounded captures on
current push/manual paths, with declared dependency scope kept separate. [Akashic #197](https://github.com/egohygiene/akashic/issues/197)
still owns `AKA-Q03` ready versus prerequisite `AKA-Q02` active. This upgrade
does not rewrite those declarations or establish roadmap acceptance. Retained
Compare artifacts remain a later opt-in requiring two real compatible captures
and an explicit baseline lease; this change supplies neither a baseline nor a
synthetic comparison selection.

Validation for this adoption pass is limited to source review, JavaScript syntax and diff inspection. Tests, builds, CI, browser checks, hosted artifact review, current deployment and recovery rehearsal are deferred. Existing publication records remain historical evidence for their exact revisions.

Native Git trailer admission, the new normalization runtime, and the existing
20-minute double-build budget remain unqualified until the deferred execution
pass. A real native finding must fail the current build; this candidate does not
weaken source validation or human authority to populate the pages. Existing main
pushes may publish through the unchanged Akashic-owned Pages path if its gates
succeed; a pin commit is not evidence that they did.

The deferred test pass must update the existing workflow pin constants and live-verifier fixtures for the mandatory expected Relay argument, exact current/recovery profile denials, and bounded provenance/manifest/routes responses. Existing fixtures still describe the previous publisher and HTTP-only verifier; no suite result is claimed for this candidate.

## Manual verification and controlled failure

Run **Deploy akashic** with `mode=current` to rebuild the represented default-branch revision and exercise the normal deployment and receipt path.

Run **Retain Repository Intelligence failure evidence** to supply the intentionally invalid Relay input `max-depth=21`. This dispatch-only workflow has read-only contents and Actions allowances for the selected reusable interface, a concurrency lane separate from Pages, and no build, Pages, OpenID Connect, secret, or deployment path. The reusable job must fail with `RIW-002`, upload no site, and retain its sanitized 30-day failure report. This red run is expected evidence, not a publication regression.

After any successful deployment, download and inspect these 30-day artifacts from the same run:

1. `repository-intelligence-*` for Relay's read-only workflow evidence.
2. `akashic-composed-site-*` for the reviewable final tree.
3. `akashic-composition-evidence-*` for the consumer baseline and non-clobber verification.
4. `akashic-deployment-receipt-*` for the separate deployment receipt.
5. `akashic-live-verification-*` for canonical and fallback observations.

## Recovery and rollback

The fixed rollback point is:

- Akashic revision: `cfa0cb3a948cf57eac9503604c5d19fa42178b2b`
- Relay v1.3 revision: `55587de4ff322931d401e964f5af0716633dd675`
- last known-good Pages run: `35400101977`
- composed-site digest: `sha256:969a3f82abf532ed936c2600fc73045f4df1775185d441168f74724754bcba28`

Relay v1.3 embeds the checkout directory basename in the repository tree payload. Reproduce this point in a directory named `akashic`; the workflow rejects other names. The digest is SHA-256 of newline-terminated compact JSON file records (`bytes`, relative `path`, tagged `sha256`) ordered by Python `Path` components, including `.nojekyll`. This path-component ordering must not be replaced with relative-path string sorting. The original configured digest failed the live rollback gate in run `35812301720`; it was not evidence of a successful rollback.

Pull requests build both `current` and this fixed rollback point in a read-only matrix. Both retain review artifacts; neither configures Pages, uploads a Pages artifact, or deploys. Rollback verification retains a public file inventory and an allowlisted report with expected/actual digests, conclusion, immutable revisions, and run identity for 30 days, including on digest mismatch. A mismatch still fails the build before any Pages upload or deployment. A successful PR proof does not replace the post-merge deployment rehearsal.

To recover, manually run **Deploy akashic** with `mode=rollback-v1.3`. This mode deliberately skips the current Relay review job, so a defect in the current generator cannot block recovery. The workflow checks out the fixed Akashic revision, rebuilds with the fixed Relay v1.3 pin, verifies the exact composed-site digest, retains `akashic-rollback-evidence-*`, and deploys through the same Akashic-owned Pages job. It does not move a branch, rewrite history, change DNS, or grant Relay deployment authority. After service is restored, diagnose the current path and publish a normal forward fix through a reviewed pull request.

Rollback intentionally skips the current Relay review job. GitHub propagates skipped prerequisites through the job dependency chain unless a condition includes an explicit status function. Deployment and live verification therefore use `!cancelled()` plus explicit successful prerequisite results. A failed, skipped, or cancelled build cannot deploy; failed deployment or receipt finalization cannot pass live verification. Receipt finalization keeps its existing `always()` guard to retain failure evidence.

The read-only `repository-intelligence-gates.yml` PR fixture exercises the actual GitHub scheduler with a skipped review ancestor, successful build, and simulated deployment/finalization/live jobs. It substitutes only a fixed test event in the production conditions, checks those conditions for drift, asserts that a PR-denial job stays skipped, and retains a bounded 30-day result report. It has no Pages actions, environment, secrets, or write permissions. This catches the skipped deployment observed in run `35843659061`, which passed the rollback build and uploaded a Pages artifact but never deployed it.

## Lifecycle evidence

Implementation is tracked in [Akashic #185](https://github.com/egohygiene/akashic/issues/185) under [Relay #33](https://github.com/egohygiene/relay/issues/33). Pull-request, exact-head Actions, deployment, manual-rebuild, retained failure, live-route, and rollback-run links are recorded on #185 as they become available. Default-branch, manual, controlled-failure, and live deployment evidence necessarily follow merge because GitHub runs the checked-in workflow from the default branch.
