# Community Contributors

See the [Community Contributions](https://github.com/github/gh-aw#-community-contributions) section in README.md for the full list of attributed community issues (467 resolved as of 2026-05-08).

## Recent Additions (2026-05-07 through 2026-05-08)

### Newly Attributed (Tier 0)
- @anthonymastreanvae: [#30897](https://github.com/github/gh-aw/issues/30897) `gh aw compile` pins `actions/github-script@v8` to the v9 SHA when dynamic resolution fails
- @yskopets: [#30872](https://github.com/github/gh-aw/issues/30872) add_comment.cjs: invocation.workflowRepo resolved but discarded when building footer run URL
- @kkruel8100: [#30867](https://github.com/github/gh-aw/issues/30867) [compiler-bug] Cross-repo safe-outputs PR creation broken — allowed-repos ${{ }} expressions never resolved, all dynamic workflows affected
- @bryanchen-d: [#30866](https://github.com/github/gh-aw/issues/30866) AWF JSON-config printf emits unescaped `$schema`, bash expands to empty key, AWF rejects with `config. is not supported`
- @norrietaylor: [#30733](https://github.com/github/gh-aw/issues/30733) safe-outputs: update-project co-presence regresses handler-derived issues:write to issues:read in minted App token

### Pending Review (Tier 3)
- @JamesNK: [#28868](https://github.com/github/gh-aw/issues/28868) Hang and timeout while running workflow
- @askpaisa: [#28389](https://github.com/github/gh-aw/issues/28389) create_pull_request returns patch file instead of creating PR when multiple PRs exist
- @viktoriyabogdanova: [#27556](https://github.com/github/gh-aw/issues/27556) [aw-failures] Workflow timing out at 40min — MCP get_file_contents 37–71s per call, LLM turns 4–10min
- @Ray961123: [#26175](https://github.com/github/gh-aw/issues/26175) Question: Why do some GitHub Actions steps intermittently have no logs (data-log-url) after completion?
- @samuelkahessay: [#22585](https://github.com/github/gh-aw/issues/22585) Feature request: force-rerun semantic for workflow_dispatch against the same bound issue

## Recent Additions (2026-04-27 through 2026-04-28)

- @b2pacific: [#28720](https://github.com/github/gh-aw/issues/28720) Agentic plan: strengthen engines table wrapper coverage (#28716)
- @danielmeppiel: [#28678](https://github.com/github/gh-aw/issues/28678) Feature request: first-class label-name filter on `pull_request_target.types: [labeled]` (avoid red "skip via exit 1" idiom)
- @JamesNK: [#28867](https://github.com/github/gh-aw/issues/28867) Only push repo memory on success
- @JamesNK: [#28704](https://github.com/github/gh-aw/issues/28704) repo-memory file size limits are very small
- @mdashrraf: [#28657](https://github.com/github/gh-aw/issues/28657) was curious how gh-aw thinks about agent actions...
- @NikolajBjorner: [#28812](https://github.com/github/gh-aw/issues/28812) Gh add does not recursively include shared markdowns
- @PureWeen: [#28767](https://github.com/github/gh-aw/issues/28767) Activation job missing pull-requests:write for slash_command reactions on PR comments
- @theletterf: [#28895](https://github.com/github/gh-aw/issues/28895) PR labels can be applied too late for opened-event required-label checks
- @theletterf: [#28691](https://github.com/github/gh-aw/issues/28691) Safe-output sanitizer escapes template delimiters inside GitHub suggestion blocks
- @theletterf: [#28672](https://github.com/github/gh-aw/issues/28672) shared/apm.md checkout step fails in private caller repos with metadata-only token

## Recent Additions (2026-04-23 through 2026-04-26)

- @sg650: [#28612](https://github.com/github/gh-aw/issues/28612) Add `gh aw run` guidance to the dispatcher agent template
- @mrjf: [#28471](https://github.com/github/gh-aw/issues/28471) create_pull_request 100-file limit counts full branch diff, not per-push diff
- @edgeq: [#28315](https://github.com/github/gh-aw/issues/28315) [Bug] protected-files object form fails compilation despite being documented
- @edgeq: [#28308](https://github.com/github/gh-aw/issues/28308) [Bug] gh aw add writes short-form source: path that breaks gh aw update for cross-repo workflows
- @petercort: [#28307](https://github.com/github/gh-aw/issues/28307) gh aw audit hangs on GitHub Runner output when job step names contain angle brackets

## Recent Additions (2026-04-20 through 2026-04-22)

- @ahmadabdalla: [#27473](https://github.com/github/gh-aw/issues/27473)
- @bbonafed: [#27472](https://github.com/github/gh-aw/issues/27472)
- @corygehr: [#27638](https://github.com/github/gh-aw/issues/27638)
- @Daidanny008: [#27402](https://github.com/github/gh-aw/issues/27402)
- @JasonYeMSFT: [#27424](https://github.com/github/gh-aw/issues/27424)
- @jtracey93: [#26176](https://github.com/github/gh-aw/issues/26176)
- @microsasa: [#27715](https://github.com/github/gh-aw/issues/27715)
- @PureWeen: [#27655](https://github.com/github/gh-aw/issues/27655)
- @tinytelly: [#27282](https://github.com/github/gh-aw/issues/27282)
- @verkyyi: [#27407](https://github.com/github/gh-aw/issues/27407)
- @zkoppert: [#27741](https://github.com/github/gh-aw/issues/27741)

## Recent Additions (2026-04-19 through 2026-04-20)

### @bbonafed

- [#26719](https://github.com/github/gh-aw/issues/26719) pre-steps outputs unavailable to safe_outputs/conclusion/activation jobs that mint GitHub App tokens — 2026-04-19 — direct issue

### @jsoref

- [#27230](https://github.com/github/gh-aw/issues/27230) Types of parameters 'options' and 'encoding' are incompatible. -- Type 'string' is not assignable to type 'WriteFileOptions | undefined'. — 2026-04-19 — direct issue

## Recent Additions (2026-04-16 through 2026-04-18)

- @AlexDeMichieli: [#26645](https://github.com/github/gh-aw/issues/26645)
- @bbonafed: [#26045](https://github.com/github/gh-aw/issues/26045)
- @bmerkle: [#26621](https://github.com/github/gh-aw/issues/26621)
- @bryanchen-d: [#26696](https://github.com/github/gh-aw/issues/26696), [#26487](https://github.com/github/gh-aw/issues/26487)
- @Calidus: [#26923](https://github.com/github/gh-aw/issues/26923)
- @corygehr: [#26539](https://github.com/github/gh-aw/issues/26539)
- @deyaaeldeen: [#26486](https://github.com/github/gh-aw/issues/26486)
- @edburns: [#26920](https://github.com/github/gh-aw/issues/26920)
- @IEvangelist: [#26908](https://github.com/github/gh-aw/issues/26908)
- @jamesadevine: [#26407](https://github.com/github/gh-aw/issues/26407), [#26406](https://github.com/github/gh-aw/issues/26406)
- @jeffhandley: [#26799](https://github.com/github/gh-aw/issues/26799), [#26788](https://github.com/github/gh-aw/issues/26788)
- @lupinthe14th: [#26542](https://github.com/github/gh-aw/issues/26542), [#26441](https://github.com/github/gh-aw/issues/26441)
- @neta-vega: [#26447](https://github.com/github/gh-aw/issues/26447)
- @rspurgeon: [#26475](https://github.com/github/gh-aw/issues/26475)
- @seangibeault: [#26910](https://github.com/github/gh-aw/issues/26910)
- @yskopets: [#26922](https://github.com/github/gh-aw/issues/26922), [#26569](https://github.com/github/gh-aw/issues/26569), [#26468](https://github.com/github/gh-aw/issues/26468), [#26358](https://github.com/github/gh-aw/issues/26358), [#26346](https://github.com/github/gh-aw/issues/26346)

## Recent Additions (2026-04-13 through 2026-04-15)

- @arthurfvives: [#26223](https://github.com/github/gh-aw/issues/26223), [#25993](https://github.com/github/gh-aw/issues/25993)
- @bbonafed: [#26043](https://github.com/github/gh-aw/issues/26043)
- @corygehr: [#26270](https://github.com/github/gh-aw/issues/26270), [#26268](https://github.com/github/gh-aw/issues/26268)
- @kthompson: [#25550](https://github.com/github/gh-aw/issues/25550)
- @MatthewLabasan-NBCU: [#26289](https://github.com/github/gh-aw/issues/26289)
- @pgaskin: [#26156](https://github.com/github/gh-aw/issues/26156)
- @susmahad: [#26276](https://github.com/github/gh-aw/issues/26276)
- @tadelesh: [#26001](https://github.com/github/gh-aw/issues/26001)
- @wtgodbe: [#26057](https://github.com/github/gh-aw/issues/26057)
- @yskopets: [#26345](https://github.com/github/gh-aw/issues/26345), [#26280](https://github.com/github/gh-aw/issues/26280), [#26279](https://github.com/github/gh-aw/issues/26279), [#26120](https://github.com/github/gh-aw/issues/26120), [#26101](https://github.com/github/gh-aw/issues/26101), [#26085](https://github.com/github/gh-aw/issues/26085), [#26080](https://github.com/github/gh-aw/issues/26080), [#26067](https://github.com/github/gh-aw/issues/26067), [#25959](https://github.com/github/gh-aw/issues/25959)

## Previous Additions (2026-04-12 and earlier)

See README.md for full history. Key recent contributors:
- 2026-04-12: @bbonafed (#24949), @camposbrunocampos (#23726), @neta-vega (#25895), @susmahad (#25866), @wtgodbe (#25130)
- 2026-04-11: @apenab (#25626), @bbonafed (#25646), @benvillalobos (#25717), @bryanchen-d (#25719), @devantler (#25768, #25767), @JanKrivanek (#25656), @kbreit-insight (#24930), @susmahad (#25710), @theletterf (#25494), @yskopets (#25833)
- 2026-04-10: @adamhenson (#25345), @bbonafed (#25224), @corygehr (#25680), @dbudym-cs (#22913), @deyaaeldeen (#25573), @drehelis (#25304), @IEvangelist (#25467), @johnpreed (#25687), @lukeed (#20552), @Mossaka (#21644), @salekseev (#25137), @tore-unumed (#19703)
- 2026-04-09: @chrisfregly (#25349), @JanKrivanek (#25439)
- 2026-04-08: @j-srodka (#25199), @bryanknox (#25351), @deyaaeldeen (#25359), @pholleran (#25313), @salekseev (#25122), @yskopets (#25363, #25362, #25125)
- 2026-04-07: @bbonafed (#24918, #24896), @seangibeault (#24905), @wtgodbe (#24921), @yskopets (#24897)
- 2026-04-06: @bbonafed (#23900), @dagecko (#24743), @samuelkahessay (#24756, #24755, #24754)
- 2026-04-01: @strawgate (#23768), @yskopets (#23914)
- 2026-03-31: @abillingsley (#23736), @bbonafed (#23566), @dholmes (#23578), @grahame-white (#23643, #23093), @j-srodka (#23485–#23482), @jaroslawgajewski (#23558), @pholleran (#23572), @PureWeen (#23567), @Rubyj (#21432), @srgibbs99 (#22939), @strawgate (#21144), @Henry-Shan (#23461)
