# Discoverability: Decision Record

## Problem

The four virtual view repos carry no topics, and their descriptions miss the words people search with. GitHub's plain repo search matches only name, description and topics, so a word absent from those three never finds the repo. Once every query word matches, results rank mainly by stars, so these repos (1 to 18 stars) are found only through narrow queries whose words they carry. The ecosystem's own term is unfindable: "virtual views" returns 2,061 repos and none of the four in the top 50. Web search shows a repo as `GitHub - <owner>/<repo>: <description>`, which leaves few characters of description in the title link, and takes its snippet mainly from the README's first paragraph.

These mechanics were measured on 2026-12-01 for mini-brain-toolkit, whose description and topics were tuned the same day. The toolkit's registry and `SKILL.md` findings don't apply here, since none of these four repos is a skill.

## Baseline, before any change (2026-12-01)

| Repo | Stars | Forks | Description | Topics | Views, 14 days to 2026-12-01 |
|---|---|---|---|---|---|
| viewzoo | 18 | 3 | Lightweight storage for Trino views | none | 7 from 6 uniques; referrers Bing 2, Google 1 |
| viewmapper | 12 | 0 | Agentic schema mapper for Trino views | none | 1 from 1 |
| virtual-view-manifesto | 2 | 0 | Use SQL views as data contracts for apps and agents | none | 0 |
| virtual-view-brain | 1 | 0 | Brain for virtual view projects 🧠 | none | 0 |

GitHub repo search, best match, ranks in the top 50 (total results in parentheses):

| Query | Results | Ranked |
|---|---|---|
| trino views | 9 | viewzoo 1, viewmapper 2 |
| trino view | 10 | viewzoo 1, viewmapper 2 |
| trino view storage | 1 | viewzoo 1 |
| trino schema | 43 | viewmapper 2 |
| trino agent | 37 | viewmapper 2 |
| sql views data contracts | 7 | manifesto 1 |
| data contracts views | 128 | manifesto 4 |
| data contract sql | 359 | manifesto 8 |
| virtual views | 2,061 | none |
| virtual view | 2,538 | none |
| trino connector | 138 | none |
| trino metastore | 72 | none |
| trino connector postgres | 3 | none |
| trino without metastore | 2 | none |
| trino mcp | 55 | none |
| trino mcp server | 32 | none |
| trino claude | 12 | none |
| trino lineage | 15 | none |
| sql view lineage | 15 | none |
| schema evolution views | 7 | none |
| zero downtime schema migration | 77 | none |
| trino iceberg views | 3 | none |
| view hierarchy | 1,206 | none |
| view dependencies | 2,189 | none |
| sql views | 12,327 | none |
| trino | 3,572 | none |
| mini-brain | 534 | none of the four (mini-brain-toolkit 4) |

**Where the gaps are winnable.** "trino mcp" is led by tuannvm/mcp-trino (125 stars), and the rest of its top 8 hold 5 to 41 stars, so viewmapper at 12 would place among them once its description says MCP. "trino lineage" is led by repos of 0 to 8 stars. "trino connector" and "trino metastore" miss viewzoo only because its description says neither word.

**Topic pages** (repos carrying the topic; repos above the star count in parentheses): `trino` 450 (63 above 18), `trino-plugin` 25 (5 above 18), `trino-connector` 1, `trinodb` 35, `sql-views` 46 (1 above 12), `metastore` 22, `hive-metastore` 90, `data-contracts` 421 (47 above 2), `data-contract` 59, `schema-evolution` 125 (26 above 2), `schema-migration` 198, `zero-downtime` 335, `data-lineage` 740, `lineage` 379, `dependency-graph` 1,415, `mermaid` 3,310, `iceberg` 575, `data-architecture` 290, `manifesto` 301, `project-memory` 294, `virtual-views` 1, `mini-brain` 0. The nearest neighbours' topics: Trino plugins use `trino`, `trino-plugin`, `trinodb`, `trino-connector`, `java`, `sql`; Trino MCP servers use `mcp`, `mcp-server`, `trino`; lineage tools use `data-lineage`, `lineage`, `sql-lineage`; data-contract projects use `data-contracts`, `data-contract`, `data-engineering`, `data-mesh`.

