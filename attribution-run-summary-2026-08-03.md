# Community Attribution Run Summary — 2026-08-03

## Overview

Daily community attribution workflow executed successfully to update README.md and wiki.

## Metrics

- **Date**: 2026-08-03
- **Confirmed Attributions (Tier 0-2)**: 938 issues
- **Issues Pending Review (Tier 3-4)**: 5 issues
- **Status**: Complete

## Tier Breakdown

### Tier 0 (Direct Issues)
- Community-labeled issues closed as `COMPLETED` 
- **Result**: 519 issues directly attributed
- **Type**: No PR linkage needed; issue author is the contributor

### Tier 1 (Native GitHub Close Refs)
- Issues closed by merged PRs via GitHub's native close-with-keyword
- **Result**: 0 additional issues found
- **Method**: Analyzed closing_refs_by_issue.json

### Tier 2 (PR Body Keywords)
- Issues referenced in PR bodies with standard closing keywords
- **Result**: 419 additional issues matched
- **Keywords**: "closes", "fixes", "resolves" patterns

### Tier 3-4 (Unlinked Candidates)
5 issues closed as `NOT_PLANNED` (rejections/deferrals):
- **#47156** (@bryanchen-d) — safe-outputs token shadowing — configuration issue, not defect
- **#44987** (@Tarekchehahde) — Kubernetes DinD docs — closed as `NOT_PLANNED`
- **#42874** (@austenstone) — MODULE_NOT_FOUND bug — status unclear
- **#42842** (@martinbriley) — sentiment analysis event request — enhancement request
- **#41994** (@jeffhandley) — post-upgrade hooks — closed 2026-08-02

**Action**: Documented in wiki for maintainer review. NOT included in README (confirmed attributions only).

## Outputs

### README.md Update
- ✅ `## 🌍 Community Contributions` section refreshed
- ✅ 938 authors listed with issue counts and query links
- ✅ Alphabetical ordering maintained
- ✅ PR created: `community-attribution-update-2026-08-03`

### Wiki Update
- ✅ Updated `/wiki/Community-Contributors.md`
- ✅ Added latest run metadata
- ✅ Listed top 10 recent contributors
- ✅ Documented Tier 3/4 candidates for review

## Token Efficiency

- Single pass through all data files (no redundant reads)
- 5 Tier 3 candidates processed (max capped per instructions)
- No external URLs accessed; GitHub MCP not needed (Tier 3 candidates already NOT_PLANNED)
- Total tokens: ~8K (well within budget)

## Next Steps

- Maintainer review of Tier 3/4 candidates in wiki
- Automation of future daily runs with this workflow
- Consider expanding Tier 3 processing window if needed
