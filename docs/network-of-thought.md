# Network of Thought · a paper navigation study

**Decision for [#186](https://github.com/egohygiene/akashic/issues/186)** — iterate on a
text-first mockup. Defer implementation, graph tooling and changes to the
[search research baseline](../research/search/README.md). This is a hypothesis about
finding one's place in a library. It makes no claim to model human cognition.

A mind map typically starts with one topic and branches. A knowledge graph
records entities and relations. Here the proposed unit of interaction is
a **question, current focus and reversible route to evidence**. Two readers
can ask different questions about a single source, see different next
steps and still agree on where a claim came from.

## Patterns reviewed on 2026-12-26

| Reference | Useful move | Limit in this catalog |
| --- | --- | --- |
| [Shneiderman's task taxonomy](https://www.cs.umd.edu/~ben/papers/Shneiderman1996eyes.pdf) | Overview, filter, details, relate and history suggest explicit levels and a return route. | A complete overview of thousands of items can obscure the current question. |
| [Cytoscape.js neighborhoods](https://js.cytoscape.org/#eles.neighborhood) | Start from immediate neighbors and filter by relationship. | Adjacency alone cannot distinguish a citation from a suggested alternative. |
| [D3 zoom](https://d3js.org/d3-zoom) | Keep a focal point when changing scale. | Geometric magnification alone provides no semantic level or keyboard route. |
| [WAI-ARIA tree view](https://www.w3.org/WAI/ARIA/apg/patterns/treeview/) | Distinguish focus from selection and support type-ahead in a hierarchy. | A tree is useful for taxonomy. Multiple parents and history need separate links. Prefer ordinary headings, links and buttons for this trial. |

Three candidates use the same public facts. **A, an annotated list**, is the
control. Search is fast for a known name but a change of list loses the
question. **B, a focus page with a trail**, presents three next steps with
reasons and a persistent return link. Repeated context costs space.
**C, a zoomable local map**, might help compare branches. Overlap, keyboard
ordering and motion costs make it the last candidate to test. Positions
would be disposable, with the same ordered links below.

## Walk through B

Start at Akashic revision
[b4039a6](https://github.com/egohygiene/akashic/tree/b4039a6081e03374061a32bc8c763932c0572c60).
Use these ordinary links in order or jump directly to a numbered heading.
The mockup is static. No visit is recorded.

### 1. Landscape

**Question** — Can I prepare a map before losing service?

Start in [Travel and Mobility](../lists/travel-and-mobility/README.md#maps-language-money-time-and-weather).
The maps section points to two offline options and a database. Follow
[the options](#2-neighborhood). A reader asking about geographic data
could instead start at [the database](#4-evidence).

### 2. Neighborhood

**Travel → Maps → Offline tools** · [Back to the question](#1-landscape)

The travel note explicitly links to the
[software section](../lists/awesome-abundance/free-and-open-source-software/README.md#internet-communication-and-media).
Pick [Organic Maps](#3-focus) or inspect the neighboring OsmAnd entry there.
These are alternative tools. The note does not rank them.

### 3. Focus

**Organic Maps** · [Up one level](#2-neighborhood) · [Zoom out](#1-landscape)

| Next step | Relationship and basis |
| --- | --- |
| [Inspect the catalog entry](https://github.com/egohygiene/akashic/blob/b4039a6081e03374061a32bc8c763932c0572c60/lists/awesome-abundance/free-and-open-source-software/README.md#L108) | Source for the offline navigation description. |
| [Trace the data](#4-evidence) | The description names OpenStreetMap. This is a reading of the text, not a new Atlas assertion. |
| [Compare OsmAnd](https://github.com/egohygiene/akashic/blob/b4039a6081e03374061a32bc8c763932c0572c60/lists/awesome-abundance/free-and-open-source-software/README.md#L109) | Suggested alternative sharing a named data source. Its distribution options differ. |

### 4. Evidence

[OpenStreetMap in Scientific Research](https://github.com/egohygiene/akashic/blob/b4039a6081e03374061a32bc8c763932c0572c60/lists/scientific-research/README.md#L62)
describes the geographic database. That entry cannot establish whether your
device has a current local download. Verify that separately before travel.

Example trail for the first reader — Travel → offline tools → Organic Maps
→ data source. [Return to the focused tool](#3-focus) or
[start again](#1-landscape). For a direct arrival, use browser Back.
A deployed version would display only the actual route, with a clear-history
control and a visible “No previous step” for a fresh visit.

## Projection rules to test

- **Browse** uses collection, section and broader/narrower concepts.
  **Evidence** uses explicit links, source paths, revision and quote context.
  Label proposed similarity separately. Show conflicting claims side by
  side with their sources. An alternative alone establishes no contradiction.
- **Time** orders represented revisions separately from observed dates and
  the reader's own sequence. Mark undated evidence unknown. Show the diff
  between two named revisions before suggesting a change in meaning.
- **Focus** limits suggestions to three, with a count and “show more”.
  Preserve focus across levels. Mark unvisited branches from session state
  only. Keep all journey state private and disposable under the
  [library boundary](second-brain.md).
- In every view provide a heading, current item, ordered reasons and source
  links. Use Tab and Enter, visible Back and Up controls and a labelled
  search field. An optional command palette can mirror those actions with
  Escape returning focus. Never require a shortcut, color, dragging, motion
  or a pointer. If there are no neighbors, offer search and return.

## Comparative check

In this paper pass A can reach all three entries, B exposes the reason for
the cross-list jump and a return in place, and C has no demonstrated
benefit yet. No user timing or usability result is claimed.

At the next approved research gate, alternate A and B first. Ask readers
to find an offline tool, identify the evidence for its data source, name
an unvisited alternative and return to their starting section. Repeat from
the database direction with keyboard and screen reader users. Record task
completion, mistaken evidence claims, wrong turns and independent return
separately with consent. Reject a model if a source becomes harder to
identify or a task requires a pointer. Try C only if B still loses context.
Keep private journeys in [Mindgarden #40](https://github.com/egohygiene/mindgarden/issues/40).