## Preferred approach: name each repo in its searchers' words, joined by one shared topic

| Aspect | Detail |
|---|---|
| Surfaces | Repo description and topics, set in repo settings; README openings later |
| Shared topic | `virtual-views` on all four, a topic page that lists only this family and one other repo |
| Toolkit change | `mini-brain` replaces `architecture` among mini-brain-toolkit's 20 topics, GitHub's maximum |
| Style | No closing period, matching Rob's other repos |

- **Keeps what ranks.** "Trino" and "views" stay in the viewzoo and viewmapper descriptions, which lead "trino views" today.
- **Adds the missing query words.** Connector and metastore for viewzoo; dependencies, MCP, Claude and Mermaid for viewmapper, with lineage carried by its topics only; virtual views, schema evolution and zero downtime for the manifesto.
- **Small topic pages over large ones.** At these star counts a repo is seen on `trino-plugin`, `sql-views`, `metastore` and `virtual-views`, not on `mcp` or `java`; the large topics stay only as plain-search tokens.

Descriptions approved by Rob on 2026-12-01:

- viewzoo: "Trino connector that stores views in PostgreSQL or files in git, without a Hive metastore or object storage"
- viewmapper: "Agentic mapper for Trino view dependencies, with Mermaid diagrams in Claude through MCP"
- virtual-view-manifesto: "Virtual views: use SQL views as data contracts for apps and agents, with zero-downtime schema evolution"
- virtual-view-brain: "Long-term project memory for AI coding agents working on virtual views for Trino". It carries "virtual views", the term all four descriptions or topics now share, and "project memory", mini-brain-toolkit's search phrase; the `mini-brain` topic carries the brain's own name into plain search.

## Alternatives considered

- **A colon-led brain description** — "Mini-brain for the virtual view projects on Trino: long-term project memory for AI coding agents" was rejected by Rob: it reads as though Trino might be the long-term memory.
- **Other brain descriptions without a colon** — "Long-term memory for AI coding agents working on virtual view projects for Trino" drops "project memory" and the plural "virtual views"; "Mini-brain that gives AI coding agents long-term memory of the virtual view projects for Trino" spends its opening on a name the `mini-brain` topic already carries.
- **"Lineage" in viewmapper's description** — "Agentic mapper for Trino view dependencies and lineage, with Mermaid diagrams in Claude through MCP" wrapped to four lines in the About box, leaving "MCP" alone on the last. Rob also cut "lineage" as a word the project doesn't use much, and kept the `lineage` and `data-lineage` topics, which still match the word in plain search.
- **Large topics for reach** — `ai-agents` (364,523 repos), `mcp` and `java` as page placements were rejected: a low-star repo is never seen on those pages. `mcp` and `java` stay only as tokens.
- **`presto` and `starburst` topics** — rejected: Presto is outside the ecosystem's scope, and `starburst` could read as official endorsement, which every README disclaims.

## Follow-on channels

Lists where a repo could be added, found during this item's research and left out of its scope. Each needs its own look at submission rules before anything is submitted.

| Channel | Repo it fits | What it is | Not yet known |
|---|---|---|---|
| nineinchnick/trino-plugin-index | viewzoo | "A list of third-party Trino plugins and Trino versions they're compatible with" (2 stars on 2026-12-01); its owner also maintains several Trino connectors | How entries are added, and whether a Trino-version column suits viewzoo's per-version releases |
| An awesome-mcp-servers list | viewmapper | Curated lists of MCP servers; several repos use the name | Which list is the main one, its categories, and its submission rules |
| AltimateAI/awesome-data-contracts | virtual-view-manifesto | "A curated list of awesome blogs, videos, tools and resources about Data Contracts" (205 stars on 2026-12-01) | Its submission rules, and whether a written guide fits its sections |

## What this doesn't solve

- Broad queries ("trino", "sql views", "view dependencies") rank by stars, and wording can't lift these repos there.
- "Lineage" usually means column-level lineage; viewmapper maps view-level dependencies, so a searcher reaching it through the lineage topics may want columns and leave.
