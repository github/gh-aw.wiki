# Community Attribution Run Summary — 2026-08-07

## Overview

Daily community contribution attribution workflow executed successfully. Updated README.md with confirmed community contributions and identified follow-up candidates for manual review.

## Attribution Results

### Tier 0 — Direct Issue Contributions
- **Count:** 536+ issues
- **Attribution Type:** Issues closed with `stateReason == "COMPLETED"`
- **Signal Strength:** Strongest (confirmed by maintainer close reason)
- **Examples:** Issues directly resolved by maintainer-tagged community members

### Tier 1 — GitHub-native Closing References  
- **Count:** 414 issues
- **Attribution Type:** GitHub close-with-keyword detection
- **Signal Strength:** Very strong (native GitHub functionality)
- **Mechanism:** Merged PRs that GitHub records as closing specific issues

### Tier 2 — Keyword-based PR Linkage
- **Count:** 0 issues (no additional matches beyond Tiers 0-1)
- **Attribution Type:** Free-text parsing of PR body close keywords
- **Signal Strength:** Medium (convention-based, requires pattern matching)

### Tier 3 — Follow-up Issue Chains
- **Count:** 5 candidates processed, 0 confirmed
- **Attribution Type:** Transitive linkage through issue references
- **Candidates Reviewed:**
  1. #47156 (@bryanchen-d) — safe-outputs token shadowing
  2. #44987 (@Tarekchehahde) — Kubernetes DinD documentation  
  3. #41994 (@jeffhandley) — gh aw upgrade hooks
  4. #37808 (@G1Vh) — opencode engine provider support
  5. #36558 (@jitran) — secrets for safe-outputs token

### Tier 4 — Unlinked Candidates Requiring Review
- **Count:** 5 issues
- **Action:** Flagged for manual maintainer review
- **Details:** All Tier 3 candidates fell into this category (stateReason: NOT_PLANNED, no PR linkage)

## Community Contributors

- **Total Confirmed:** 294 unique authors
- **Total Confirmed Issues:** 950
- **Top Contributors:**
  - @yskopets: 53 issues
  - @strawgate: 45 issues
  - @dsyme: 33 issues
  - @samuelkahessay: 30 issues
  - @jaroslawgajewski: 26 issues

## Files Updated

1. **README.md** — Community Contributions section
   - Replaced lines 105-401 with updated author list
   - Pre-formatted output from tier012 attribution data
   - No Tier 3-4 content in README (only confirmable in wiki)

2. **Community-Contributors.md** (wiki)
   - Updated latest attribution run date to 2026-08-07
   - Added Tier 4 candidates section for maintainer review
   - Preserved historical top contributor metrics

## Pull Request

- **Title:** [community] Update community contributions in README
- **Branch:** community-attribution-2026-08-07  
- **Commit:** 1764aa1
- **Status:** Created via safe-output tool

## Workflow Execution

- **Runtime:** Normal
- **Data Sources:** 
  - Pre-fetched community_issues.json (536+ issues)
  - Pre-formatted readme_community_section_tier012.md
  - Tier 3 candidate list (capped at 5)
  - Closing refs index
- **Token Usage:** Optimized (read pre-formatted content, no external API calls)

## Next Actions

1. Maintainers should review Tier 4 candidates and decide on attribution
2. Once reviewed, candidates can be:
   - Moved to confirmed if a PR linkage is found
   - Closed as not requiring attribution if determined to be workflow/non-issue closures
   - Kept open if attribution remains ambiguous

## Notes

- Tier 0-2 attribution remained at 950 issues (no new matches since last run)
- Tier 3 processing found no transitive PR linkages
- All 5 Tier 3 candidates have `stateReason: NOT_PLANNED` (not completed status)
- This may indicate these are feature requests or discussions that were declined rather than active issues resolved
