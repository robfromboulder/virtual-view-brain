# Discoverability: Implementation Plan

## Objective

Set the description and topics of viewzoo, viewmapper, virtual-view-manifesto and virtual-view-brain so that GitHub search and web search reach them through the words their audiences use, with `virtual-views` as a topic shared by all four, and add `mini-brain` to mini-brain-toolkit's topics in place of `architecture`. Descriptions and topics change in repo settings, with no commit. README openings follow in a later step. No release is cut for any of it.

## Context

See `VV_DISCOVERABILITY_FINDINGS.md` in this directory for the baseline, the decision record and alternatives considered.

## What changes

**Repo settings (step 1).**

| Repo | Description | Topics |
|---|---|---|
| viewzoo | Trino connector that stores views in PostgreSQL or files in git, without a Hive metastore or object storage | `virtual-views` `trino` `trino-plugin` `trino-connector` `trinodb` `sql-views` `views` `metastore` `hive-metastore` `postgresql` `git` `java` `sql` `data-engineering` |
| viewmapper | Agentic mapper for Trino view dependencies and lineage, with Mermaid diagrams in Claude through MCP | `virtual-views` `trino` `trinodb` `sql-views` `views` `data-lineage` `lineage` `dependency-graph` `mermaid` `mcp` `mcp-server` `model-context-protocol` `claude` `claude-desktop` `langchain4j` `java` |
| virtual-view-manifesto | Virtual views: use SQL views as data contracts for apps and agents, with zero-downtime schema evolution | `virtual-views` `trino` `sql-views` `views` `sql` `data-contracts` `data-contract` `schema-evolution` `schema-migration` `zero-downtime` `iceberg` `data-architecture` `database-design` `postgresql` `manifesto` |
| virtual-view-brain | Open: see below | `virtual-views` `mini-brain` `trino` `project-memory` `claude-code` `claude-md` `context-engineering` |
| mini-brain-toolkit | Unchanged | Replace `architecture` with `mini-brain`; the other 19 stay |

**README openings (step 2, later).**

- virtual-view-manifesto: the first paragraph opens "Classical SQL views are boring schema decoration…" and never says "data contracts". Lead with one defining sentence and keep the hook. The edit goes in `sections/00-header.md`, then `build.sh` regenerates `README.md`.
- virtual-view-brain: the README is images only, so search engines and `in:readme` queries see only alt text. Add one or two plain sentences after the image block saying what the repo is and that mini-brain-toolkit builds it.
- viewzoo, optional: "Postgresql" to "PostgreSQL" in the opening sentence, and mention that the storage directory can be a git checkout.
- viewmapper, optional: name dependencies and Mermaid diagrams in the opening sentence.

## Interaction with existing code

| Existing code | Interaction | Risk |
|---|---|---|
| Hero and card SVGs in each README | None; their text is alt text, not changed | None |
| viewzoo README badges pinned to `blob/v483` | None | None |
| mini-brain-toolkit's DISTRIBUTION baseline in mbt-brain | Swapping one topic changes the toolkit's measured surface | Note the swap in that item's log so its re-measure accounts for it |

## Testing approach

No automated tests read descriptions or topics. Checks by hand are in `VV_DISCOVERABILITY_TESTING.md`.

## Implementation sequence

1. Settle the virtual-view-brain description.
2. Set descriptions and topics with `gh repo edit` for the four repos and the toolkit's topic swap.
3. Check the About boxes and the `virtual-views` and `mini-brain` topic pages.
4. Later: README openings, each through a PR in its own repo.
5. Re-measure against the baseline in a few months.

## Scope boundary — what this does NOT include

- Listing in other channels: nineinchnick/trino-plugin-index for viewzoo, awesome-mcp-servers for viewmapper, AltimateAI/awesome-data-contracts for the manifesto. Each is a candidate follow-on item.
- Repo social preview images and homepage URLs.
- The profile README.
- Any change to mini-brain-toolkit beyond the one topic swap.

## Open issues

1. The virtual-view-brain description, with no colon, and not readable as Trino being the memory. Rob's starting point: "Long-term memory for agents working on virtual view projects using Trino".
