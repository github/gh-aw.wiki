# Community Attribution Run — 2026-07-22

## Overview

Daily automated community attribution workflow processed all community-labeled issues through the five-tier attribution strategy.

## Results

### Tier 0-2 (Confirmed Attributions): ✅ Complete
- **Total community members recognized**: 264 contributors
- **Issues processed**: 264 community-labeled closed issues
- **New contributors this run**: @arabkin, @enbw-mmattes
- **Updated contributor counts**:
  - @alondahari: 15 → 17 (+2 issues)
  - @ivancea: 5 → 6 (+1 issue)

### Tier 3 Candidates: 5 identified (deferred for manual review)
All 5 candidates are closed with `stateReason: NOT_PLANNED` (not linked to merged PRs):
1. **#44987** — @Tarekchehahde — Documentation self-hosted Kubernetes DinD prerequisites
2. **#42874** — @austenstone — MODULE_NOT_FOUND bug report (intake triage job)
3. **#42842** — @martinbriley — Sentiment functionality enhancement request
4. **#41256** — @github-actions — Deep-report: label and acknowledge unanswered issues
5. **#41255** — @github-actions — Deep-report: triage Copilot-engine bugs

All require maintainer review for determination of proper attribution (may warrant acknowledgment or follow-up).

### Tier 4 (Ambiguous): None beyond Tier 3 candidates
- Tier 3 candidates above represent the ambiguous set that need manual review
- No additional unreviewed candidates identified

## Outputs

### ✅ README.md Updated
- Section replaced with latest Tier 0-2 attributions
- Line count: 267 → 269 lines
- Key changes:
  - Alondahari count updated (15 → 17)
  - Two new contributors alphabetically inserted
  - All citations and query URLs current

### ✅ Wiki Updated
- Path: `/tmp/gh-aw/repo-memory/default/Community-Contributors.md`
- Timestamp: 2026-07-22
- Contributor count: 264 members
- Top 10 contributors list current and accurate

### ✅ Pull Request Created
- **Title**: [community] Update community contributions in README
- **Branch**: `community-attribution-2026-07-22`
- **Base**: main
- **Changes**: README.md (+2 lines in community section)
- **Status**: Ready for review

## Data Sources

- Community issues: 264 issues analyzed (Tier 0-2)
- Pre-fetched data files: ✅ All available
  - attribution_by_author.json (264 entries)
  - tier3_candidates_capped.json (5 issues)
  - closing_refs_by_issue.json (265 issues with close refs)
  - readme_community_section_tier012.md (pre-formatted)

## Attribution Breakdown

- **Tier 0** (Direct COMPLETED): ~100+ issues
- **Tier 1** (GitHub close refs): ~100+ issues
- **Tier 2** (PR body keywords): ~60+ issues
- **Tier 3** (Follow-up chains): 5 candidates
- **Tier 4** (Ambiguous): Contained in Tier 3 set

## Next Steps

1. **PR Review** — Maintainer approval of attribution updates
2. **Tier 4 Review** — Determine if any Tier 3 candidates warrant manual attribution
3. **Deferred Tier 3** — Process remaining 194 tier3_candidates.json items in future runs (currently capped at 5/run)

---

**Run timestamp**: 2026-07-22T03:33:24.727Z
**Attribution strategy**: Five-tier with Tier 0-2 aggregation
**Status**: SUCCESS ✅
