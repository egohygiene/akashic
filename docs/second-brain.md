# Akashic in the Second Brain

**Proposed for review in [#174](https://github.com/egohygiene/akashic/issues/174).**
Keep the accepted [decision register](../DECISIONS.md) intact until maintainer
review through the shared decision process. A private library mirror would
make corrections ambiguous. A central mutable database would also make a
static reader depend on an operator. Use two optional paths with different
permissions.

```text
PRIVATE                                      PUBLIC
Mindcap → Mindgarden review → approval   |
     sanitize and recheck each item      | → candidate → draft PR → human merge
                                         |                            ↓
                                         |                lists + Atlas in Git
                                         |                            ↓
garden node ← revision-bound reference   | ← validated public snapshot
                                         |                 ↘ static Navigator
```

The only writable public source is the reviewed Git change. The diagram
describes a proposal. A clone, local validation and the ordinary static
build work independently of either adapter, hosted storage or a model.

## Who decides

| Authority | Work it retains |
| --- | --- |
| [Mindcap #23](https://github.com/egohygiene/mindcap/issues/23) | Capture, including the original private export. |
| [Mindgarden #42](https://github.com/egohygiene/mindgarden/issues/42), [#48](https://github.com/egohygiene/mindgarden/issues/48) | Private semantic curation, per-item consent, cleanup plan, personal nodes and history. |
| Akashic | Reviewed public entries and descriptions, taxonomy, Atlas places and applicability, metadata, link observations, freshness review, deterministic static projections. |
| [Hygiene #61](https://github.com/egohygiene/hygiene/issues/61) | Cross-project sequencing and the reference journey. |
| [Aether #69](https://github.com/egohygiene/aether/issues/69), [#92](https://github.com/egohygiene/aether/issues/92) | Scoped capabilities and agent execution. No automatic catalog write capability. |
| [Realm #20](https://github.com/egohygiene/realm/issues/20) | Optional local services, credentials and model environment. No private runtime inside the portal. |
| [Relay #40](https://github.com/egohygiene/relay/issues/40) | Reusable validation and publication mechanics after approval. |
| [Pace #25](https://github.com/egohygiene/pace/issues/25) | Fleet focus and dependency views. A surface showing a task cannot approve it. |

## Read path

1. At one full commit, validate lists, index ledgers, [resource metadata](resource-metadata.md)
   and Atlas. Generate the public catalog and a projection from the same
   inputs. Use an explicit allowlist, stable ID order, source paths, the
   represented commit, schema version and content digest. Compare clean
   rebuilds byte for byte. Exclude clock time, machine paths and user data.
2. Mindgarden can import a verified snapshot under its
   [descriptor contract](https://github.com/egohygiene/mindgarden/issues/16).
   Store the tuple (Akashic, resource ID, revision) as a reference on a
   separately identified private node. Local tags enrich that node alone.
   Resolve canonical URL and public description from the pinned Akashic
   source. Never merge identities by label, embedding or approximate URL.
3. On a move retain the ID and reviewed URL aliases. Freeze transitional
   IDs explicitly before a rename. Reject ambiguous aliases. A removed ID
   leaves a historical reference marked unavailable. Deleting the private
   node has no upstream effect.
4. Require a supported major and required fields. Ignore only documented
   additive minor fields. Reject mixed revisions, broken references or a
   bad digest atomically. Retain the last verified view labelled with its
   revision and staleness, or offer the static catalog. No silent fallback
   to scraping, live private lookup or automatic writes.

## Publication path

| Class | Handling |
| --- | --- |
| Public | Reviewed source facts and already public references may be read. |
| Private | Bookmarks, cleanup decisions, preferences, personal associations and query history stay upstream. |
| Review required | A rewritten public fact, placement, new URL, redirect, sensitive entry, removal or alias change needs an explicit human decision. |
| Never transmit | Raw dumps, folder names, tags, notes, local timestamps and paths, accounts, sessions, secrets, identifying URL parameters and private provenance. This applies to logs, filenames, errors and PR text too. |

Allow only a fresh opaque candidate identifier, supported packet version,
public HTTPS URL, public title and factual description, optional public
placement, public evidence reference and approval bound to that exact
sanitized item. Never derive IDs from a private path. Before crossing the
boundary, a human reads the *whole* proposed packet and its metadata.
A change invalidates approval. An unknown field, unresolved permission,
sensitive URL or missing proof stops the entire packet upstream.

Validate again before any logging or draft creation. Return a fixed reason
such as invalid format, approval required, identity conflict or needs review
to the private caller. Never echo rejected content. A verified exact repeat
is a no-op. A collision, redirect or partial match goes to a human without
editing an entry. Review the diff, evidence, counts and applicability using
normal collection rules. A maintainer chooses whether to merge. Capture
approval never grants merge, deployment, recategorization or deletion rights.

## Independent gates

- Reuse [#41](https://github.com/egohygiene/akashic/issues/41) for existing
  intake and freshness practice. [#42](https://github.com/egohygiene/akashic/issues/42)
  owns local search and Navigator. Its research pause stays in force.
  The [paper exercise](network-of-thought.md) changes no rankings or runtime.
- After boundary review, [#176](https://github.com/egohygiene/akashic/issues/176)
  can demonstrate a deterministic rebuild and a consumer rejecting a stale
  fixture using public data alone.
- Independently, [#175](https://github.com/egohygiene/akashic/issues/175)
  needs the approved private handoff contract and a synthetic rejection
  suite before even a draft adapter. Test note leakage, URL secrets,
  duplicate delivery, revoked approval and unknown fields first.
- Only after both pass should the owning teams test round-trip references.
  Either may remain absent indefinitely. Keep the ordinary Markdown PR
  and static reading paths usable throughout.
