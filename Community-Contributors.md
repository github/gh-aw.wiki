# Community Contributors

This page recognizes community members whose issue reports and contributions have been resolved in gh-aw.

**Last Updated:** 2026-08-17 — Keep under 100 KB by showing recent and high-contribution authors.

### @yskopets (53 issues)
- [#49424](https://github.com/github/gh-aw/issues/49424) Non-Copilot stdio/container MCP server env secrets are raw-substituted into gateway JSON config, breaking on quote/backslash characters — 2026-08-02
- [#43846](https://github.com/github/gh-aw/issues/43846) discussion-task-miner: repo-memory never persists — Step 1/6 write to a subdirectory excluded by the default file-glob — 2026-07-08
- [#39605](https://github.com/github/gh-aw/issues/39605) Feature: configurable custom OTel resource attributes for observability traces — 2026-06-17
- [#39595](https://github.com/github/gh-aw/issues/39595) OTEL_RESOURCE_ATTRIBUTES: un-encoded workflow names (spaces) make strict OTel consumers discard the entire resource — 2026-06-17
- [#39462](https://github.com/github/gh-aw/issues/39462) engine.env: non-string values (numbers/booleans) are silently dropped at compile time — 2026-06-16
- [#38924](https://github.com/github/gh-aw/issues/38924) Regression: `Setup Scripts` step in `activation` job jumped ~1s → ~1m39s (npm install of @actions/artifact when AI-credits guardrail enabled) — 2026-06-12
- [#38905](https://github.com/github/gh-aw/issues/38905) Feature request: propagate W3C TRACEPARENT/TRACESTATE into the agent engine (Claude Code) so engine spans join the workflow trace — 2026-06-13
- [#38901](https://github.com/github/gh-aw/issues/38901) MCP gateway (gh-aw-mcpg) spans export only to the primary OTLP endpoint, not the full GH_AW_OTLP_ENDPOINTS fan-out set — non-primary backends get incomplete traces — 2026-06-13

### @strawgate (48 issues)
- [#51723](https://github.com/github/gh-aw/issues/51723) Skip ripgrep apt install when rg is already available on custom runners — 2026-08-11
- [#51513](https://github.com/github/gh-aw/issues/51513) upload-asset: concurrent runs race on the shared assets branch (single non-retried push) — 2026-08-11
- [#51373](https://github.com/github/gh-aw/issues/51373) Copilot engine: spawn /usr/local/bin/copilot ENOENT on tool-cache hit (installer skips wrapper when GITHUB_PATH is set) — 2026-08-11
- [#47365](https://github.com/github/gh-aw/issues/47365) models.providers custom pricing never reaches the api-proxy; custom/BYOK models still 400 with unknown_model_ai_credits — 2026-07-26
- [#43307](https://github.com/github/gh-aw/issues/43307) gh-aw-firewall images emitted tag-only in v0.82.2 lock files (regression of #38561) — 2026-07-04
- [#33597](https://github.com/github/gh-aw/issues/33597) Add `create-check-run` safe output for multi-agent PR analysis — 2026-05-22
- [#24422](https://github.com/github/gh-aw/issues/24422) Remote workflow call still broken — 2026-04-04
- [#24199](https://github.com/github/gh-aw/issues/24199) Remote workflow_call appears broken — 2026-04-03

### @dsyme (35 issues)
- [#52018](https://github.com/github/gh-aw/issues/52018) repo-memory and cache-memory: add a custom validation extension point before accepting updates — 2026-08-13
- [#51289](https://github.com/github/gh-aw/issues/51289) Increase the post-result harness watchdog default from 20 seconds to 2 minutes — 2026-08-08
- [#48918](https://github.com/github/gh-aw/issues/48918) slash_command workflow activation trigger on issue opened leads to confusing warning — 2026-07-30
- [#36244](https://github.com/github/gh-aw/issues/36244) When working with private repos, better prompting is needed to explain that the coding agent runs without git credentials — 2026-06-01
- [#23936](https://github.com/github/gh-aw/issues/23936) Invalide temporary ID should probably not fail PR creation — 2026-04-02
- [#22340](https://github.com/github/gh-aw/issues/22340) Feedback: default footers a bit large — 2026-03-23
- [#20953](https://github.com/github/gh-aw/issues/20953) Warning about `⚠ push-to-pull-request-branch: target: "*" requires that all PR branches are fetched at checkout.` should not be shown in public repos — 2026-03-14
- [#20952](https://github.com/github/gh-aw/issues/20952) Build/test failures on main — 2026-03-14

### @samuelkahessay (30 issues)
- [#33016](https://github.com/github/gh-aw/issues/33016) Generated locks emit secret-shaped dummy COPILOT_API_KEY value — 2026-05-18
- [#33015](https://github.com/github/gh-aw/issues/33015) tools.github.allowed-repos cannot express current repository for generated workflows — 2026-05-18
- [#24756](https://github.com/github/gh-aw/issues/24756) gh-aw treats a comment-based review verdict as successful even when the agent only reported tool failures — 2026-04-06
- [#24755](https://github.com/github/gh-aw/issues/24755) bot-gated PR review runs can disappear with no review check or surfaced skip reason — 2026-04-06
- [#24754](https://github.com/github/gh-aw/issues/24754) gh-aw MCP server exposes 8 CLI tools but not `checks`, forcing review workflows to shell out to `gh aw checks` — 2026-04-05
- [#22380](https://github.com/github/gh-aw/issues/22380) conclusion job reports missing agent_output.json instead of the actual engine failure — 2026-03-24
- [#22364](https://github.com/github/gh-aw/issues/22364) safe-outputs prompt says "exactly one" even when config allows multiple calls — 2026-03-24
- [#22161](https://github.com/github/gh-aw/issues/22161) docs(engines): model field example/comment mismatch — 2026-03-25

### @jaroslawgajewski (26 issues)
- [#42749](https://github.com/github/gh-aw/issues/42749) Compiler warns secret in engine.env "will be leaked" even when it's correctly auto-excluded from the sandbox — 2026-07-04
- [#41172](https://github.com/github/gh-aw/issues/41172) fix(footer): footer shows "for issue #N" when triggered by PR — should say "for PR #N" — 2026-06-24
- [#38575](https://github.com/github/gh-aw/issues/38575) `400 bad request: Authorization header is badly formatted` - GHE — 2026-06-23
- [#38341](https://github.com/github/gh-aw/issues/38341) `queue: max` in Concurrency Blocks — 2026-06-24
- [#34917](https://github.com/github/gh-aw/issues/34917) [bug] mask_otlp_headers.sh should ignore short ::add-mask:: values on GHES to prevent over-masking logs — 2026-05-26
- [#33644](https://github.com/github/gh-aw/issues/33644) Mark agent spans as Langfuse "generation" observations and (opt-in) emit prompt/completion content — 2026-05-23
- [#33640](https://github.com/github/gh-aw/issues/33640) Emit langfuse.session.id and langfuse.user.id (with session.id/user.id aliases) so Langfuse populates Sessions and Users views — 2026-05-23
- [#31678](https://github.com/github/gh-aw/issues/31678) Workflow-Specific OTEL Service Names — 2026-05-16

### @bbonafed (23 issues)
- [#29174](https://github.com/github/gh-aw/issues/29174) Feature: allow expression inputs for safe-output list constraints — 2026-04-30
- [#29173](https://github.com/github/gh-aw/issues/29173) Feature: parameterize safe-output PR policy fields in workflow_call workflows — 2026-04-30
- [#29172](https://github.com/github/gh-aw/issues/29172) Feature: parameterize safe-output boolean controls for reusable workflows — 2026-04-30
- [#29171](https://github.com/github/gh-aw/issues/29171) Feature: allow safe-outputs.threat-detection to be controlled by workflow_call inputs — 2026-04-30
- [#27670](https://github.com/github/gh-aw/issues/27670) on.github-app credentials cannot be sourced from a custom job's outputs (jobs.{pre_activation,activation}.pre-steps splicing/needs bugs + missing on.needs API) — 2026-04-23
- [#27472](https://github.com/github/gh-aw/issues/27472) Allow extending safe_outputs.needs from frontmatter for custom credential-supply jobs — 2026-04-21
- [#26719](https://github.com/github/gh-aw/issues/26719) pre-steps outputs unavailable to safe_outputs/conclusion/activation jobs that mint GitHub App tokens — 2026-04-19
- [#26045](https://github.com/github/gh-aw/issues/26045) bug: sandbox agent fails with `Argument list too long` (E2BIG) when prompt + env exceed ARG_MAX — 2026-04-16

### @bryanchen-d (23 issues)
- [#50740](https://github.com/github/gh-aw/issues/50740) push_to_pull_request_branch cannot apply HEAD-only filtered bundles — 2026-08-11
- [#50670](https://github.com/github/gh-aw/issues/50670) Filtered bundle generation runs checkout hooks and misreports valid branches as missing — 2026-08-06
- [#50362](https://github.com/github/gh-aw/issues/50362) v0.84.4: checkout@v7 includeIf credential still causes duplicate Authorization headers — 2026-08-04
- [#48952](https://github.com/github/gh-aw/issues/48952) v0.83.5: fork create_pull_request still sends duplicate Authorization headers — 2026-07-30
- [#48414](https://github.com/github/gh-aw/issues/48414) Fork-backed create_pull_request fails with duplicate Authorization HTTP 400 — 2026-07-28
- [#47157](https://github.com/github/gh-aw/issues/47157) current checkout: post-agent git credentials assume workspace root — 2026-08-01
- [#47147](https://github.com/github/gh-aw/issues/47147) trial: remote install omits runtime-import dependencies — 2026-07-29
- [#47146](https://github.com/github/gh-aw/issues/47146) trial: logical-repo rewrite duplicates existing checkout with mapping — 2026-07-29

### @corygehr (20 issues)
- [#38681](https://github.com/github/gh-aw/issues/38681) `gh aw fix`: `move-step-run-expressions-to-env-bindings` codemod inserts invalid env bindings when GitHub expressions appear in bash comments — 2026-06-11
- [#38214](https://github.com/github/gh-aw/issues/38214) v0.79.2: PR #38154 (checkout manifest refactor) is not in the released tag — 2026-06-17
- [#38150](https://github.com/github/gh-aw/issues/38150) Compile fails on v0.78.3+: auto-injected "Build checkout manifest" step embeds workflow_dispatch input expressions directly into shell, tripping template-injection linter — 2026-06-09
- [#36969](https://github.com/github/gh-aw/issues/36969) Temp-ID resolution is structurally fragile — 2026-06-07
- [#36709](https://github.com/github/gh-aw/issues/36709) Multi-org GitHub App support: derive `github-app.owner` per target, or allow a computed value — 2026-06-09
- [#36696](https://github.com/github/gh-aw/issues/36696) Allow OIDC-based credential setup steps before framework-generated `safe_outputs` and `conclusion` jobs mint App tokens — 2026-06-06
- [#35272](https://github.com/github/gh-aw/issues/35272) Request: pin a default model for the threat-detection sub-job — 2026-05-28
- [#33622](https://github.com/github/gh-aw/issues/33622) Bug: `workflow_install_note.md` ENOENT in safe_outputs when PR touches workflow files — 2026-05-21

### @theletterf (19 issues)
- [#51782](https://github.com/github/gh-aw/issues/51782) False-positive prompt-injection detection: detection LLM flags its own <system> block as a threat in the agent output — 2026-08-10
- [#39793](https://github.com/github/gh-aw/issues/39793) Safe-output sanitizer rewrites custom-protocol links inside suggestion blocks — 2026-06-22
- [#39369](https://github.com/github/gh-aw/issues/39369) Expose explicit skill invocation visibility for APM-restored skills — 2026-08-03
- [#36423](https://github.com/github/gh-aw/issues/36423) Clarify Copilot provider 401 errors for agentic workflows — 2026-06-02
- [#34981](https://github.com/github/gh-aw/issues/34981) feat: Reconcile per-run token usage against GitHub billing API for ground-truth cost attribution
 — 2026-06-01
- [#33963](https://github.com/github/gh-aw/issues/33963) Spurious 'permission none does not meet requirements' warning when bots: allowlist actor triggers workflow — 2026-05-22
- [#32846](https://github.com/github/gh-aw/issues/32846) Compiler omits pull-requests: read from activation job despite Vale pre-step using gh pr diff — 2026-05-17
- [#30964](https://github.com/github/gh-aw/issues/30964) submit-pull-request-review fails on issue_comment trigger when no inline comments are buffered — 2026-05-08

### @alondahari (17 issues)
- [#46925](https://github.com/github/gh-aw/issues/46925) Expose schema-derived safeoutputs CLI syntax and validate strict labels synchronously — 2026-07-21
- [#46853](https://github.com/github/gh-aw/issues/46853) Intent-aware mutation descriptions should encourage optional metadata and clearly require strict metadata — 2026-07-20
- [#46833](https://github.com/github/gh-aw/issues/46833) Issue-intent handlers use wrong payload shape (close_issue + assign_to_agent): metadata must be nested, not top-level — 2026-07-20
- [#46825](https://github.com/github/gh-aw/issues/46825) Allow close_issue agents to choose from permitted state reasons at runtime — 2026-07-21
- [#46205](https://github.com/github/gh-aw/issues/46205) Preserve issue intent metadata when frontmatter is omitted — 2026-07-18
- [#45254](https://github.com/github/gh-aw/issues/45254) Remove the `issue_intents` runtime feature gate — 2026-07-14
- [#44535](https://github.com/github/gh-aw/issues/44535) Require rationale/confidence by default with an issue-intents opt-out — 2026-07-17
- [#43164](https://github.com/github/gh-aw/issues/43164) Harden issue-intent confidence handling: clearer suffix + lenient validation — 2026-07-04

### @tore-unumed (16 issues)
- [#36885](https://github.com/github/gh-aw/issues/36885) Cache read tokens are reported as 0 in run usage despite cache hits in per-response metadata — 2026-06-04
- [#35446](https://github.com/github/gh-aw/issues/35446) Sub-agent model selection is ignored and the parent session model is used instead — 2026-05-30
- [#35159](https://github.com/github/gh-aw/issues/35159) safe_outputs: cross-repo base_branch still causes checkout failure (not fixed in v0.76.1) — 2026-05-27
- [#33545](https://github.com/github/gh-aw/issues/33545) safe-outputs: base_branch derived from target repo HEAD causes extract-base-branch to checkout wrong branch — 2026-05-22
- [#31909](https://github.com/github/gh-aw/issues/31909) Docs: `pre-agent-steps:` missing from Allowed Import Fields list — 2026-05-13
- [#31650](https://github.com/github/gh-aw/issues/31650) Runtime import deduplication: inline runtime-imports in workflow body are expanded twice due to recursive self-import — 2026-05-15
- [#30550](https://github.com/github/gh-aw/issues/30550) push_to_pull_request_branch: git am fails with add/add conflict when target branch already has the file — 2026-05-06
- [#30324](https://github.com/github/gh-aw/issues/30324) v0.71 COPILOT_API_KEY dummy-byok-key causes 10-100x premium request over-billing vs v0.68 — 2026-05-07

### @sg650 (15 issues)
- [#52161](https://github.com/github/gh-aw/issues/52161) BUG: on a non-default-branch workflow_dispatch, generate_git_patch bases the patch on the default branch instead of GITHUB_SHA — 2026-08-12
- [#51433](https://github.com/github/gh-aw/issues/51433) BUG: `services:` ports are unreachable from the sandboxed agent — `--allow-host-ports` is hardcoded and `allowHostServicePorts` is never emitted — 2026-08-11
- [#45787](https://github.com/github/gh-aw/issues/45787) update_issue body is capped at 10 KB while create_issue / add_comment allow 65 KB — 2026-07-20
- [#44073](https://github.com/github/gh-aw/issues/44073) Extra empty commit for CI triggering is pushed as github-actions[bot], so GH_AW_CI_TRIGGER_TOKEN / github-token-for-extra-empty-commit does not trigger CI — 2026-07-09
- [#41494](https://github.com/github/gh-aw/issues/41494) Custom MCP server `env` secrets are double-escaped in the generated lock → "Configuration is not valid JSON" at Start MCP Gateway (regression introduced in v0.81.2) — 2026-06-27
- [#40886](https://github.com/github/gh-aw/issues/40886) Compile fails on local composite actions (`uses: ./...`) after auto-pin change (#40475): "unversioned action has no available pin" — 2026-06-23
- [#36485](https://github.com/github/gh-aw/issues/36485) `gh aw upgrade` and `gh aw init` fail when `.github/aw` exists but contains no markdown files — 2026-06-02
- [#36466](https://github.com/github/gh-aw/issues/36466) safe_outputs: dispatched worker fails to apply bundle with "couldn't find remote ref" when dispatched from a non-main scanner run — 2026-06-08

### @IEvangelist (14 issues)
- [#50905](https://github.com/github/gh-aw/issues/50905) safe-outputs checkout auto-detection downgrades contents: write to read — 2026-08-07
- [#43021](https://github.com/github/gh-aw/issues/43021) SideRepoOps maintenance workflow ignores github-app checkout auth and falls back to unset GH_AW_GITHUB_TOKEN — 2026-07-05
- [#34998](https://github.com/github/gh-aw/issues/34998) safe_outputs add_comment hard-fails on locked source PR (pr-docs-check recurring failures) — 2026-05-26
- [#33285](https://github.com/github/gh-aw/issues/33285) create_pull_request: git am fallback also fails and cancels unrelated safe outputs — needs stronger retry — 2026-05-19
- [#33069](https://github.com/github/gh-aw/issues/33069) Copilot CLI retry loop in copilot_driver.cjs is futile after entrypoint unsets COPILOT_GITHUB_TOKEN between attempts — 2026-05-18
- [#33068](https://github.com/github/gh-aw/issues/33068) report_incomplete context silently dropped: {report_incomplete_context} placeholder missing from agent_failure_comment.md and agent_failure_issue.md — 2026-05-18
- [#33067](https://github.com/github/gh-aw/issues/33067) install_awf_binary.sh fails permanently when pinned gh-aw-firewall release does not exist (404); v0.25.21–v0.25.39 are missing — 2026-06-05
- [#33060](https://github.com/github/gh-aw/issues/33060) Failure-issue handler matches by title alone, turning one issue into an unbounded multi-PR / multi-cause / post-expiry comment magnet — 2026-05-18

### @benvillalobos (12 issues)
- [#25717](https://github.com/github/gh-aw/issues/25717) `inputs.*` expressions in prompt body not resolved when called via `workflow_call` — 2026-04-11
- [#20885](https://github.com/github/gh-aw/issues/20885) Safe-outputs MCP transport silently closes on idle during long agent runs — no outputs produced, workflow reports success — 2026-03-14
- [#19467](https://github.com/github/gh-aw/issues/19467) Default concurrency group for workflow_dispatch causes concurrent runs to cancel each other — 2026-05-26
- [#18557](https://github.com/github/gh-aw/issues/18557) `network: { allowed: [] }` still allows infrastructure domains — same behavior as `network: {}` — 2026-02-26
- [#18407](https://github.com/github/gh-aw/issues/18407) Feature request: per-tool call limits (`max-calls`) in `tools.github.allowed` — 2026-05-28
- [#18115](https://github.com/github/gh-aw/issues/18115) GitHub MCP `issue_read` tool unavailable when app token is scoped to multiple repositories — 2026-02-24
- [#18109](https://github.com/github/gh-aw/issues/18109) `allowed-repos` not accepted inline for `assign-to-user` and `remove-labels` safe outputs (schema gap) — 2026-02-24
- [#18103](https://github.com/github/gh-aw/issues/18103) Compiler drops 'blocked' constraints from safe-outputs configs inconsistently — 2026-02-24

### @jeffhandley (12 issues)
- [#46499](https://github.com/github/gh-aw/issues/46499) Treat an empty expression-based engine.model as omitted — 2026-07-20
- [#43924](https://github.com/github/gh-aw/issues/43924) Allow memory (comment-memory / cache-memory / repo-memory) to be consumed by a deterministic job that runs before the agent, for work-planning — 2026-07-08
- [#43918](https://github.com/github/gh-aw/issues/43918) Allow frontmatter to augment the needs list of any compiler-generated job — 2026-07-07
- [#43917](https://github.com/github/gh-aw/issues/43917) Threat detection 'needs' does not incorporate jobs in engine.env expressions — 2026-07-08
- [#41993](https://github.com/github/gh-aw/issues/41993) Support repo-specific instruction overlays for installed gh-aw agents — 2026-06-29
- [#30790](https://github.com/github/gh-aw/issues/30790) Activation 'needs' does not incorporate jobs in engine.env expressions — 2026-08-03
- [#30780](https://github.com/github/gh-aw/issues/30780) Including on.needs for custom jobs results in invalid workflow — 2026-08-03
- [#30232](https://github.com/github/gh-aw/issues/30232) Agent 'needs' does not incorporate jobs in engine.env expressions — 2026-05-05

### @github-actions (11 issues)
- [#51114](https://github.com/github/gh-aw/issues/51114) [deep-report] Investigate why the image/container/digest Copilot PR cluster has the lowest merge rate (58.8% vs 74.3% fleet average) — 2026-08-07
- [#38226](https://github.com/github/gh-aw/issues/38226) [awf-feature-surfacing] AWF surfacing gaps: conditional `if:` imports, `dangerously-disable-sandbox-agent` flag, and `create_issue` body minLength — 2026-06-10
- [#31288](https://github.com/github/gh-aw/issues/31288) [community-attribution] Workflow execution blocker: sandbox prevents data processing scripts — 2026-05-10
- [#30740](https://github.com/github/gh-aw/issues/30740) [community-attribution] Community attribution workflow blocked: permission denied on data files — 2026-05-07
- [#29561](https://github.com/github/gh-aw/issues/29561) [deep-report] Triage unlabeled community issue #29545 — Docs accessibility problem on Android Chrome — 2026-05-01
- [#29343](https://github.com/github/gh-aw/issues/29343) [deep-report] Fix Quick Start documentation: explain 'frontmatter' and technical terms before first use — 2026-04-30
- [#26257](https://github.com/github/gh-aw/issues/26257) [plan] Warn and handle non-100644 file modes (executables, symlinks) in push_signed_commits.cjs — 2026-04-14
- [#26256](https://github.com/github/gh-aw/issues/26256) [plan] Handle submodule updates gracefully in push_signed_commits.cjs by falling back to git push — 2026-04-14

### @johnwilliams-12 (11 issues)
- [#21205](https://github.com/github/gh-aw/issues/21205) `call-workflow` is not wired into the consolidated `safe_outputs` handler-manager path — 2026-03-16
- [#21074](https://github.com/github/gh-aw/issues/21074) HTTP safe-outputs server does not register generated `call-workflow` tools — 2026-03-15
- [#21071](https://github.com/github/gh-aw/issues/21071) `call-workflow` generated caller jobs omit required `permissions:` for reusable workflows — 2026-03-15
- [#21062](https://github.com/github/gh-aw/issues/21062) `call-workflow` fan-out jobs do not forward declared `workflow_call.inputs` beyond payload — 2026-03-15
- [#20821](https://github.com/github/gh-aw/issues/20821) GitHub App token fallback uses full slug instead of repo name in workflow_call relays — 2026-03-13
- [#20779](https://github.com/github/gh-aw/issues/20779) `dispatch-workflow` uses caller's `GITHUB_REF` for cross-repo dispatch instead of target repo's default branch — 2026-03-13
- [#20697](https://github.com/github/gh-aw/issues/20697) Bug: Activation checkout does not preserve callee workflow ref in caller-hosted relays — 2026-03-13
- [#20694](https://github.com/github/gh-aw/issues/20694) Bug: `dispatch_workflow` ignores `target-repo` and dispatches to `context.repo` in cross-repo relays — 2026-03-12

### @anthonymastreanvae (10 issues)
- [#41043](https://github.com/github/gh-aw/issues/41043) engine: copilot never discovers APM-delivered skills (.agents/skills/) — supported, or inline-only? — 2026-06-27
- [#39886](https://github.com/github/gh-aw/issues/39886) `gh aw trial` is unusable on GitHub Enterprise Server — git clone operations hardcode github.com (ignore `GH_HOST`) — 2026-07-06
- [#39882](https://github.com/github/gh-aw/issues/39882) `gh aw compile` never prunes orphaned entries from `actions-lock.json` — 2026-06-18
- [#39881](https://github.com/github/gh-aw/issues/39881) `gh aw trial --clone-repo` clones the source from github.com, ignoring `GH_HOST` (breaks on GitHub Enterprise Server) — 2026-06-27
- [#39792](https://github.com/github/gh-aw/issues/39792) `gh aw compile` can't pin actions and validate the repo on a GHE host — 2026-06-22
- [#32481](https://github.com/github/gh-aw/issues/32481) gh aw add-wizard on GHE: confusing cross-host workflow resolution (github.com workflow source) — 2026-05-25
- [#32479](https://github.com/github/gh-aw/issues/32479) gh aw extension upgrade on GHE falsely reports "already up to date" — 2026-05-25
- [#31018](https://github.com/github/gh-aw/issues/31018) Fuzzy schedule scattering fails to parse GHE SSH remote URLs — 2026-07-10

### @deyaaeldeen (10 issues)
- [#28966](https://github.com/github/gh-aw/issues/28966) COPILOT_MODEL and GH_AW_INFO_MODEL use different defaults in compiled lock files — 2026-04-29
- [#26486](https://github.com/github/gh-aw/issues/26486) Compiled lock file requests broader permissions than workflow needs (discussions:write, pull-requests:write) — 2026-04-16
- [#25573](https://github.com/github/gh-aw/issues/25573) Codemod 'Convert write permissions to read' incorrectly changes id-token: write to read — 2026-04-10
- [#25359](https://github.com/github/gh-aw/issues/25359) Compiler v0.67.3 pins runtime setup action to v0.67.1, leaving stale entries in actions-lock.json — 2026-04-08
- [#23198](https://github.com/github/gh-aw/issues/23198) Feature: allow restricting Copilot CLI built-in tools via frontmatter — 2026-04-01
- [#23024](https://github.com/github/gh-aw/issues/23024) push_repo_memory fails with ENOBUFS on large repos after disabling sparse checkout — 2026-03-26
- [#23020](https://github.com/github/gh-aw/issues/23020) Concurrency group should include label name to prevent cross-label cancellation — 2026-03-26
- [#22957](https://github.com/github/gh-aw/issues/22957) Compiled lock files hardcode GH_HOST=github.com and ghes-host-config output is unused — 2026-03-25

### @microsasa (10 issues)
- [#53062](https://github.com/github/gh-aw/issues/53062) create-check-run.target is parsed by the compiler and documented, but rejected by the frontmatter schema — 2026-08-16
- [#41551](https://github.com/github/gh-aw/issues/41551) copilot-cli: process hangs indefinitely after final safe-output is submitted; MCP gateway SSE streams remain open until action-step timeout — 2026-06-27
- [#38859](https://github.com/github/gh-aw/issues/38859) `zizmor: ignore[<audit>]` comments emitted by generators are placed on the wrong line — suppression silently fails (regression from #37586) — 2026-06-22
- [#27715](https://github.com/github/gh-aw/issues/27715) Feature request: pin container images by digest in compiled lock files — 2026-04-22
- [#21130](https://github.com/github/gh-aw/issues/21130) Upgrade pinned github-mcp-server from v0.32.0 to v0.33.0+ to fix thread resolution — 2026-06-24
- [#21103](https://github.com/github/gh-aw/issues/21103) Feature request: merge-pull-request safe-output — 2026-04-23
- [#21098](https://github.com/github/gh-aw/issues/21098) check_membership.cjs error branch short-circuits before bot allowlist fallback — 2026-03-15
- [#20851](https://github.com/github/gh-aw/issues/20851) The agent cannot close PRs even though the frontmatter explicitly configures it. — 2026-03-14

### @PureWeen (10 issues)
- [#50923](https://github.com/github/gh-aw/issues/50923) Action-failure expiry does not trigger maintenance workflow generation — 2026-08-08
- [#50922](https://github.com/github/gh-aw/issues/50922) `slash_command` job gate rejects leading whitespace accepted by runtime matcher — 2026-08-07
- [#50616](https://github.com/github/gh-aw/issues/50616) Safe-output artifacts can expose base64 CI trigger tokens — 2026-08-05
- [#47142](https://github.com/github/gh-aw/issues/47142) Regression: OAuth validation breaks multiline `engine.env.COPILOT_GITHUB_TOKEN` — 2026-07-22
- [#47141](https://github.com/github/gh-aw/issues/47141) `gh aw fix` dry-run mutates dispatcher files without `--write` — 2026-07-22
- [#44131](https://github.com/github/gh-aw/issues/44131) update-pull-request / update-issue silently drop required-labels and required-title-prefix (config parser gap) — 2026-07-08
- [#28767](https://github.com/github/gh-aw/issues/28767) Activation job missing pull-requests:write for slash_command reactions on PR comments — 2026-04-28
- [#27655](https://github.com/github/gh-aw/issues/27655) submit-pull-request-review: add `supersede-older-reviews` option to dismiss stale bot reviews on re-review — 2026-04-21

### @grahame-white (9 issues)
- [#23643](https://github.com/github/gh-aw/issues/23643) defect: YAML indentation bug in compiler causes job permissions block to be mis-indented — 2026-03-31
- [#23093](https://github.com/github/gh-aw/issues/23093) BUG: 'GH_HOST' set with GITHUB_OUTPUT (not env or env-threaded), breaking Process Safe Outputs on GHES — 2026-03-31
- [#23092](https://github.com/github/gh-aw/issues/23092) BUG: Downstream 'GH_AW_SAFE_OUTPUTS_CONFIG_PATH' and 'GH_AW_SAFE_OUTPUTS_TOOLS_PATH' variables not available as env vars due to GITHUB_OUTPUT-only write — 2026-04-04
- [#23088](https://github.com/github/gh-aw/issues/23088) BUG: 'setup-cli' action referenced by mutable tag instead of commit SHA in maintenance workflow — 2026-03-26
- [#23083](https://github.com/github/gh-aw/issues/23083) Agentic Plan: Improve gh aw upgrade warning for github/gh-aw-actions/setup when no GitHub Releases exist — 2026-03-26
- [#20868](https://github.com/github/gh-aw/issues/20868) `gh aw upgrade` does not correct drift between `uses:` comment version and `with: version:` in `copilot-setup-steps.yml` — 2026-03-14
- [#20719](https://github.com/github/gh-aw/issues/20719) Bug: Workflow validator error – Exceeded max expression length in daily-test-improver.lock.yml — 2026-03-13
- [#20629](https://github.com/github/gh-aw/issues/20629) compile --actionlint reports zero errors but exits nonzero (false negative or integration bug) — 2026-03-12

### @ivancea (9 issues)
- [#50835](https://github.com/github/gh-aw/issues/50835) update_project pages all ProjectV2 items and forces overly broad fine-grained PAT repo access — 2026-08-06
- [#50538](https://github.com/github/gh-aw/issues/50538) jobs.*.permissions.id-token dropped from compiled lock for safe_outputs and conclusion — 2026-08-05
- [#47766](https://github.com/github/gh-aw/issues/47766) Allow `${{ steps.*.outputs.* }}` in `safe-outputs.github-token` for same-job token minting — 2026-07-26
- [#46791](https://github.com/github/gh-aw/issues/46791) [aw] No sha added to "ruby/setup-ruby@" in compiled workflow — 2026-07-21
- [#46012](https://github.com/github/gh-aw/issues/46012) [aw] Job-output github-token values are not excluded from the agent sandbox (--exclude-env) — 2026-07-17
- [#45993](https://github.com/github/gh-aw/issues/45993) [aw] Safe-outputs update-project token leaking into other outputs — 2026-07-16
- [#42225](https://github.com/github/gh-aw/issues/42225) Bug: safe-outputs add-comment sanitizer not honoring `mentions.allowed-teams` — 2026-06-29
- [#40345](https://github.com/github/gh-aw/issues/40345) Safe-outputs `add_comment` mentions sanitization being too restrictive — 2026-06-21

### @arthurfvives (8 issues)
- [#35682](https://github.com/github/gh-aw/issues/35682) `gh aw add` fails to parse valid workflow path when repository name contains multiple hyphens — 2026-06-08
- [#35483](https://github.com/github/gh-aw/issues/35483) BYOK Azure OpenAI routing fails with 404 or 401 across base URL variants — 2026-06-05
- [#35157](https://github.com/github/gh-aw/issues/35157) `gh aw add` rejects a direct workflow file path with a branch ref — 2026-05-27
- [#30356](https://github.com/github/gh-aw/issues/30356) BYOK with external Azure AI Foundry deployment — model not found in proxy catalog (HTTP 404) — 2026-05-15
- [#30088](https://github.com/github/gh-aw/issues/30088) Bug: `mode: cli` for Playwright not recognized during `gh aw compile` — 2026-05-07
- [#26223](https://github.com/github/gh-aw/issues/26223) Feature: Auto-detect available models or gracefully fallback on 400 errors (Copilot Pro/Education) — 2026-04-14
- [#25993](https://github.com/github/gh-aw/issues/25993) Mention Gemini AI engine in introduction how-they-work docs — 2026-04-14
- [#25294](https://github.com/github/gh-aw/issues/25294) Gemini engine fails with AWF proxy: GEMINI_API_BASE_URL points to proxy but proxy has no Gemini handler — 2026-04-16

### @mason-tim (8 issues)
- [#45755](https://github.com/github/gh-aw/issues/45755) OTLP OIDC audience auth: id-token: write missing on activation/conclusion/safe_outputs jobs → "Unable to get ACTIONS_ID_TOKEN_REQUEST_URL" — 2026-07-16
- [#33084](https://github.com/github/gh-aw/issues/33084) push_repo_memory broken on signed-commit rulesets: ls-remote missing gitAuthEnv (regression from #31478) — 2026-05-19
- [#33074](https://github.com/github/gh-aw/issues/33074) Compound `||` expressions in prompt markdown body never substitute at runtime (compiler/runtime env-var naming mismatch) — 2026-05-19
- [#31489](https://github.com/github/gh-aw/issues/31489) Regression of #29301: orphan-branch first commit pushes unsigned, fails on "Require signed commits" rulesets — 2026-05-15
- [#30336](https://github.com/github/gh-aw/issues/30336) Activation comment / reaction not posted for `pull_request_review` triggers — `buildReactionLikeCondition` allowlist is incomplete — 2026-05-05
- [#29301](https://github.com/github/gh-aw/issues/29301) `repo-memory` push fails with "Commits must have verified signatures" — `push_repo_memory.cjs` should use `pushSignedCommits` — 2026-04-30
- [#21562](https://github.com/github/gh-aw/issues/21562) Enterprise blocker: create-pull-request safe output fails with org-level required_signatures ruleset — 2026-03-18
- [#19765](https://github.com/github/gh-aw/issues/19765) `assign-to-agent` fails with GitHub App tokens — Copilot assignment API requires a PAT — 2026-03-06

### @norrietaylor (8 issues)
- [#37067](https://github.com/github/gh-aw/issues/37067) observability.otlp with headers produces invalid YAML in safe-outputs job (v0.74.3, v0.77.5) — 2026-06-05
- [#36700](https://github.com/github/gh-aw/issues/36700) safe-outputs: deterministically normalize issue-closing keywords (un-backtick `Closes #N`) before create-pull-request / create-issue / add-comment — 2026-06-03
- [#36510](https://github.com/github/gh-aw/issues/36510) create-issue `deduplicate-by-title` validates but is never emitted to the safe-outputs config (silent no-op) — 2026-06-02
- [#33199](https://github.com/github/gh-aw/issues/33199) Expose network.allowed as a workflow_call input for reusable workflows — 2026-05-19
- [#32312](https://github.com/github/gh-aw/issues/32312) Lockdown check fails on private cross-repo workflow_call: Contents API uses caller's GITHUB_TOKEN, not callee-accessible token — 2026-05-16
- [#32310](https://github.com/github/gh-aw/issues/32310) Bundle-apply race: safe_outputs fetch-depth=1 loses ancestor commits between agent and safe_outputs jobs — 2026-05-15
- [#30733](https://github.com/github/gh-aw/issues/30733) safe-outputs: update-project co-presence regresses handler-derived issues:write to issues:read in minted App token — 2026-05-07
- [#30392](https://github.com/github/gh-aw/issues/30392) safe_outputs minted App token caps issues:* permission at workflow-level value, blocking add-comment / add-labels — 2026-05-05

### @benissimo (7 issues)
- [#47294](https://github.com/github/gh-aw/issues/47294) v0.82.10 regression: imported engine definition rejects Anthropic WIF auth (mapping treated as sequence) — 2026-07-23
- [#39237](https://github.com/github/gh-aw/issues/39237) docs: auth.mdx incorrectly states ANTHROPIC_API_KEY is the "only" auth method for Claude — Anthropic WIF is missing — 2026-06-16
- [#38716](https://github.com/github/gh-aw/issues/38716) feat(harness): defer awf-reflect probe until api-proxy OIDC init is ready to avoid spurious 503 warnings — 2026-06-11
- [#36460](https://github.com/github/gh-aw/issues/36460) Compiler: detection job missing id-token:write under engine.auth: github-oidc (WIF) → api-proxy 401 — 2026-06-02
- [#36234](https://github.com/github/gh-aw/issues/36234) Release notes link to CHANGELOG that hasn't been updated since v0.40.1 — 2026-06-01
- [#36003](https://github.com/github/gh-aw/issues/36003) engine.auth schema rejects Anthropic WIF fields — #35937 acceptance criterion 6 unfulfilled — 2026-05-31
- [#35561](https://github.com/github/gh-aw/issues/35561) Compiler: extend engine.auth for Anthropic Workload Identity Federation; gate ANTHROPIC_API_KEY validation when WIF configured — 2026-05-30

### @blozano-tt (7 issues)
- [#50027](https://github.com/github/gh-aw/issues/50027) dispatch-workflow: per-call `ref` override lands in `inputs`, causing 422 "Unexpected inputs provided" and/or dispatching the wrong ref — 2026-08-03
- [#49713](https://github.com/github/gh-aw/issues/49713) dispatch-workflow: per-workflow tool schema never exposes the ref parameter added in #49408 — 2026-08-02
- [#49695](https://github.com/github/gh-aw/issues/49695) safeoutputs tools/list can return 0 tools right after gateway reports healthy, with no retry — large dispatch-workflow configs make this likelier — 2026-08-02
- [#49600](https://github.com/github/gh-aw/issues/49600) docs: dispatch-workflow default max disagrees between safe-outputs-specification.md (3) and actual implementation (1) — 2026-08-03
- [#49400](https://github.com/github/gh-aw/issues/49400) dispatch-workflow: let the agent specify the target ref/branch per call — 2026-08-01
- [#49178](https://github.com/github/gh-aw/issues/49178) dispatch-workflow / call-workflow: findWorkflowFile never checks the .yaml extension — 2026-07-31
- [#48038](https://github.com/github/gh-aw/issues/48038) Firewall Spam — 2026-07-28

### @Calidus (7 issues)
- [#50632](https://github.com/github/gh-aw/issues/50632) Docs: safe-outputs.jobs custom jobs run once per workflow run, not once per tool call — 2026-08-05
- [#47804](https://github.com/github/gh-aw/issues/47804) legacy-security: enable emits `sudo -E awf` but installs awf with --rootless, so the agent fails at startup with `sudo: awf: command not found` — 2026-07-28
- [#47643](https://github.com/github/gh-aw/issues/47643) Safe-outputs sanitizer breaks Slack mrkdwn links (`<url|label>`) in custom safe-job string inputs — 2026-07-27
- [#42490](https://github.com/github/gh-aw/issues/42490) Feature: support runtime/dynamic reviewers & assignees on create-pull-request (e.g. triggering PR author) — 2026-07-01
- [#38210](https://github.com/github/gh-aw/issues/38210) submit_pull_request_review safe output silently fails when workflow is triggered by workflow_run (no PR   context) — 2026-06-18
- [#33188](https://github.com/github/gh-aw/issues/33188) bug: `gh aw compile` should validate required `workflows:` field on `workflow_run` trigger — 2026-05-19
- [#26923](https://github.com/github/gh-aw/issues/26923) Safe-output patch generator uses triggering repo's default branch instead of configured `base_branch` — 2026-04-18

### @chrizbo (7 issues)
- [#34980](https://github.com/github/gh-aw/issues/34980) Use Codex structured outputs for threat detection parsing — 2026-05-27
- [#32446](https://github.com/github/gh-aw/issues/32446) Codex OpenAI proxy fails because OPENAI_API_KEY is excluded from AWF sandbox — 2026-05-21
- [#31399](https://github.com/github/gh-aw/issues/31399) labels: filter causes push-triggered runs to fail instead of skip — 2026-05-11
- [#28158](https://github.com/github/gh-aw/issues/28158) create-pull-request with target-repo: safe_outputs checkout uses triggering repo's ref instead of target repo's default branch — 2026-04-27
- [#22510](https://github.com/github/gh-aw/issues/22510) upload-asset safe output doesn't work for private repos — 2026-03-25
- [#21863](https://github.com/github/gh-aw/issues/21863) `add-comment` safe output declared in frontmatter but missing from compiled handler config — 2026-03-20
- [#19347](https://github.com/github/gh-aw/issues/19347) Bug: Cross-repo `update-issue` safe-outputs broken — `repo` missing from tool schema + wildcard validation fails — 2026-03-03

### @heiskr (7 issues)
- [#51843](https://github.com/github/gh-aw/issues/51843) Cached Copilot CLI activation skips the /usr/local/bin wrapper, so agent spawn fails with ENOENT — 2026-08-13
- [#48934](https://github.com/github/gh-aw/issues/48934) create_pull_request: pushed commit can contain files that allowed-files/excluded-files should have kept out — 2026-08-01
- [#47638](https://github.com/github/gh-aw/issues/47638) runtime: push_to_pull_request_branch resolves branch/base against workspace root in multi-repo checkout when subrepo origin/HEAD is unset — 2026-07-29
- [#46099](https://github.com/github/gh-aw/issues/46099) push_to_pull_request_branch: no repo param, so target:'*' can't push to sub-repo checkouts in multi-repo workflows — 2026-08-02
- [#45297](https://github.com/github/gh-aw/issues/45297) create_pull_request push-failure fallback hard-fails when the target repo has issues disabled — 2026-07-14
- [#39841](https://github.com/github/gh-aw/issues/39841) compile rewrites dependabot.yml: strips comments and reorders keys (not prettier-compliant) — 2026-06-18
- [#20394](https://github.com/github/gh-aw/issues/20394) Support configuring a different repository for failure issues — 2026-03-11

### @lpcox (7 issues)
- [#51124](https://github.com/github/gh-aw/issues/51124) add-labels safe output fails on pull requests with invalid UpdatePullRequestInput mutation — 2026-08-07
- [#35972](https://github.com/github/gh-aw/issues/35972) Bump firewall to v0.25.58 and gateway to v0.3.22 — 2026-05-30
- [#35937](https://github.com/github/gh-aw/issues/35937) [awf] Compiler lacks Anthropic WIF support — EngineAuthConfig and ClaudeEngine need extension — 2026-05-30
- [#30634](https://github.com/github/gh-aw/issues/30634) Support importing engine.mcp.tool-timeout from shared workflows — 2026-05-06
- [#29353](https://github.com/github/gh-aw/issues/29353) Support configurable session timeout in workflow frontmatter — 2026-04-30
- [#29191](https://github.com/github/gh-aw/issues/29191) feat: Model fallback when configured model is unavailable — 2026-05-16
- [#22281](https://github.com/github/gh-aw/issues/22281) push_repo_memory: total memory size check accumulates git diff history instead of measuring current files — 2026-03-22

### @mrjf (7 issues)
- [#32271](https://github.com/github/gh-aw/issues/32271) push_to_pull_request_branch: merge commits blocked by both signed and unsigned push paths — 2026-05-15
- [#32069](https://github.com/github/gh-aw/issues/32069) safe_outputs: git fetch fails when bundle targets the currently checked-out branch — 2026-05-14
- [#31600](https://github.com/github/gh-aw/issues/31600) Bundle transport still fails in shallow checkout: git fetch rejects bundle prerequisites — 2026-05-12
- [#29152](https://github.com/github/gh-aw/issues/29152) create_pull_request should reuse existing branch when preserve-branch-name is enabled — 2026-04-29
- [#28955](https://github.com/github/gh-aw/issues/28955) create_pull_request patch uses stale origin/branchName instead of merge-base with default branch — 2026-04-28
- [#28471](https://github.com/github/gh-aw/issues/28471) create_pull_request 100-file limit counts full branch diff, not per-push diff — 2026-04-25
- [#28197](https://github.com/github/gh-aw/issues/28197) push_to_pull_request_branch should compute patch size relative to PR branch head, not checkout base — 2026-04-24

### @arezero (6 issues)
- [#20515](https://github.com/github/gh-aw/issues/20515) (Feature Request): `allowed-files` is an allowlist, not an "additionally allow" list — undocumented and counterintuitive — 2026-03-12
- [#20514](https://github.com/github/gh-aw/issues/20514) `AGENTS.md` in `protected_files` list blocks legitimate modifications — 2026-04-15
- [#20513](https://github.com/github/gh-aw/issues/20513) `protected_path_prefixes` overrides `allowed-files` — no way to allow `.github/` files via frontmatter — 2026-03-15
- [#20512](https://github.com/github/gh-aw/issues/20512) `reply_to_pull_request_review_comment` tool generated in `tools.json` but missing from `config.json` — 2026-03-11
- [#20511](https://github.com/github/gh-aw/issues/20511) `clean_git_credentials.sh` breaks `push_to_pull_request_branch` — 2026-03-11
- [#20510](https://github.com/github/gh-aw/issues/20510) `bots:` allowlist does not override `pre_activation` team membership check — 2026-03-11

### @danielmeppiel (6 issues)
- [#35688](https://github.com/github/gh-aw/issues/35688) Expression-harvesting pass hoists ${{ ... }} tokens from inside bash # comments into step env, breaking workflow load (regression since v0.76) — 2026-05-29
- [#29076](https://github.com/github/gh-aw/issues/29076) Import-input arrays are stringified as Go-slice `[a b]` instead of JSON, breaking `jq --argjson` consumers — 2026-04-29
- [#28678](https://github.com/github/gh-aw/issues/28678) Feature request: first-class label-name filter on `pull_request_target.types: [labeled]` (avoid red "skip via exit 1" idiom) — 2026-04-27
- [#20663](https://github.com/github/gh-aw/issues/20663) The `dependencies:` documentation undersells APM and lacks guidance for users — 2026-03-12
- [#20380](https://github.com/github/gh-aw/issues/20380) feat: Move APM dependency resolution to activation job via pack/unpack — 2026-03-11
- [#19810](https://github.com/github/gh-aw/issues/19810) Step summary truncates agent output at 500 chars with no visible warning — 2026-03-06

### @j-srodka (6 issues)
- [#25199](https://github.com/github/gh-aw/issues/25199) Configurable or documented runs-on for generated agentics maintenance workflow (self-hosted fleets) — 2026-04-08
- [#23485](https://github.com/github/gh-aw/issues/23485) Generated jobs lack a compile-stable runner override/inheritance mechanism — 2026-03-30
- [#23484](https://github.com/github/gh-aw/issues/23484) Compiled <safe-output-tools> can omit custom safe-output tools/jobs — 2026-03-29
- [#23483](https://github.com/github/gh-aw/issues/23483) Custom safe-output jobs cannot declare needs / ordering relative to generated jobs (e.g. safe_outputs) — 2026-03-29
- [#23482](https://github.com/github/gh-aw/issues/23482) Compiler-generated repo-memory push concurrency is broader than the actual write surface — 2026-03-30
- [#23461](https://github.com/github/gh-aw/issues/23461) gh pr checkout fails when GH_HOST points at a local proxy host while git remotes use the real GitHub host — 2026-03-31

### @srgibbs99 (6 issues)
- [#22939](https://github.com/github/gh-aw/issues/22939) BUG: AWF agent cannot reach Postgres started via `services:` — 2026-03-31
- [#19640](https://github.com/github/gh-aw/issues/19640) Bug: `gh aw upgrade` wraps `uses` value in quotes, including the inline comment — 2026-03-05
- [#19622](https://github.com/github/gh-aw/issues/19622) Bug: `gh aw upgrade` and `gh aw compile` produce different lock files — toggle endlessly — 2026-03-05
- [#18751](https://github.com/github/gh-aw/issues/18751) Bug Report: `safeoutputs` MCP server crashes with `context is not defined` on `create_pull_request` — 2026-03-01
- [#18745](https://github.com/github/gh-aw/issues/18745) Bug: | block scalar description in safe-inputs breaks generated Python script — 2026-02-28
- [#17298](https://github.com/github/gh-aw/issues/17298) HTML in `update-issue` body gets escaped/mangled — 2026-02-21

### @straub (6 issues)
- [#44951](https://github.com/github/gh-aw/issues/44951) safe_outputs: support local body file references with strict runtime safeguards — 2026-08-02
- [#44842](https://github.com/github/gh-aw/issues/44842) SM-IS-01 maxLength exemption missing from body/content fields across most tools — follow-up to #43867 — 2026-07-16
- [#43867](https://github.com/github/gh-aw/issues/43867) create_discussion and create_issue body fields silently capped at 10 KB — missing maxLength to opt out of SM-IS-01 global cap (cf. add_comment) — 2026-07-07
- [#24569](https://github.com/github/gh-aw/issues/24569) Bug: `github_mcp_app_token` activation output silently skipped — regression introduced in #24251 — 2026-04-04
- [#19631](https://github.com/github/gh-aw/issues/19631) `gh aw upgrade` Reformats `copilot-setup-steps` — 2026-03-08
- [#18921](https://github.com/github/gh-aw/issues/18921) actions/create-github-app-token warning — 2026-04-15

### @Evangelink (5 issues)
- [#48358](https://github.com/github/gh-aw/issues/48358) DefaultCopilotVersion drifts past compat.json max-agent, forcing a network install on every job and disabling the toolcache path — 2026-08-01
- [#43189](https://github.com/github/gh-aw/issues/43189) ^Gll: <level> + write-only scope expands to invalid id-token: read in generated lock file — 2026-07-04
- [#38566](https://github.com/github/gh-aw/issues/38566) Feature: built-in AI-authorship disclosure footer for safe-outputs (or shared snippet support) — 2026-07-10
- [#38565](https://github.com/github/gh-aw/issues/38565) Feature: classify failure causes (infra vs agent) before eport-failure-as-issue triggers — 2026-07-09
- [#38564](https://github.com/github/gh-aw/issues/38564) Feature: agent-job-level if:/
eeds: hook to gate the agent on a custom setup job — 2026-08-02

### @johnpreed (5 issues)
- [#49010](https://github.com/github/gh-aw/issues/49010) update_project: numeric fields are inferred as SINGLE_SELECT and skipped — 2026-07-30
- [#25687](https://github.com/github/gh-aw/issues/25687) dispatch_workflow handler does not resolve #temporary_id references in input values — 2026-04-10
- [#23777](https://github.com/github/gh-aw/issues/23777) `gh aw update` rewrites local `imports:` to cross-repo paths that fail at runtime — 2026-04-01
- [#23212](https://github.com/github/gh-aw/issues/23212) gh aw add rewrites {{#import shared/X.md}} with incorrect cross-repo path (resolves from repo root instead of .github/workflows/) — 2026-04-01
- [#21334](https://github.com/github/gh-aw/issues/21334) update_project safe output: add content_repo for cross-repo project item resolution — 2026-03-17

### @kbreit-insight (5 issues)
- [#24930](https://github.com/github/gh-aw/issues/24930) SARIF upload gives "Resource not accessible by integration" error — 2026-04-11
- [#23940](https://github.com/github/gh-aw/issues/23940) SARIF upload requires additional git commit references — 2026-04-03
- [#23725](https://github.com/github/gh-aw/issues/23725) create-code-scanning-alert safe-output doesn't seem to work as it should — 2026-04-01
- [#22430](https://github.com/github/gh-aw/issues/22430) create_code_scanning_alert may be broken — 2026-03-24
- [#21978](https://github.com/github/gh-aw/issues/21978) gh aw new safe-outputs are not always valid — 2026-03-20

### @mnkiefer (5 issues)
- [#45678](https://github.com/github/gh-aw/issues/45678) Evolve experimental `bootstrap` config into `add`/`add-wizard` — 2026-07-27
- [#44757](https://github.com/github/gh-aw/issues/44757) `gh aw add` does not resolve `uses:` references in imported files — 2026-07-10
- [#41789](https://github.com/github/gh-aw/issues/41789) Add fails for nested agentic workflow bundles — 2026-06-27
- [#22409](https://github.com/github/gh-aw/issues/22409) Option `staged: true` does not work within individual safe outputs — 2026-03-25
- [#19836](https://github.com/github/gh-aw/issues/19836) [research] Overview of docs improver agents — 2026-03-07

### @mrfelton (5 issues)
- [#47765](https://github.com/github/gh-aw/issues/47765) Compile drops container digest pin: cli-proxy:0.27.11 missing from baked default pin table (v0.81.6) — 2026-07-26
- [#39764](https://github.com/github/gh-aw/issues/39764) actions-lock.json firewall container pins drift from compiled .lock.yml (never bumped to the CLI's bundled AWF version) — 2026-06-18
- [#38782](https://github.com/github/gh-aw/issues/38782) logs: all-workflows mode stops pagination when a batch filters to zero (skipped/cancelled-only), silently truncating results in high-CI-volume repos — 2026-06-22
- [#38326](https://github.com/github/gh-aw/issues/38326) bug: runtime setup-cli step for custom `steps:` is emitted unpinned (github/gh-aw/actions/setup-cli@v0.72.1) — 2026-06-10
- [#37366](https://github.com/github/gh-aw/issues/37366) create-code-scanning-alert: upload_code_scanning_sarif job missing `actions: read`, fails on private repos — 2026-06-06

### @tsm-harmoney (5 issues)
- [#41039](https://github.com/github/gh-aw/issues/41039) Sub-agent `model:` override silently ignored under the Copilot engine — 2026-06-27
- [#39544](https://github.com/github/gh-aw/issues/39544) Sub-agent `model:` frontmatter is ignored — sub-agent always runs on parent model — 2026-06-17
- [#39382](https://github.com/github/gh-aw/issues/39382) Inline sub-agents not extracted when workflow suppresses github-context block — 2026-06-17
- [#31695](https://github.com/github/gh-aw/issues/31695) Edit tool fails with GPT-5.4: 400 Invalid type for 'messages[x].tool_calls[x].type': expected one of 'function', 'all...ols', or 'custom', but got null instead. — 2026-05-15
- [#27880](https://github.com/github/gh-aw/issues/27880) gh aw compile reports allowed-base-branches as unknown for safe-outputs.create-pull-reques — 2026-04-22

### @zarenner (5 issues)
- [#40156](https://github.com/github/gh-aw/issues/40156) Don't (incorrectly) assume RUNNER_TOOL_CACHE fallbacks — 2026-06-21
- [#38979](https://github.com/github/gh-aw/issues/38979) Clean up stale gh-aw containers on self-hosted runners before binding gateway ports — 2026-06-18
- [#35577](https://github.com/github/gh-aw/issues/35577) engine: expose apiProxy.modelFallback in compiler frontmatter (currently requires lock-file editing to disable middle_power rewrites that break BYOK Azure deployments) — 2026-05-29
- [#35576](https://github.com/github/gh-aw/issues/35576) BYOK: COPILOT_GITHUB_TOKEN is auto-injected even when COPILOT_PROVIDER_BASE_URL is set, leaking as fallback Bearer to external providers (HTTP 401) — 2026-05-29
- [#35575](https://github.com/github/gh-aw/issues/35575) BYOK: pathSetup `export COPILOT_API_KEY="$COPILOT_DUMMY_BYOK"` shadows COPILOT_PROVIDER_API_KEY, breaking AWF Copilot key resolution (HTTP 503/401) — 2026-05-30

### @drehelis (4 issues)
- [#42419](https://github.com/github/gh-aw/issues/42419) retry loop drained all tokens #3 — 2026-06-30
- [#41364](https://github.com/github/gh-aw/issues/41364) retry loop drained all tokens #2 — 2026-06-25
- [#39149](https://github.com/github/gh-aw/issues/39149) retry loop drained all tokens — 2026-06-17
- [#25304](https://github.com/github/gh-aw/issues/25304) codex exec command line argument misplaced — 2026-04-10

### @github-antoine-brechon (4 issues)
- [#44530](https://github.com/github/gh-aw/issues/44530) Follow-up to #44249: threat-detection still no-ops on `arc-dind` pull step omits `build-tools`, so the sysroot-stage fails (`No such image`) — 2026-07-13
- [#44251](https://github.com/github/gh-aw/issues/44251) MCP gateway can't reach the Docker daemon on split-daemon topologies (ARC/DinD, `DOCKER_HOST=tcp://`): socket-GID resolution assumes a local `/var/run/docker.sock` — 2026-07-10
- [#44249](https://github.com/github/gh-aw/issues/44249) Threat-detection job silently no-ops on `arc-dind` runners: Copilot binary not staged into the chroot (`spawn /usr/local/bin/copilot ENOENT`) — 2026-07-09
- [#34896](https://github.com/github/gh-aw/issues/34896) [ARC-DinD] ARC/DinD support in v0.75.4 still requires workflow-level workarounds — 2026-07-08

### @jamesadevine (4 issues)
- [#37806](https://github.com/github/gh-aw/issues/37806) gh aw hangs at startup when invoked under a pty/pipe wrapper on Windows (speculative) — 2026-06-08
- [#28957](https://github.com/github/gh-aw/issues/28957) feature request: compile time validation for front matter trigger conditions — 2026-04-29
- [#26407](https://github.com/github/gh-aw/issues/26407) ecosystem_domains.json: add lean ecosystem entry — 2026-04-15
- [#26406](https://github.com/github/gh-aw/issues/26406) ecosystem_domains.json: python entry contains crates.io domains — 2026-04-15

### @JamesNK (4 issues)
- [#29310](https://github.com/github/gh-aw/issues/29310) Replace repo-memory patch size limit with a rate limit over time — 2026-05-16
- [#28867](https://github.com/github/gh-aw/issues/28867) Only push repo memory on success — 2026-04-28
- [#28863](https://github.com/github/gh-aw/issues/28863) Large content is not passed to output job — 2026-06-08
- [#28704](https://github.com/github/gh-aw/issues/28704) repo-memory file size limits are very small — 2026-04-28

### @JanKrivanek (4 issues)
- [#25656](https://github.com/github/gh-aw/issues/25656) Safe-output tool 'create_pull_request_review_comment' not found at runtime despite correct declaration — 2026-04-11
- [#25439](https://github.com/github/gh-aw/issues/25439) submit-pull-request-review: allow filtering allowed event types (APPROVE, COMMENT, REQUEST_CHANGES) — 2026-04-09
- [#25436](https://github.com/github/gh-aw/issues/25436) 'ready_for_review' state not supported for 'pull_request_target' — 2026-08-02
- [#20187](https://github.com/github/gh-aw/issues/20187) Job-level concurrency group ignores workflow inputs — 2026-03-09

### @jitran (4 issues)
- [#47418](https://github.com/github/gh-aw/issues/47418) Bug: Permissions block is not supported in custom jobs — 2026-07-23
- [#38969](https://github.com/github/gh-aw/issues/38969) Bug: safe-outputs::dispatch-workflow does not support cross repo dispatch — 2026-06-18
- [#37052](https://github.com/github/gh-aw/issues/37052) close_pull_request safe output doesn't interpolate dynamic input — 2026-06-05
- [#33649](https://github.com/github/gh-aw/issues/33649) Bug: Checkout settings only apply to the agents job of the AW run — 2026-05-21

### @jonathanpeppers (4 issues)
- [#46847](https://github.com/github/gh-aw/issues/46847) Safeoutputs backend starts after gateway timeout, remains at zero tools, and workflow reports success — 2026-07-20
- [#38900](https://github.com/github/gh-aw/issues/38900) Top-level `environment:` frontmatter is not propagated to the `detection` job — 2026-06-12
- [#32893](https://github.com/github/gh-aw/issues/32893) copilot_driver.cjs not found - workflow compiled with v0.68.3 but setup action is v0.74.1 — 2026-06-08
- [#30662](https://github.com/github/gh-aw/issues/30662) Conclusion comment shows success when safe_outputs fails to submit PR review — 2026-05-06

### @kaovilai (4 issues)
- [#32596](https://github.com/github/gh-aw/issues/32596) protected-files fallback-to-issue: handler attempts git push before short-circuiting, produces inferior fallback issue — 2026-05-16
- [#32587](https://github.com/github/gh-aw/issues/32587) protected-files fallback-to-issue: include `Closes #N` in pre-filled compare URL so merging auto-closes the issue — 2026-05-16
- [#32482](https://github.com/github/gh-aw/issues/32482) Feature: title-based deduplication for create-issue safe-output handler — 2026-05-16
- [#32467](https://github.com/github/gh-aw/issues/32467) Bundle apply fails due to shallow clone (fetch-depth: 1) in safe_outputs job — 2026-05-15

### @loganrosen (4 issues)
- [#50584](https://github.com/github/gh-aw/issues/50584) trial: forwards `issue_number` to workflows that don't declare it, causing HTTP 422 and a silently skipped dispatch — 2026-08-05
- [#50583](https://github.com/github/gh-aw/issues/50583) compile: re-adds ineffective `merge=ours` to .gitattributes, overwriting repo-owned policy — 2026-08-05
- [#50581](https://github.com/github/gh-aw/issues/50581) trial: reports "All trials completed successfully" and exits 0 when safe-output results contain errors — 2026-08-06
- [#50580](https://github.com/github/gh-aw/issues/50580) trial: `--logical-repo` leaves `<github-context>.repository` pointing at the host repo — 2026-08-05

### @matiloti (4 issues)
- [#47076](https://github.com/github/gh-aw/issues/47076) otel: gh-aw.agent.conclusion reports run.status=success / STATUS_CODE_OK when the Copilot CLI step exits non-zero (error_count=0) — 2026-07-22
- [#46259](https://github.com/github/gh-aw/issues/46259) Copilot engine: <mcp-clis> omits CLI-mounted github/azure-devops while <github-mcp-tools> still assumes native tools → intermittent GitHub access / silent no-ops — 2026-07-20
- [#46184](https://github.com/github/gh-aw/issues/46184) safeoutputs gateway registers 0 tools → every safe-output call fails "unknown tool" → silent green no-op (reproduces on v0.82.9, after #43057) — 2026-07-28
- [#30809](https://github.com/github/gh-aw/issues/30809) pull_request_review trigger fails activation: ERR_VALIDATION in add_workflow_run_comment.cjs (regression from #30354) — 2026-07-09

### @MauroDruwel (4 issues)
- [#30178](https://github.com/github/gh-aw/issues/30178) gh aw upgrade: still warns 'Remove unsafe secrets from engine.env' despite fix in #29378 for compile — 2026-05-04
- [#30169](https://github.com/github/gh-aw/issues/30169) BYOK: Authorization header is badly formatted when using COPILOT_PROVIDER_API_KEY with external provider (v0.71.4) — 2026-05-09
- [#29379](https://github.com/github/gh-aw/issues/29379) question: why is COPILOT_GITHUB_TOKEN still required when using an external provider? — 2026-05-01
- [#29378](https://github.com/github/gh-aw/issues/29378) docs: COPILOT_PROVIDER_* variables not documented and strict-mode allowlist not updated — 2026-05-01

### @pholleran (4 issues)
- [#36324](https://github.com/github/gh-aw/issues/36324) gh aw compile expands safe-output token secrets into runtime config file (${RUNNER_TEMP}/gh-aw/safeoutputs/config.json) — 2026-06-02
- [#25313](https://github.com/github/gh-aw/issues/25313) Copilot CLI should retry on transient CAPIError 400 Bad Request during agentic workflow execution — 2026-04-08
- [#23572](https://github.com/github/gh-aw/issues/23572) Lock file generator drops permissions on agent job and omits them on detection job — 2026-03-30
- [#21313](https://github.com/github/gh-aw/issues/21313) checkout: false still emits 'Configure Git credentials' steps that fail without .git — 2026-03-17

### @rabo-unumed (4 issues)
- [#31660](https://github.com/github/gh-aw/issues/31660) Bug: `gh aw logs` and `gh aw status` ignore `--repo` and fail without local .github/workflows — 2026-05-15
- [#31578](https://github.com/github/gh-aw/issues/31578) `gh aw audit` may double-count cached input tokens and underreport cache hit rate in “Token Usage (Firewall Proxy)” — 2026-05-11
- [#31513](https://github.com/github/gh-aw/issues/31513) `gh aw logs` date-range filtering can return runs outside the requested window — 2026-05-11
- [#20679](https://github.com/github/gh-aw/issues/20679) `gh aw logs` requests unsupported `path` JSON field from `gh run list`, then misclassifies the error as an authentication failure — 2026-03-12

### @rspurgeon (4 issues)
- [#26475](https://github.com/github/gh-aw/issues/26475) Compiler emits annotated tag object SHA for gh-aw-actions pins; Renovate rewrites to peeled commit SHA — 2026-04-15
- [#19451](https://github.com/github/gh-aw/issues/19451) Bug: `gh aw upgrade` does not set a sha for `setup-cli` in `copilot-setup-steps.yml` — 2026-03-04
- [#18373](https://github.com/github/gh-aw/issues/18373) `gh aw compile` consistent actions/setup sha generation — 2026-02-26
- [#15595](https://github.com/github/gh-aw/issues/15595) safe-outputs create-discussion does not apply configured labels — 2026-02-14

### @seesharprun (4 issues)
- [#49210](https://github.com/github/gh-aw/issues/49210) Potentially allow per-output github-app override in safe-outputs — 2026-07-31
- [#48903](https://github.com/github/gh-aw/issues/48903) `{ai_credits_suffix}` is the only footer variable for AI cost metadata — expose individual components (`{ai_model}`, `{ai_credits}`) for custom formatting — 2026-07-29
- [#48882](https://github.com/github/gh-aw/issues/48882) Why do issue/comment (and most) safe-outputs require `contents: read` for repository file access? — 2026-07-29
- [#48877](https://github.com/github/gh-aw/issues/48877) `add-labels` safe-output always mints `pull-requests: write`; no `pull-requests: false` opt-out like `add-comment` — 2026-08-01

### @trask (4 issues)
- [#31612](https://github.com/github/gh-aw/issues/31612) `gh aw compile` produces different lockfiles for fork contributors vs the upstream CI checkout, with no in-repo way to make them match — 2026-05-12
- [#31241](https://github.com/github/gh-aw/issues/31241) Sandboxed Copilot workflows should set responses wire API for GPT-5 models in BYOK/offline mode — 2026-05-10
- [#31098](https://github.com/github/gh-aw/issues/31098) Bug: `--schedule-seed` is silently overridden by per-file git-remote detection during compile — 2026-05-09
- [#31097](https://github.com/github/gh-aw/issues/31097) Bug: `gh aw compile` on Windows silently drops the `Merge remote .github folder` step for agent imports — 2026-05-09

### @v1v (4 issues)
- [#47285](https://github.com/github/gh-aw/issues/47285) bug: from version v0.82.11 onwards — 2026-07-26
- [#46213](https://github.com/github/gh-aw/issues/46213) Feature Request: override OTEL_SERVICE_NAME when using the observability feature — 2026-07-20
- [#41482](https://github.com/github/gh-aw/issues/41482) allow to customise report-failure-as-issue without the need to modify the GH_AW_FAILURE_REPORT_AS_ISSUE in the lock file manually — 2026-06-29
- [#39372](https://github.com/github/gh-aw/issues/39372) on.workflow_call event does not support on.reactions — 2026-06-17

### @wtgodbe (4 issues)
- [#32834](https://github.com/github/gh-aw/issues/32834) Bundle-based push path skips temporary ID substitution in file contents — 2026-05-19
- [#26057](https://github.com/github/gh-aw/issues/26057) bug: resolveIssueNumber should strip surrounding quotes from `item_number` values — 2026-04-14
- [#25130](https://github.com/github/gh-aw/issues/25130) Temporary ID references in patch content are not resolved before `git am` — 2026-04-12
- [#24921](https://github.com/github/gh-aw/issues/24921) Agent denied network access via curl to explicitly allowed domains; sometimes gives up entirely — 2026-04-06

### @bmerkle (3 issues)
- [#31689](https://github.com/github/gh-aw/issues/31689) regression in gh aw version v0.72.1 with daily-repo-status.md — 2026-05-12
- [#26621](https://github.com/github/gh-aw/issues/26621) problem after gh aw update: Two different actions share the exact same commit SHA — 2026-04-16
- [#20646](https://github.com/github/gh-aw/issues/20646) invalid html anchor used in error message: CONTRIBUTING.md#prerequisites and missing description of necessary tools — 2026-03-12

### @consulthys (3 issues)
- [#39748](https://github.com/github/gh-aw/issues/39748) safeoutputs MCP: git dubious ownership blocks create_pull_request in agent job (bundle branch pinning); workflow-level safe.directory workarounds ineffective — 2026-06-17
- [#39670](https://github.com/github/gh-aw/issues/39670) v0.80.0: safeoutputs MCP container uses GITHUB_WORKSPACE/actions path that does not exist in consumer repos — 2026-06-16
- [#39504](https://github.com/github/gh-aw/issues/39504) update_issue safe output fails on workflow_dispatch from centralized slash-command routing (issue context missing) — 2026-06-16

### @Corb3nik (3 issues)
- [#21306](https://github.com/github/gh-aw/issues/21306) Make push_to_pull_request_branch cross-repo — 2026-04-25
- [#19080](https://github.com/github/gh-aw/issues/19080) create_pull_request generates wrong patch (subproject commit) when current: true is on non-root checkout — 2026-05-26
- [#18825](https://github.com/github/gh-aw/issues/18825) Fix checkout frontmatter: emit token (not github-token) for actions/checkout — 2026-02-28

### @davidahmann (3 issues)
- [#18121](https://github.com/github/gh-aw/issues/18121) Add explicit CI state classification command for gh-aw PR triage — 2026-02-24
- [#17151](https://github.com/github/gh-aw/issues/17151) Stabilize frontmatter hash across LF/CRLF newline conventions — 2026-02-20
- [#16360](https://github.com/github/gh-aw/issues/16360) Add lock schema compatibility gate for compiled .lock.yml files — 2026-02-17

### @davidslater (3 issues)
- [#50656](https://github.com/github/gh-aw/issues/50656) Meta: enable gh-aw-threat-detection v0.4.0 on the external detection path — 2026-08-07
- [#50651](https://github.com/github/gh-aw/issues/50651) threat-detection: enable and upload the structured JSONL run log on the external path — 2026-08-07
- [#50647](https://github.com/github/gh-aw/issues/50647) threat-detection: stage prompt-template, prompt-import-tree, aw_info.json and comment-memory into the detection dir — 2026-08-06

### @dholmes (3 issues)
- [#34949](https://github.com/github/gh-aw/issues/34949) Update hide-older-comments in add-comment to support multiple comments — 2026-06-09
- [#29228](https://github.com/github/gh-aw/issues/29228) Allow for setting team_reviewers on add_reviewer tool call — 2026-04-30
- [#23578](https://github.com/github/gh-aw/issues/23578) Can not fetch members from org when using an app token — 2026-03-31

### @dsibilio (3 issues)
- [#50894](https://github.com/github/gh-aw/issues/50894) Still unable to add labels on PRs after recompiling with latest gh aw 0.85.4 — 2026-08-07
- [#50631](https://github.com/github/gh-aw/issues/50631) 'add_labels' does not seem to work anymore since a couple weeks — 2026-08-05
- [#36196](https://github.com/github/gh-aw/issues/36196) DependaBot ignore rule for gh-aw-actions not respected by DependaBot — 2026-06-01

### @eaftan (3 issues)
- [#23257](https://github.com/github/gh-aw/issues/23257) bug: missing-tool and missing-data have surprising create-issue behavior depending on implicit vs explicit enablement — 2026-03-28
- [#20457](https://github.com/github/gh-aw/issues/20457) Codex is able to use web search even when tool is not provided — 2026-03-12
- [#18412](https://github.com/github/gh-aw/issues/18412) User feedback: Actions run page should link to .md file instead of .lock.yml — 2026-03-28

### @holwerda (3 issues)
- [#44844](https://github.com/github/gh-aw/issues/44844) github MCP tools never registered by Claude Code despite the server answering gateway RPC calls successfully — 2026-07-13
- [#42926](https://github.com/github/gh-aw/issues/42926) `safe_outputs` default checkout of workflow repo uses `safe-outputs.github-app` token, breaking cross-org workflows — 2026-07-09
- [#21243](https://github.com/github/gh-aw/issues/21243) Support `github-app:` auth and Claude Code plugin registration for `dependencies:` (APM) — 2026-03-16

### @lupinthe14th (3 issues)
- [#26542](https://github.com/github/gh-aw/issues/26542) safe-outputs: activation config and handler config have different protected_files/protected_path_prefixes for Claude engine workflows — 2026-04-16
- [#26441](https://github.com/github/gh-aw/issues/26441) gh aw compile v0.68.1 pins actions/github-script@v9 to two different SHAs — 2026-04-15
- [#18712](https://github.com/github/gh-aw/issues/18712) Copilot CLI does not recognize HTTP-based custom MCP server tools despite successful gateway connection — 2026-03-03

### @MattSkala (3 issues)
- [#40354](https://github.com/github/gh-aw/issues/40354) `gh aw init/upgrade` installs undocumented `.github/agents/agentic-workflows.md` that references unresolvable local `.github/aw/*.md` paths — 2026-06-21
- [#24567](https://github.com/github/gh-aw/issues/24567) Invalid tavily MCP search link and config in docs — 2026-04-05
- [#21203](https://github.com/github/gh-aw/issues/21203) Allow conditional trigger filtering without failing workflow runs — 2026-03-16

### @Mossaka (3 issues)
- [#25381](https://github.com/github/gh-aw/issues/25381) Playground editor fails to load: duplicate @codemirror/state versions from esm.sh — 2026-07-11
- [#21644](https://github.com/github/gh-aw/issues/21644) Pipeline reports failure when Copilot CLI hits rate limit after successful completion — 2026-04-10
- [#21630](https://github.com/github/gh-aw/issues/21630) Support sparse-checkout in compiled workflows for large monorepos — 2026-03-18

### @neta-vega (3 issues)
- [#48315](https://github.com/github/gh-aw/issues/48315) Bump default Copilot fallback model from claude-sonnet-4.6 to claude-sonnet-5 — 2026-07-28
- [#26447](https://github.com/github/gh-aw/issues/26447) Support configurable `runs-on` for the generated agentics-maintenance workflow — 2026-04-15
- [#25895](https://github.com/github/gh-aw/issues/25895) slash_command: scope option to restrict trigger event types — 2026-04-12

### @NicoAvanzDev (3 issues)
- [#21542](https://github.com/github/gh-aw/issues/21542) push-to-pull-request-branch safe-output fails with "Cannot generate incremental patch: failed to fetch" due to shallow base_ref checkout in safe_outputs job — 2026-03-18
- [#20540](https://github.com/github/gh-aw/issues/20540) push_to_pull_request_branch: git fetch still fails after clean_git_credentials.sh (v0.53.3) — 2026-03-11
- [#20528](https://github.com/github/gh-aw/issues/20528) push-to-pull-request-branch defaults to max: 0 instead of documented default max: 1 — 2026-03-11

### @rbstp (3 issues)
- [#51248](https://github.com/github/gh-aw/issues/51248) gh-aw-firewall/{agent,api-proxy,squid} emitted tag-only in v0.86.1 lock files (regression of #43307 / #38561) — 2026-08-08
- [#50447](https://github.com/github/gh-aw/issues/50447) safe-outputs: report-failed-jobs missing from the JSON schema, so the new failed-job issue reporting cannot be disabled — 2026-08-06
- [#49433](https://github.com/github/gh-aw/issues/49433) sandbox.agent.memory is silently ignored: never extracted from frontmatter — 2026-08-01

### @reggie-k (3 issues)
- [#50537](https://github.com/github/gh-aw/issues/50537) Having Zizmor run as part of the CI — 2026-08-05
- [#48565](https://github.com/github/gh-aw/issues/48565) Compiler: sink-visibility runtime expression triggers zizmor template-injection — 2026-07-28
- [#42779](https://github.com/github/gh-aw/issues/42779) Controlling required permissions in maintenance workflow — 2026-07-04

### @romainh-betclic (3 issues)
- [#47531](https://github.com/github/gh-aw/issues/47531) [ARC/DinD] Deferred Node.js setup omits daemon-visible relocation — 2026-07-23
- [#47529](https://github.com/github/gh-aw/issues/47529) Unnamed custom checkout steps drop deferred runtime setup — 2026-07-23
- [#28143](https://github.com/github/gh-aw/issues/28143) Threat-detection job omits Setup Node.js but launches copilot_driver.cjs via node → 'node: command not found' — 2026-04-23

### @Rubyj (3 issues)
- [#31542](https://github.com/github/gh-aw/issues/31542) Codex engine: `codex exec -c model=` is ignored by Codex CLI v0.128+; emit `--model` like the Claude engine — 2026-05-11
- [#21432](https://github.com/github/gh-aw/issues/21432) MCP safe-output tools not accessible to Codex in AWF chroot on self-hosted runners (file permission issue) — 2026-03-31
- [#20283](https://github.com/github/gh-aw/issues/20283) setup.sh: create_dir() does not use sudo on Linux, breaks self-hosted runners where runner user lacks write access to /opt/ — 2026-04-04

### @salekseev (3 issues)
- [#25137](https://github.com/github/gh-aw/issues/25137) AWF API proxy doubles https:// scheme in --anthropic-api-target URL — 2026-04-10
- [#25122](https://github.com/github/gh-aw/issues/25122) checkout.token from custom jobs: fails at runtime when token-minting action masks output — 2026-04-08
- [#24135](https://github.com/github/gh-aw/issues/24135) Support expression-based safe-outputs github-token from auth job outputs — 2026-04-03

### @shubhamtanwar23 (3 issues)
- [#39206](https://github.com/github/gh-aw/issues/39206) `network.allowed` domains are not propagated to the threat-detection job's "Execute GitHub Copilot CLI" step, breaking BYOK (Copilot engine) — 2026-06-17
- [#39205](https://github.com/github/gh-aw/issues/39205) Support array (and object) runner specs for `runs-on-slim`, `safe-outputs.runs-on`, and `safe-outputs.threat-detection.runs-on` — 2026-06-17
- [#39202](https://github.com/github/gh-aw/issues/39202) mcp-scripts: dependencies field is documented and schema-validated but never implemented — 2026-06-18

### @steliosfran (3 issues)
- [#17299](https://github.com/github/gh-aw/issues/17299) [bug] base-branch in assign-to-agent uses customInstructions text instead of GraphQL baseRef field — 2026-02-21
- [#17046](https://github.com/github/gh-aw/issues/17046) [enhancement] Add base-branch support to assign-to-agent safe output for cross-repo PR creation — 2026-02-20
- [#16280](https://github.com/github/gh-aw/issues/16280) Allow `assign-to-agent` safe output to select the repo that the PR should be created in — 2026-02-17

### @susmahad (3 issues)
- [#26276](https://github.com/github/gh-aw/issues/26276) `safe-outputs.actions` custom action tools not exposed to agent MCP toolset — 2026-04-14
- [#25866](https://github.com/github/gh-aw/issues/25866) Strict mode: allow secrets.* in step-level with: for action steps in pre-agent custom steps — 2026-04-12
- [#25710](https://github.com/github/gh-aw/issues/25710) Strict mode blocks secrets.* in step env: bindings — no secure path for workflows that need external secret managers — 2026-04-11

### @szabta89 (3 issues)
- [#29064](https://github.com/github/gh-aw/issues/29064) Proposal: make Repo Mind Light integration more reusable in gh-aw — 2026-05-01
- [#29063](https://github.com/github/gh-aw/issues/29063) Proposal: make Repo Mind Light integration more reusable in gh-aw — 2026-04-30
- [#24037](https://github.com/github/gh-aw/issues/24037) Conclusion job concurrency is static per workflow and cannot be customized — 2026-04-02

### @timdittler (3 issues)
- [#16331](https://github.com/github/gh-aw/issues/16331) push-to-pull-request-branch safe output unconditionally requests issues: write — 2026-02-17
- [#16117](https://github.com/github/gh-aw/issues/16117) create-pull-request: reviewers config not compiled into handler config — 2026-02-16
- [#16107](https://github.com/github/gh-aw/issues/16107) App token for safe-outputs doesn't work — 2026-02-16

### @veverkap (3 issues)
- [#22362](https://github.com/github/gh-aw/issues/22362) Agentic Workflows Double Posting — 2026-03-24
- [#21260](https://github.com/github/gh-aw/issues/21260) Bug: Grumpy Code Wants GH_AW_GITHUB_TOKEN — 2026-03-16
- [#21257](https://github.com/github/gh-aw/issues/21257) Feature Request: Modify PR before creation — 2026-03-16

### @ViktorHofer (3 issues)
- [#18340](https://github.com/github/gh-aw/issues/18340) shell(dotnet) tool denied despite being in allowed tools — requires 'env dotnet' workaround — 2026-02-27
- [#18311](https://github.com/github/gh-aw/issues/18311) gh aw compile does not add pull-requests: write to safe_outputs job when add-comment is configured — 2026-02-25
- [#18310](https://github.com/github/gh-aw/issues/18310) Safe-outputs add-comment strips < and > from markdown code blocks — 2026-04-15

### @abillingsley (2 issues)
- [#23736](https://github.com/github/gh-aw/issues/23736) Make `create-pull-request` auto-close issue behavior configurable — 2026-03-31
- [#19099](https://github.com/github/gh-aw/issues/19099) create-agent-session require wants an OAuth Token — 2026-05-24

### @adamhenson (2 issues)
- [#25345](https://github.com/github/gh-aw/issues/25345) compiled lock files hardcode github.token in Configure Git credentials steps -- breaks in sandboxed runners — 2026-04-10
- [#24282](https://github.com/github/gh-aw/issues/24282) feat: expose compiled token data as job outputs or artifact (not just step summary) — 2026-04-03

### @alexsiilvaa (2 issues)
- [#20781](https://github.com/github/gh-aw/issues/20781) Issue #20664 still unresolved in v0.58.0: target-repo remains unsupported in safe-outputs.submit-pull-request-review — 2026-03-13
- [#20664](https://github.com/github/gh-aw/issues/20664) submit_pull_request_review lacks target-repo support and fails in cross-repo workflows — 2026-03-12

### @alvistar (2 issues)
- [#49952](https://github.com/github/gh-aw/issues/49952) Daily AI Credits guardrail permanently fails open under org-level required workflows — 2026-08-03
- [#45923](https://github.com/github/gh-aw/issues/45923) Threat detection always fails with codex + custom OPENAI_BASE_URL: detection api-proxy never receives the custom target — 2026-07-17

### @babaakihiro (2 issues)
- [#45591](https://github.com/github/gh-aw/issues/45591) Bug: `gh aw` activation hash check still fails for symlinked imports even after #43897 fix — 2026-07-15
- [#43897](https://github.com/github/gh-aw/issues/43897) Bug: sparse checkout does not follow symlinks for .github/agents, causing runtime-import failures — 2026-07-07

### @boydj (2 issues)
- [#33777](https://github.com/github/gh-aw/issues/33777) [ARC-DinD] auto-detection should also engage --docker-host-path-prefix when DOCKER_HOST is a unix socket from a sibling daemon pod — 2026-05-29
- [#33605](https://github.com/github/gh-aw/issues/33605) create-pull-request: protected-files fallback-to-issue + bundle transport drops the branch (no link in fallback issue) — 2026-05-30

### @camposbrunocampos (2 issues)
- [#23726](https://github.com/github/gh-aw/issues/23726) assign_to_agent: allow multiple assignments to same issue when pull_request_repo differs — 2026-04-12
- [#22897](https://github.com/github/gh-aw/issues/22897) Assign to agent seems to be limited for 1 assignment per issue, I would like to extend it to multiple assignments so agent can work on multiple repos. — 2026-04-23

### @chrisfregly (2 issues)
- [#25349](https://github.com/github/gh-aw/issues/25349) Bug in `safe-outputs` Frontmatter Merging Schematics — 2026-04-09
- [#23963](https://github.com/github/gh-aw/issues/23963) Missing Threat Detection Custom Pre-Steps — 2026-04-03

### @CiscoRob (2 issues)
- [#35032](https://github.com/github/gh-aw/issues/35032) Copilot engine model selection should validate unsupported models before AWF provider with BYOK auth failure — 2026-06-11
- [#20416](https://github.com/github/gh-aw/issues/20416) GitHub Agentic Workflow Engine Enhancement Proposal — 2026-03-11

### @cknight (2 issues)
- [#43034](https://github.com/github/gh-aw/issues/43034) Incorrect delta AI credits (and therefore running total AI Credits) shown in token usage — 2026-07-03
- [#39837](https://github.com/github/gh-aw/issues/39837) No cache read tokens used, run was expensive — 2026-06-22

### @cogni-ai-ee (2 issues)
- [#32803](https://github.com/github/gh-aw/issues/32803) docs: Non-existing patterns — 2026-05-17
- [#32741](https://github.com/github/gh-aw/issues/32741) engines.md: Fix broken link to crush repo — 2026-05-17

