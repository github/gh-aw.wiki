# Community Contributors

See the [Community Contributions](https://github.com/github/gh-aw#-community-contributions) section in README.md for the full list of attributed community issues (388 resolved as of 2026-04-15).

### @corygehr

- [#26270](https://github.com/github/gh-aw/issues/26270) Bug: `dispatch-workflow` safe-output causes `CAPIError: 400 Bad Request` in strict mode — 2026-04-15 — direct issue
- [#26268](https://github.com/github/gh-aw/issues/26268) `add-comment`: `reply_to_id` not documented in tool schema, causing agents to skip it — 2026-04-14 — direct issue

### @kthompson

- [#25550](https://github.com/github/gh-aw/issues/25550) Latest Copilot CLI v1.0.22 blocks safeoutputs MCP server — 2026-04-15 — direct issue

### @MatthewLabasan-NBCU

- [#26289](https://github.com/github/gh-aw/issues/26289) bug: Workflow call failing to fetch .github repository (Exit Code 128) — 2026-04-15 — direct issue

### @pgaskin

- [#26156](https://github.com/github/gh-aw/issues/26156) bug: multiple critical issues in push_signed_commits — 2026-04-15 — direct issue

### @susmahad

- [#26276](https://github.com/github/gh-aw/issues/26276) `safe-outputs.actions` custom action tools not exposed to agent MCP toolset — 2026-04-14 — direct issue

### @tadelesh

- [#26001](https://github.com/github/gh-aw/issues/26001) copilot-driver --resume fails with 'No authentication information found' after transient AI model error — 2026-04-14 — direct issue

### @yskopets

- [#26345](https://github.com/github/gh-aw/issues/26345) audit-workflows: agent incorrectly classifies all workflows as Copilot-engine due to false positive string matching — 2026-04-15 — direct issue
- [#26280](https://github.com/github/gh-aw/issues/26280) bug: tools.github: false does not override tools.github.* from a shared import — 2026-04-14 — direct issue
- [#26279](https://github.com/github/gh-aw/issues/26279) feat: support checkout field in importable shared workflows — 2026-04-14 — direct issue

### @arthurfvives

- [#26223](https://github.com/github/gh-aw/issues/26223) Feature: Auto-detect available models or gracefully fallback on 400 errors (Copilot Pro/Education) — 2026-04-14 — direct issue

## Recent Additions (2026-04-14)

### @arthurfvives

- [#25993](https://github.com/github/gh-aw/issues/25993) Mention Gemini AI engine in introduction how-they-work docs — 2026-04-14 — direct issue

### @bbonafed

- [#26043](https://github.com/github/gh-aw/issues/26043) on.github-token not propagated to checkout and hash check steps in activation job (breaks cross-org workflow_call) — 2026-04-14 — direct issue

### @wtgodbe

- [#26057](https://github.com/github/gh-aw/issues/26057) bug: resolveIssueNumber should strip surrounding quotes from `item_number` values — 2026-04-14 — direct issue

### @yskopets

- [#26120](https://github.com/github/gh-aw/issues/26120) docs: add working-directory navigation example to side-repo-ops pattern — 2026-04-14 — direct issue
- [#26101](https://github.com/github/gh-aw/issues/26101) Docs: add top-level github-app to Allowed Import Fields in imports reference — 2026-04-14 — direct issue
- [#26085](https://github.com/github/gh-aw/issues/26085) Support env field in shared imports — 2026-04-14 — direct issue
- [#26080](https://github.com/github/gh-aw/issues/26080) engine.max-turns is silently dropped when engine config is sourced from a shared import — 2026-04-14 — direct issue

## Recent Additions (2026-04-13)

### @yskopets

- [#26067](https://github.com/github/gh-aw/issues/26067) Remove Docker dependency from `gh aw compile --validate` — 2026-04-13 — direct issue
- [#25959](https://github.com/github/gh-aw/issues/25959) bug: push_repo_memory job runs when workflow is triggered by a bot comment (pre_activation skipped) — 2026-04-13 — direct issue

## Recent Additions (2026-04-12)

### @bbonafed

- [#24949](https://github.com/github/gh-aw/issues/24949) Cross-org workflow_call: resolve_host_repo, checkout, and hash check all fail — 2026-04-12 — direct issue

### @camposbrunocampos

- [#23726](https://github.com/github/gh-aw/issues/23726) assign_to_agent: allow multiple assignments to same issue when pull_request_repo differs — 2026-04-12 — direct issue

### @neta-vega

- [#25895](https://github.com/github/gh-aw/issues/25895) slash_command: scope option to restrict trigger event types — 2026-04-12 — direct issue

### @susmahad

- [#25866](https://github.com/github/gh-aw/issues/25866) Strict mode: allow secrets.* in step-level with: for action steps in pre-agent custom steps — 2026-04-12 — direct issue

### @wtgodbe

- [#25130](https://github.com/github/gh-aw/issues/25130) Temporary ID references in patch content are not resolved before `git am` — 2026-04-12 — direct issue

## Recent Additions (2026-04-11)

### @apenab

- [#25626](https://github.com/github/gh-aw/issues/25626) MCP servers blocked by policy on GHE — unable to find "MCP servers in Copilot" policy setting — 2026-04-11 — direct issue

### @bbonafed

- [#25646](https://github.com/github/gh-aw/issues/25646) Compiler does not forward OIDC env vars to MCP Gateway `docker run` command — 2026-04-11 — direct issue

### @benvillalobos

- [#25717](https://github.com/github/gh-aw/issues/25717) — 2026-04-11 — direct issue

### @bryanchen-d

- [#25719](https://github.com/github/gh-aw/issues/25719) — 2026-04-11 — direct issue

### @devantler

- [#25768](https://github.com/github/gh-aw/issues/25768) Support temporary ID resolution for `update_issue` and `add_comment` targeting — 2026-04-11 — direct issue
- [#25767](https://github.com/github/gh-aw/issues/25767) Compiler does not auto-infer `workflows: write` on GitHub App tokens when `allowed-files` targets `.github/workflows/` — 2026-04-11 — direct issue

### @JanKrivanek

- [#25656](https://github.com/github/gh-aw/issues/25656) Safe-output tool 'create_pull_request_review_comment' not found at runtime despite correct declaration — 2026-04-11 — direct issue

### @kbreit-insight

- [#24930](https://github.com/github/gh-aw/issues/24930) SARIF upload gives "Resource not accessible by integration" error — 2026-04-11 — direct issue

### @susmahad

- [#25710](https://github.com/github/gh-aw/issues/25710) Strict mode blocks secrets.* in step env: bindings — no secure path for workflows that need external secret managers — 2026-04-11 — direct issue

### @theletterf

- [#25494](https://github.com/github/gh-aw/issues/25494) Copilot CLI exits with code 1 silently when compiled with v0.67.3 (pre-release) — 2026-04-11 — direct issue

### @yskopets

- [#25833](https://github.com/github/gh-aw/issues/25833) safeoutputs create_pull_request fails with ENOBUFS on large diffs (spawnSync buffer overflow) — 2026-04-11 — direct issue

## Recent Additions (2026-04-10)

### @adamhenson

- [#25345](https://github.com/github/gh-aw/issues/25345) — 2026-04-10 — direct issue

### @bbonafed

- [#25224](https://github.com/github/gh-aw/issues/25224) — 2026-04-10 — direct issue

### @corygehr

- [#25680](https://github.com/github/gh-aw/issues/25680) — 2026-04-10 — direct issue

### @dbudym-cs

- [#22913](https://github.com/github/gh-aw/issues/22913) — 2026-04-10 — direct issue

### @deyaaeldeen

- [#25573](https://github.com/github/gh-aw/issues/25573) — 2026-04-10 — direct issue

### @drehelis

- [#25304](https://github.com/github/gh-aw/issues/25304) — 2026-04-10 — direct issue

### @IEvangelist

- [#25467](https://github.com/github/gh-aw/issues/25467) — 2026-04-10 — direct issue

### @johnpreed

- [#25687](https://github.com/github/gh-aw/issues/25687) — 2026-04-10 — direct issue

### @lukeed

- [#20552](https://github.com/github/gh-aw/issues/20552) cli: support merging via squash — 2026-04-10 — direct issue

### @Mossaka

- [#21644](https://github.com/github/gh-aw/issues/21644) — 2026-04-10 — direct issue

### @salekseev

- [#25137](https://github.com/github/gh-aw/issues/25137) — 2026-04-10 — direct issue

### @tore-unumed

- [#19703](https://github.com/github/gh-aw/issues/19703) Agent imports: .github/agents/ path does not resolve — must be under .github/workflows/ — 2026-04-10 — direct issue

## Recent Additions (2026-04-09)

### @chrisfregly

- [#25349](https://github.com/github/gh-aw/issues/25349) — 2026-04-09 — direct issue

### @JanKrivanek

- [#25439](https://github.com/github/gh-aw/issues/25439) — 2026-04-09 — direct issue

## Recent Additions (2026-04-08)

### @j-srodka

- [#25199](https://github.com/github/gh-aw/issues/25199) Configurable or documented runs-on for generated agentics maintenance workflow (self-hosted fleets) — 2026-04-08 — direct issue

### @bryanknox

- [#25351](https://github.com/github/gh-aw/issues/25351) — 2026-04-08 — direct issue

### @deyaaeldeen

- [#25359](https://github.com/github/gh-aw/issues/25359) — 2026-04-08 — direct issue

### @pholleran

- [#25313](https://github.com/github/gh-aw/issues/25313) — 2026-04-08 — direct issue

### @salekseev

- [#25122](https://github.com/github/gh-aw/issues/25122) checkout.token from custom jobs: fails at runtime when token-minting action masks output — 2026-04-08 — direct issue

### @yskopets

- [#25363](https://github.com/github/gh-aw/issues/25363) — 2026-04-08 — direct issue
- [#25362](https://github.com/github/gh-aw/issues/25362) — 2026-04-08 — direct issue
- [#25125](https://github.com/github/gh-aw/issues/25125) — 2026-04-08 — direct issue

## Previous Additions (2026-04-06 and earlier)

See README.md for full history. Key recent contributors:
- 2026-04-07: @bbonafed (#24918, #24896), @seangibeault (#24905), @wtgodbe (#24921), @yskopets (#24897)
- 2026-04-06: @bbonafed (#23900), @dagecko (#24743), @samuelkahessay (#24756, #24755, #24754)
- 2026-04-01: @strawgate (#23768), @yskopets (#23914)
- 2026-03-31: @abillingsley (#23736), @bbonafed (#23566), @dholmes (#23578), @grahame-white (#23643, #23093), @j-srodka (#23485–#23482), @jaroslawgajewski (#23558), @pholleran (#23572), @PureWeen (#23567), @Rubyj (#21432), @srgibbs99 (#22939), @strawgate (#21144), @Henry-Shan (#23461)
