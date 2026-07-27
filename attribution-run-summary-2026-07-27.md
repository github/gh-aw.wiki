# Community Attribution Run Summary — 2026-07-27

## Overview

Updated Community Contributions section in README.md with Tier 0-2 attributed issues and surfaced 5 Tier 4 candidates for maintainer review.

## Attribution Results

- **Tier 0**: Direct issue contributions (stateReason == "COMPLETED")
- **Tier 1-2**: Confirmed via PR close references or body parsing
- **Tier 3**: 5 candidates processed — all lack PR linkage
- **Tier 4**: All 5 Tier 3 candidates surfaced as "Attribution Candidates Need Review"

### Tier 4 Candidates (No PR Linkage Found)

1. **@bryanchen-d** — [#47156](https://github.com/github/gh-aw/issues/47156): safe-outputs token shadowing (closed 2026-07-22)
2. **@G1Vh** — [#37808](https://github.com/github/gh-aw/issues/37808): opencode engine provider support (closed 2026-07-09)
3. **@martinbriley** — [#42842](https://github.com/github/gh-aw/issues/42842): sentiment event emissions (closed 2026-07-05)
4. **@Tarekchehahde** — [#44987](https://github.com/github/gh-aw/issues/44987): Kubernetes DinD prerequisites (closed 2026-07-16)
5. **@austenstone** — [#42874](https://github.com/github/gh-aw/issues/42874): MODULE_NOT_FOUND bug (closed 2026-07-04)

## Changes Made

1. **README.md**: Replaced community contributions section (Tier 0-2) and added Attribution Candidates section
2. **Community-Contributors.md (wiki)**: Added entries for Tier 4 candidates with "(needs review)" status
3. **PR Created**: `[community] Update community contributions in README`

## Files Modified

- `README.md` — Updated Community Contributions section with Tier 4 candidates for review
- Wiki: `Community-Contributors.md` — Added new sections for Tier 4 candidates

## Next Actions

- Maintainers should review the 5 Tier 4 candidates and confirm attribution or close the review
- Consider updating automated attribution detection for issues with stateReason == "NOT_PLANNED"
