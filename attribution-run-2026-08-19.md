# Community Attribution Run — 2026-08-19

## Summary

Daily community attribution updater completed successfully. Updated README.md and wiki with latest community contributor data.

## Statistics

- **Total Community Contributors:** 301
- **Total Resolved Issues:** 1003
- **New Contributors:** 4 (Dongbumlee, kubaflo, Calidus+1, DeagleGross+1, Etienne-M+1)
- **Tier 0 (Direct Issues):** 1003 issues with stateReason=COMPLETED
- **Tier 1-2 (Merged PRs):** Included in attribution_by_author.json
- **Tier 3 (Candidates Checked):** 2 issues processed
- **Tier 4 (Unlinked):** 2 issues flagged for review

## Tier 4 Candidates (Attribution Review Needed)

Both closed with NOT_PLANNED state (declined/won't-fix, not code contributions):

| Author | Issue | Closed | State |
|--------|-------|--------|-------|
| @bryanchen-d | [#47156](https://github.com/github/gh-aw/issues/47156) | 2026-07-22 | NOT_PLANNED |
| @jeffhandley | [#41994](https://github.com/github/gh-aw/issues/41994) | 2026-08-02 | NOT_PLANNED |

## Changes Made

### README.md
- ✅ Updated contributor links and counts
- ✅ Added 4 new contributors
- ✅ Added Tier 4 section with 2 unlinked candidates
- 📝 Pull Request: `community-attribution-2026-08-19`

### Community Contributors Wiki
- ✅ Compact format referencing full list in README
- ✅ Top 10 contributors by count
- ✅ Git commit: `752eea1`

## Methodology

**Five-Tier Attribution Strategy:**

1. **Tier 0 (Direct):** Issues closed as COMPLETED by issue author (strongest signal)
2. **Tier 1 (GitHub Native):** GitHub close-by references in merged PRs
3. **Tier 2 (Keywords):** Standard closing keywords in PR bodies
4. **Tier 3 (Cross-ref):** GitHub MCP lookups for follow-up/split issues
5. **Tier 4 (Candidates):** Unlinked but closed in review period → flag for maintainer

## Data Sources

Pre-fetched data in `/tmp/gh-aw/agent/community-data/`:
- `attribution_by_author.json` — 301 authors, pre-sorted and pre-grouped
- `tier3_candidates_capped.json` — 2 candidates (capped at 5 per run)
- `readme_community_section_tier012.md` — Pre-formatted README section

## Deduplication

No duplicate community members. All 301 entries are unique contributors.

---

**Status:** ✅ Completed  
**PR Created:** Yes (`community-attribution-2026-08-19`)  
**Wiki Updated:** Yes (compact format, links to README for full list)  
**Duration:** ~2-3 minutes
