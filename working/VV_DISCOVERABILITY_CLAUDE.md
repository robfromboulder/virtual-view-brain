# Discoverability: Claude Runbook

> Tune the descriptions, topics and README openings of the four virtual view repos for GitHub search and web search, joined by a shared `virtual-views` topic.
>
> **Branch:** `discoverability` · **Blocked-by:** —

## Running Tests

No automated tests cover descriptions, topics or README openings. Re-run the baseline queries instead.

### Step 1 — re-measure ranks ← NEW in this branch

```bash
q() { r=$(gh api -X GET search/repositories -f q="$1" -f per_page=50); echo "$1 | $(echo "$r" | jq .total_count) | $(echo "$r" | jq -r '[.items[].full_name] | to_entries | map(select(.value|startswith("robfromboulder/"))) | map("\(.value|sub("robfromboulder/";""))#\(.key+1)") | join(" ")')"; }
q "virtual views"; q "trino mcp"; q "trino lineage"; q "trino connector"; q "trino metastore"; q "trino views"
```

**Expected:** each query from the baseline table in `VV_DISCOVERABILITY_FINDINGS.md`, compared with its baseline rank. GitHub's search API allows 30 queries a minute, so run the full table in batches.
