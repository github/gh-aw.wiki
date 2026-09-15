# All-Time Community Contributors

This page honors community members who reported issues that were resolved in GitHub Agentic Workflows.

> For the complete list, see the [community issues filter](https://github.com/github/gh-aw/issues?label=community).


### @yskopets (53 issues)
- [#49424](https://github.com/github/gh-aw/issues/49424) Non-Copilot stdio/container MCP server env secrets are raw-substituted into gateway JSON config, breaking on quote/backslash characters — 2026-08-02
- [#43846](https://github.com/github/gh-aw/issues/43846) discussion-task-miner: repo-memory never persists — Step 1/6 write to a subdirectory excluded by the default file-glob — 2026-07-08
- [#39605](https://github.com/github/gh-aw/issues/39605) Feature: configurable custom OTel resource attributes for observability traces — 2026-06-17
- [#39595](https://github.com/github/gh-aw/issues/39595) OTEL_RESOURCE_ATTRIBUTES: un-encoded workflow names (spaces) make strict OTel consumers discard the entire resource — 2026-06-17
- [#39462](https://github.com/github/gh-aw/issues/39462) engine.env: non-string values (numbers/booleans) are silently dropped at compile time — 2026-06-16
- [#38924](https://github.com/github/gh-aw/issues/38924) Regression: `Setup Scripts` step in `activation` job jumped ~1s → ~1m39s (npm install of @actions/artifact when AI-credits guardrail enabled) — 2026-06-12
- [#38905](https://github.com/github/gh-aw/issues/38905) Feature request: propagate W3C TRACEPARENT/TRACESTATE into the agent engine (Claude Code) so engine spans join the workflow trace — 2026-06-13
- [#38901](https://github.com/github/gh-aw/issues/38901) MCP gateway (gh-aw-mcpg) spans export only to the primary OTLP endpoint, not the full GH_AW_OTLP_ENDPOINTS fan-out set — non-primary backends get incomplete traces — 2026-06-13
- [#38897](https://github.com/github/gh-aw/issues/38897) OTLP attribute gh-aw.cli.version (and scope/service.version) carries the engine version, not the gh-aw CLI version — 2026-06-13
- [#38893](https://github.com/github/gh-aw/issues/38893) MCP gateway (gh-aw-mcpg) emits spans with an empty OTel Resource (no service.name) — resource detection fails on semconv schema-URL conflict, breaking trace stitching — 2026-06-24
- [#38890](https://github.com/github/gh-aw/issues/38890) Clarify the purpose and expected contents of the agent/otel.jsonl local mirror artifact (observed 1 span, full run produced 12) — 2026-06-18
- [#37724](https://github.com/github/gh-aw/issues/37724) bug: environment variables in `sandbox.agent.mounts` are not expanded at runtime — 2026-08-02
- [#37722](https://github.com/github/gh-aw/issues/37722) feat(shared-workflows): support `sandbox` field in shared workflow partials with merge semantics — 2026-07-10
- [#37705](https://github.com/github/gh-aw/issues/37705) compiler: env var values containing `: ` are not quoted in compiled YAML, producing invalid output — 2026-06-08
- [#36678](https://github.com/github/gh-aw/issues/36678) Prompt content from imports with `steps:` appears after prompt-only imports, breaking declared import order — 2026-06-04
- [#34772](https://github.com/github/gh-aw/issues/34772) push_to_pull_request_branch + safe_outputs mutual incompatibility: merge commits rejected, making rebase requests unserviceable — 2026-05-26
- [#34256](https://github.com/github/gh-aw/issues/34256) Add support for `opus` and `opusplan` model aliases in the `claude` engine — 2026-05-23
- [#34250](https://github.com/github/gh-aw/issues/34250) api-proxy healthcheck race: /v1/models returns 503 before upstream LLM connection is ready — 2026-05-23
- [#34166](https://github.com/github/gh-aw/issues/34166) safeoutputs generate_git_patch: Strategy 3 picks the alphabetically-first remote ref as the base, producing huge patches in side-repo-ops setups — 2026-05-23
- [#34134](https://github.com/github/gh-aw/issues/34134) safe_outputs job fails with cryptic git exit-1 when agent outputs base_branch == branch — 2026-05-23
- [#32022](https://github.com/github/gh-aw/issues/32022) feat: support glob patterns in `allowed` for `add-labels` safe-outputs — 2026-05-14
- [#31831](https://github.com/github/gh-aw/issues/31831) dispatch-workflow validation fails for workflows in target repo (Side Repo Ops pattern) — 2026-05-13
- [#31086](https://github.com/github/gh-aw/issues/31086) SideRepoOps: creating a PR against a non-default branch generates E003 without a custom DEFAULT_BRANCH override — 2026-05-16
- [#31073](https://github.com/github/gh-aw/issues/31073) bug: detection job silently passes when Claude Code CLI exits with code 1; 429 rate-limit not classified as rate-limit error — 2026-05-08
- [#30872](https://github.com/github/gh-aw/issues/30872) add_comment.cjs: invocation.workflowRepo resolved but discarded when building footer run URL — 2026-05-07
- [#30705](https://github.com/github/gh-aw/issues/30705) gh aw v0.71.1 compiles workflows referencing non-existent gh-aw-firewall v0.25.28, causing 404 on AWF binary install — 2026-05-07
- [#27935](https://github.com/github/gh-aw/issues/27935) bug: push-to-pull-request-branch tracking comment links to wrong commit SHA — 2026-04-23
- [#27898](https://github.com/github/gh-aw/issues/27898) feat: support 'administration' permission scope in workflow frontmatter — 2026-04-25
- [#27881](https://github.com/github/gh-aw/issues/27881) gh run download fails on macOS when artifact contains both MEMORY.md and memory.md — 2026-04-23
- [#27773](https://github.com/github/gh-aw/issues/27773) add_comment: reply to pull_request_review_comment in the review thread, not at PR level — 2026-04-22
- [#27757](https://github.com/github/gh-aw/issues/27757) push_to_pull_request_branch does not support multi-repo (side-repo) checkout pattern — 2026-04-23
- [#26922](https://github.com/github/gh-aw/issues/26922) Refactor *.cjs scripts to support SideRepoOps pattern natively — 2026-04-18
- [#26569](https://github.com/github/gh-aw/issues/26569) agent: "Redact secrets in logs" step emits 3 warnings — EACCES permission denied on MCP log files — 2026-04-18
- [#26468](https://github.com/github/gh-aw/issues/26468) default value in `${{ github.aw.import-inputs.* }}` expressions is not being resolved in shared imports — 2026-04-15
- [#26358](https://github.com/github/gh-aw/issues/26358) Support auto-generation of agentics-maintenance.yml for target repository in SideRepoOps pattern — 2026-04-15
- [#26346](https://github.com/github/gh-aw/issues/26346) audit-workflows: gh aw logs MCP tool fails with 'unable to find git executable in PATH' — 2026-04-15
- [#26345](https://github.com/github/gh-aw/issues/26345) audit-workflows: agent incorrectly classifies all workflows as Copilot-engine due to false positive string matching — 2026-04-15
- [#26280](https://github.com/github/gh-aw/issues/26280) bug: tools.github: false does not override tools.github.* from a shared import — 2026-04-15
- [#26279](https://github.com/github/gh-aw/issues/26279) feat: support checkout field in importable shared workflows — 2026-04-14
- [#26120](https://github.com/github/gh-aw/issues/26120) docs: add working-directory navigation example to side-repo-ops pattern — 2026-04-14
- [#26101](https://github.com/github/gh-aw/issues/26101) Docs: add top-level github-app to Allowed Import Fields in imports reference — 2026-04-14
- [#26085](https://github.com/github/gh-aw/issues/26085) Support env field in shared imports — 2026-04-14
- [#26080](https://github.com/github/gh-aw/issues/26080) engine.max-turns is silently dropped when engine config is sourced from a shared import — 2026-04-14
- [#26067](https://github.com/github/gh-aw/issues/26067) Remove Docker dependency from `gh aw compile --validate` — 2026-04-13
- [#25959](https://github.com/github/gh-aw/issues/25959) bug: push_repo_memory job runs when workflow is triggered by a bot comment (pre_activation skipped) — 2026-04-13
- [#25946](https://github.com/github/gh-aw/issues/25946) bug: GOROOT not propagated into agent container despite --env-all and spec §8.5 — 2026-04-16
- [#25833](https://github.com/github/gh-aw/issues/25833) safeoutputs create_pull_request fails with ENOBUFS on large diffs (spawnSync buffer overflow) — 2026-04-11
- [#25363](https://github.com/github/gh-aw/issues/25363) Docs: No guidance on using slash commands in SideRepoOps pattern — 2026-04-08
- [#25362](https://github.com/github/gh-aw/issues/25362) gh aw list: 'Compiled: No' false positive after git checkout due to mtime comparison — 2026-04-08
- [#25125](https://github.com/github/gh-aw/issues/25125) feat: allow ${{ github.aw.import-inputs.* }} expressions in frontmatter imports section — 2026-04-08
- [#24897](https://github.com/github/gh-aw/issues/24897) Cross-repo checkout fails: GitHub Actions suppresses checkout_app_token_0 job output as secret — 2026-04-06
- [#24573](https://github.com/github/gh-aw/issues/24573) Bug: duplicate 'Generate GitHub App token' step in activation job when checkout + tools.github used with top-level github-app — 2026-04-05
- [#23914](https://github.com/github/gh-aw/issues/23914) add_labels.cjs only fetches first page of labels (pagination bug) — 2026-04-01

### @strawgate (48 issues)
- [#51723](https://github.com/github/gh-aw/issues/51723) Skip ripgrep apt install when rg is already available on custom runners — 2026-08-11
- [#51513](https://github.com/github/gh-aw/issues/51513) upload-asset: concurrent runs race on the shared assets branch (single non-retried push) — 2026-08-11
- [#51373](https://github.com/github/gh-aw/issues/51373) Copilot engine: spawn /usr/local/bin/copilot ENOENT on tool-cache hit (installer skips wrapper when GITHUB_PATH is set) — 2026-08-11
- [#47365](https://github.com/github/gh-aw/issues/47365) models.providers custom pricing never reaches the api-proxy; custom/BYOK models still 400 with unknown_model_ai_credits — 2026-07-26
- [#43307](https://github.com/github/gh-aw/issues/43307) gh-aw-firewall images emitted tag-only in v0.82.2 lock files (regression of #38561) — 2026-07-04
- [#33597](https://github.com/github/gh-aw/issues/33597) Add `create-check-run` safe output for multi-agent PR analysis — 2026-05-22
- [#24422](https://github.com/github/gh-aw/issues/24422) Remote workflow call still broken — 2026-04-04
- [#24199](https://github.com/github/gh-aw/issues/24199) Remote workflow_call appears broken — 2026-04-03
- [#23935](https://github.com/github/gh-aw/issues/23935) Integrity check fails for cross-repo workflow_call: GITHUB_WORKFLOW_REF points to caller, not callee — 2026-04-03
- [#23768](https://github.com/github/gh-aw/issues/23768) Compiled <safe-output-tools> prompt inlines ${{ }} expressions, re-triggering expression-size limit — 2026-04-01
- [#21157](https://github.com/github/gh-aw/issues/21157) Safe outputs tools.json block triggers expression-size limit when target uses ${{ }} — 2026-03-25
- [#21144](https://github.com/github/gh-aw/issues/21144) AWF agent PATH misses GITHUB_PATH additions — 2026-03-31
- [#21135](https://github.com/github/gh-aw/issues/21135) sandbox.mcp.payloadSizeThreshold is ignored during frontmatter extraction — 2026-03-16
- [#21028](https://github.com/github/gh-aw/issues/21028) Feature: support explicit custom key for close-older matching — 2026-03-15
- [#20910](https://github.com/github/gh-aw/issues/20910) workflow_call safe_outputs can download unprefixed agent artifact name — 2026-03-15
- [#20259](https://github.com/github/gh-aw/issues/20259) safe-outputs: create_pull_request_review_comment does not treat pull_request_target as PR context — 2026-03-09
- [#20168](https://github.com/github/gh-aw/issues/20168) safe-outputs: target="triggering" rejects pull_request_target PR context — 2026-03-09
- [#20125](https://github.com/github/gh-aw/issues/20125) safe_outputs: created_issue_* outputs missing because emitter is never called — 2026-03-08
- [#20033](https://github.com/github/gh-aw/issues/20033) Agent sandbox git identity missing: first commit fails, then agent self-configures — 2026-03-08
- [#19982](https://github.com/github/gh-aw/issues/19982) safe-outputs: preserve merge/rebase commit history in code-push flow — 2026-03-27
- [#19972](https://github.com/github/gh-aw/issues/19972) Support sticky comments — 2026-04-23
- [#19172](https://github.com/github/gh-aw/issues/19172) close-older-issues closes issues from different calling workflows — 2026-03-02
- [#18945](https://github.com/github/gh-aw/issues/18945) submit_pull_request_review: REQUEST_CHANGES/APPROVE fails on own PR despite override check — 2026-03-01
- [#18900](https://github.com/github/gh-aw/issues/18900) Replace format-patch/git-am pipeline with tree diff + GraphQL commit API — 2026-03-18
- [#18744](https://github.com/github/gh-aw/issues/18744) feat: add target config to resolve-pull-request-review-thread — 2026-02-28
- [#18565](https://github.com/github/gh-aw/issues/18565) Commits via `git` are unverified; switch to GraphQL for commits — 2026-03-18
- [#18563](https://github.com/github/gh-aw/issues/18563) Check-out from Fork does not work with workflow_call — 2026-02-27
- [#18547](https://github.com/github/gh-aw/issues/18547) safe_outputs checkout fails for pull_request_review events — 2026-02-26
- [#18545](https://github.com/github/gh-aw/issues/18545) bug: duplicate env vars when import and main workflow reference the same repository variable — 2026-02-26
- [#18501](https://github.com/github/gh-aw/issues/18501) create_pull_request fails with large commits — 2026-02-28
- [#18362](https://github.com/github/gh-aw/issues/18362) Safe Output custom token source — 2026-02-28
- [#18226](https://github.com/github/gh-aw/issues/18226) fix: imported safe-output fragments override explicit threat-detection: false — 2026-02-25
- [#17839](https://github.com/github/gh-aw/issues/17839) Retry downloads automatically — 2026-02-23
- [#17828](https://github.com/github/gh-aw/issues/17828) Feature request: add flag to disable activation/fallback comments — 2026-02-23
- [#17522](https://github.com/github/gh-aw/issues/17522) update-pull-request should honor footer: false — 2026-02-21
- [#17521](https://github.com/github/gh-aw/issues/17521) Add safe-output fail-fast mode for code push operations — 2026-02-21
- [#17352](https://github.com/github/gh-aw/issues/17352) Consider verifying paths in pushes and create PRs — 2026-06-24
- [#16896](https://github.com/github/gh-aw/issues/16896) Customize Checkout Depth — 2026-02-26
- [#16673](https://github.com/github/gh-aw/issues/16673) add-comment doesn't actually require `pull_requests: write` — 2026-02-19
- [#16664](https://github.com/github/gh-aw/issues/16664) Support repository-local `mcp.json` — 2026-03-01
- [#16511](https://github.com/github/gh-aw/issues/16511) Add `inline-prompt` option to compile workflows without runtime-import macros — 2026-02-21
- [#16370](https://github.com/github/gh-aw/issues/16370) Nested remote imports resolve against hardcoded .github/workflows/ instead of parent workflowspec base path — 2026-02-18
- [#16036](https://github.com/github/gh-aw/issues/16036) Add fuzzy scheduling for running on weekdays — 2026-02-16
- [#15982](https://github.com/github/gh-aw/issues/15982) Nested local path imports in remote workflows should resolve — 2026-02-15
- [#15976](https://github.com/github/gh-aw/issues/15976) add-comment tool enforces rules during safe-outputs instead of during call — 2026-02-16
- [#15836](https://github.com/github/gh-aw/issues/15836) Create a comment with a link to create a pull request — 2026-03-13
- [#15583](https://github.com/github/gh-aw/issues/15583) Consider dedicated setting for PR Review Footer w/o Body — 2026-02-14
- [#15576](https://github.com/github/gh-aw/issues/15576) Add safe outputs for replying to and resolving pull request review comments — 2026-02-14

### @dsyme (39 issues)
- [#56145](https://github.com/github/gh-aw/issues/56145) MCP gateway health timeout races backend startup timeout at 120 seconds — 2026-08-27
- [#56050](https://github.com/github/gh-aw/issues/56050) add-labels doesn't create labels if missing and there's no option to do this. — 2026-08-26
- [#55468](https://github.com/github/gh-aw/issues/55468) Proposal: support top-level `doclink` workflow frontmatter — 2026-08-24
- [#55462](https://github.com/github/gh-aw/issues/55462) Proposal: add `gh aw edit` for schema-aware workflow configuration changes — 2026-08-24
- [#52018](https://github.com/github/gh-aw/issues/52018) repo-memory and cache-memory: add a custom validation extension point before accepting updates — 2026-08-13
- [#51289](https://github.com/github/gh-aw/issues/51289) Increase the post-result harness watchdog default from 20 seconds to 2 minutes — 2026-08-08
- [#48918](https://github.com/github/gh-aw/issues/48918) slash_command workflow activation trigger on issue opened leads to confusing warning — 2026-07-30
- [#36244](https://github.com/github/gh-aw/issues/36244) When working with private repos, better prompting is needed to explain that the coding agent runs without git credentials — 2026-06-01
- [#23936](https://github.com/github/gh-aw/issues/23936) Invalide temporary ID should probably not fail PR creation — 2026-04-02
- [#22340](https://github.com/github/gh-aw/issues/22340) Feedback: default footers a bit large — 2026-03-23
- [#20953](https://github.com/github/gh-aw/issues/20953) Warning about `⚠ push-to-pull-request-branch: target: "*" requires that all PR branches are fetched at checkout.` should not be shown in public repos — 2026-03-14
- [#20952](https://github.com/github/gh-aw/issues/20952) Build/test failures on main — 2026-03-14
- [#20950](https://github.com/github/gh-aw/issues/20950) Redaction still too strong — 2026-03-16
- [#20787](https://github.com/github/gh-aw/issues/20787) E2E failures — 2026-03-18
- [#20578](https://github.com/github/gh-aw/issues/20578) Add warnings about push-to-pull-request-branch — 2026-03-11
- [#20420](https://github.com/github/gh-aw/issues/20420) Falied create_pull_request or push_to_pull_request_branch due to merge conflict should create better fallback issue — 2026-03-11
- [#20243](https://github.com/github/gh-aw/issues/20243) Improve the activation summary — 2026-03-16
- [#20241](https://github.com/github/gh-aw/issues/20241) Staged mode support needs better docs — 2026-03-09
- [#20108](https://github.com/github/gh-aw/issues/20108) Error: Unhandled error: Error: Cannot find module '/opt/gh-aw/actions/campaign_discovery.cjs' — 2026-03-08
- [#20103](https://github.com/github/gh-aw/issues/20103) Change to protected file not correctly using a fallback issue — 2026-03-08
- [#19976](https://github.com/github/gh-aw/issues/19976) repo-memory fails when memory exceeds allowed size — 2026-03-07
- [#19708](https://github.com/github/gh-aw/issues/19708) gh aw add-wizard for scheduled workflow should offer choice of frequencies — 2026-03-07
- [#19468](https://github.com/github/gh-aw/issues/19468) Allowed expressions should allow simple defaults — 2026-03-04
- [#19465](https://github.com/github/gh-aw/issues/19465) "GitHub Actions is not permitted to create or approve pull requests." — 2026-03-03
- [#19219](https://github.com/github/gh-aw/issues/19219) Cross-repo push-to-pull-request-branch doesn't have access to correct repo contents — 2026-03-03
- [#19120](https://github.com/github/gh-aw/issues/19120) github.event_name should be an allowed expression — 2026-03-01
- [#19104](https://github.com/github/gh-aw/issues/19104) Continue to work to remove the dead code — 2026-03-06
- [#19067](https://github.com/github/gh-aw/issues/19067) Duplicate HANDLER_MAP in JS code - safe_output_unified_handler_manager.cjs is dead code — 2026-03-01
- [#18854](https://github.com/github/gh-aw/issues/18854) Main failing — 2026-02-28
- [#18831](https://github.com/github/gh-aw/issues/18831) Automatically do fault investigation analysis if a fault happens — 2026-03-25
- [#18574](https://github.com/github/gh-aw/issues/18574) In private repos, events triggered in comments PRs are not able to access the PR branch — 2026-02-26
- [#18535](https://github.com/github/gh-aw/issues/18535) Instructions for issue created when pull request creation failed should be better — 2026-02-26
- [#18485](https://github.com/github/gh-aw/issues/18485) gh aw add-wizard: If the workflow has an engine declaration, and the user chooses a different engine, the a bad workflow is created — 2026-02-26
- [#18483](https://github.com/github/gh-aw/issues/18483) gh add-wizard: Failed to commit files in a repo — 2026-02-26
- [#18482](https://github.com/github/gh-aw/issues/18482) `gh add-wizard` - if the user doesn't have write access, don't ask them to configure secrets — 2026-02-26
- [#18481](https://github.com/github/gh-aw/issues/18481) Using gh-aw in forks of repositories — 2026-02-27
- [#18211](https://github.com/github/gh-aw/issues/18211) Add some notion of embedded resource/file that gets installed with a workflow — 2026-03-15
- [#18018](https://github.com/github/gh-aw/issues/18018) Lots of failures on push-to-pull-request-branch — 2026-02-24
- [#16145](https://github.com/github/gh-aw/issues/16145) Add Mistral Vibe as coding agent — 2026-02-26

### @samuelkahessay (30 issues)
- [#33016](https://github.com/github/gh-aw/issues/33016) Generated locks emit secret-shaped dummy COPILOT_API_KEY value — 2026-05-18
- [#33015](https://github.com/github/gh-aw/issues/33015) tools.github.allowed-repos cannot express current repository for generated workflows — 2026-05-18
- [#24756](https://github.com/github/gh-aw/issues/24756) gh-aw treats a comment-based review verdict as successful even when the agent only reported tool failures — 2026-04-06
- [#24755](https://github.com/github/gh-aw/issues/24755) bot-gated PR review runs can disappear with no review check or surfaced skip reason — 2026-04-06
- [#24754](https://github.com/github/gh-aw/issues/24754) gh-aw MCP server exposes 8 CLI tools but not `checks`, forcing review workflows to shell out to `gh aw checks` — 2026-04-05
- [#22380](https://github.com/github/gh-aw/issues/22380) conclusion job reports missing agent_output.json instead of the actual engine failure — 2026-03-24
- [#22364](https://github.com/github/gh-aw/issues/22364) safe-outputs prompt says "exactly one" even when config allows multiple calls — 2026-03-24
- [#22161](https://github.com/github/gh-aw/issues/22161) docs(engines): model field example/comment mismatch — 2026-03-25
- [#22138](https://github.com/github/gh-aw/issues/22138) Release community attribution silently misses valid fixes when resolution flows through follow-up issues or PR body omits source-issue reference — 2026-03-21
- [#21975](https://github.com/github/gh-aw/issues/21975) Warn when GitHub App-authored safe-outputs can self-cancel comment-triggered workflows via shared concurrency — 2026-03-25
- [#21955](https://github.com/github/gh-aw/issues/21955) GitHub App auth exempts public repos from automatic min-integrity: approved protection even though repo scoping does not address same-repo untrusted content — 2026-03-20
- [#21784](https://github.com/github/gh-aw/issues/21784) Targeted dispatch can drift into scheduled backlog triage when bound issues are integrity-filtered on public repos — 2026-04-30
- [#21501](https://github.com/github/gh-aw/issues/21501) workflow_dispatch targeted issue binding ignored — agent never reads bound issue, emits noop, workflow succeeds — 2026-03-18
- [#21304](https://github.com/github/gh-aw/issues/21304) Built safe-outputs prompt says to use safeoutputs for all GitHub operations, but GitHub MCP read tools are mounted separately — 2026-03-17
- [#20035](https://github.com/github/gh-aw/issues/20035) safe-outputs: handler failures (success: false) computed in failureCount but never escalated to core.setFailed() — 2026-03-08
- [#20031](https://github.com/github/gh-aw/issues/20031) `dispatch-workflow` validation is compile-order dependent and can require a second pass for same-batch targets — 2026-03-08
- [#20030](https://github.com/github/gh-aw/issues/20030) `on.bots` matching is exact-string only and fails for `<slug>` vs `<slug>[bot]` GitHub App identities — 2026-03-08
- [#19605](https://github.com/github/gh-aw/issues/19605) `handle_create_pr_error`: unhandled exceptions on API calls crash conclusion job — 2026-03-05
- [#19476](https://github.com/github/gh-aw/issues/19476) push_repo_memory.cjs has no retry/backoff, fails on concurrent pushes — 2026-03-04
- [#19475](https://github.com/github/gh-aw/issues/19475) get_current_branch.cjs leaks stderr when not in a git repository — 2026-03-04
- [#19474](https://github.com/github/gh-aw/issues/19474) Unconditional agent-output artifact download causes ENOENT noise on pre-agent failures — 2026-03-04
- [#19473](https://github.com/github/gh-aw/issues/19473) Copilot engine fallback model path uses --model CLI flag instead of COPILOT_MODEL env var — 2026-03-04
- [#19158](https://github.com/github/gh-aw/issues/19158) `gh aw checks --json` collapses optional third-party failures into top-level state — 2026-03-02
- [#19024](https://github.com/github/gh-aw/issues/19024) Malformed #aw_* references in body text pass through without validation — 2026-03-01
- [#19023](https://github.com/github/gh-aw/issues/19023) Mixed-trigger workflows collapse workflow_dispatch runs into degenerate concurrency group — 2026-03-01
- [#19020](https://github.com/github/gh-aw/issues/19020) Auto-merge gating has no way to ignore non-required third-party deployment statuses — 2026-03-02
- [#19018](https://github.com/github/gh-aw/issues/19018) EACCES on /tmp/gh-aw/mcp-logs — no ownership repair between workflow runs — 2026-03-01
- [#19017](https://github.com/github/gh-aw/issues/19017) Permanently deferred safe-output items do not fail the workflow — 2026-03-09
- [#18992](https://github.com/github/gh-aw/issues/18992) Safe-output sanitizer strips HTML comments — no structured metadata channel for downstream workflows — 2026-07-28
- [#18991](https://github.com/github/gh-aw/issues/18991) create_pull_request / push_to_pull_request_branch: patch applied against latest base, not the SHA it was generated from — 2026-05-26

### @jaroslawgajewski (29 issues)
- [#60054](https://github.com/github/gh-aw/issues/60054) grok-4.5/grok-4.6 wire_api miscategorized as "completions" — 400 not accessible via /chat/completions — 2026-09-11
- [#58577](https://github.com/github/gh-aw/issues/58577) MCP Gateway is unreachable from the agent sandbox: native lock output sets MCP_GATEWAY_DOMAIN=host.docker.internal but still runs the gateway container with --network bridge -p 127.0.0.1:<port>:<port> — 2026-09-04
- [#45452](https://github.com/github/gh-aw/issues/45452) Compiler emits network.isolation + topologyAttach that conflicts with auto-enabled --enable-host-access when "localhost" is allowlisted — 2026-08-20
- [#42749](https://github.com/github/gh-aw/issues/42749) Compiler warns secret in engine.env "will be leaked" even when it's correctly auto-excluded from the sandbox — 2026-07-04
- [#41172](https://github.com/github/gh-aw/issues/41172) fix(footer): footer shows "for issue #N" when triggered by PR — should say "for PR #N" — 2026-06-24
- [#38575](https://github.com/github/gh-aw/issues/38575) `400 bad request: Authorization header is badly formatted` - GHE — 2026-06-23
- [#38341](https://github.com/github/gh-aw/issues/38341) `queue: max` in Concurrency Blocks — 2026-06-24
- [#34917](https://github.com/github/gh-aw/issues/34917) [bug] mask_otlp_headers.sh should ignore short ::add-mask:: values on GHES to prevent over-masking logs — 2026-05-26
- [#33644](https://github.com/github/gh-aw/issues/33644) Mark agent spans as Langfuse "generation" observations and (opt-in) emit prompt/completion content — 2026-05-23
- [#33640](https://github.com/github/gh-aw/issues/33640) Emit langfuse.session.id and langfuse.user.id (with session.id/user.id aliases) so Langfuse populates Sessions and Users views — 2026-05-23
- [#31678](https://github.com/github/gh-aw/issues/31678) Workflow-Specific OTEL Service Names — 2026-05-16
- [#31658](https://github.com/github/gh-aw/issues/31658) Compiled lock files use `persist-credentials: false` on checkout steps — fails on repos with submodules — 2026-05-17
- [#25593](https://github.com/github/gh-aw/issues/25593) bug: Copilot CLI 1.0.21 added a startup model validation step: when `COPILOT_MODEL` is set — 2026-04-16
- [#24373](https://github.com/github/gh-aw/issues/24373) feat: OTLP trace export from agent runtime — 2026-04-04
- [#24372](https://github.com/github/gh-aw/issues/24372) feat(mcp): Add per-tool-call metrics to `logs` response — 2026-04-03
- [#24371](https://github.com/github/gh-aw/issues/24371) feat(mcp): Include classification label in `logs` tool response — 2026-04-03
- [#24259](https://github.com/github/gh-aw/issues/24259) Suspected regression in v0.65.6: `Install GitHub Copilot CLI` no longer emits `GH_HOST: github.com` — 2026-04-03
- [#24036](https://github.com/github/gh-aw/issues/24036) Lock file integrity check should resolve the lock file from the reusable workflow source repository — 2026-04-02
- [#23779](https://github.com/github/gh-aw/issues/23779) "Check workflow file timestamps" step fails with ERR_CONFIG when workflow runs cross-repo via org rulesets — 2026-04-01
- [#23558](https://github.com/github/gh-aw/issues/23558) push_repo_memory fails with sparse-checkout error on first run when creating orphan branch — 2026-03-30
- [#22647](https://github.com/github/gh-aw/issues/22647) Usage of models that consumes 0.33% of premium requests is counted as 1 premium request — 2026-03-25
- [#21816](https://github.com/github/gh-aw/issues/21816) slash_command activation fails for bot comments that append metadata after a newline — 2026-03-20
- [#20813](https://github.com/github/gh-aw/issues/20813) Workflow-level `GH_HOST` leaks into Copilot CLI install step — 2026-03-15
- [#20811](https://github.com/github/gh-aw/issues/20811) Compiler does not emit `GITHUB_HOST` in MCP server env for GHES targets — 2026-03-14
- [#19732](https://github.com/github/gh-aw/issues/19732) GitHub App token is repo scoped — 2026-03-09
- [#18356](https://github.com/github/gh-aw/issues/18356) workflows run errors if used as required in repository ruleset — 2026-03-01
- [#16467](https://github.com/github/gh-aw/issues/16467) AWF chroot: COPILOT_GITHUB_TOKEN not passed to Copilot CLI despite --env-all — 2026-02-18
- [#16314](https://github.com/github/gh-aw/issues/16314) The workflow compiler always adds discussions permission into generated jobs — 2026-02-17
- [#16150](https://github.com/github/gh-aw/issues/16150) `push_repo_memory.cjs` script has hardocoded github.com reference — 2026-02-16

### @theletterf (25 issues)
- [#54296](https://github.com/github/gh-aw/issues/54296) Codex harness retries deterministic 400 invalid_request_error as "partial execution" — 2026-08-20
- [#54048](https://github.com/github/gh-aw/issues/54048) Secret validation accepts the literal string "null", deferring failure to an opaque upstream 401 — 2026-08-21
- [#54047](https://github.com/github/gh-aw/issues/54047) No supported way to set a per-phase model when splitting engines between agent and threat detection — 2026-08-21
- [#54046](https://github.com/github/gh-aw/issues/54046) Threat-detection model usage is invisible to token-usage artifacts and AI-credits accounting — 2026-08-21
- [#54045](https://github.com/github/gh-aw/issues/54045) Threat detection loops and retries for ~20 minutes when its file cleanup command fails in the sandbox — 2026-08-21
- [#52269](https://github.com/github/gh-aw/issues/52269) Footer 'related runs' link leaks as raw markdown due to unencoded double-quote in search URL — 2026-08-20
- [#51782](https://github.com/github/gh-aw/issues/51782) False-positive prompt-injection detection: detection LLM flags its own <system> block as a threat in the agent output — 2026-08-10
- [#39793](https://github.com/github/gh-aw/issues/39793) Safe-output sanitizer rewrites custom-protocol links inside suggestion blocks — 2026-06-22
- [#39369](https://github.com/github/gh-aw/issues/39369) Expose explicit skill invocation visibility for APM-restored skills — 2026-08-03
- [#36423](https://github.com/github/gh-aw/issues/36423) Clarify Copilot provider 401 errors for agentic workflows — 2026-06-02
- [#34981](https://github.com/github/gh-aw/issues/34981) feat: Reconcile per-run token usage against GitHub billing API for ground-truth cost attribution
 — 2026-06-01
- [#33963](https://github.com/github/gh-aw/issues/33963) Spurious 'permission none does not meet requirements' warning when bots: allowlist actor triggers workflow — 2026-05-22
- [#32846](https://github.com/github/gh-aw/issues/32846) Compiler omits pull-requests: read from activation job despite Vale pre-step using gh pr diff — 2026-05-17
- [#30964](https://github.com/github/gh-aw/issues/30964) submit-pull-request-review fails on issue_comment trigger when no inline comments are buffered — 2026-05-08
- [#30365](https://github.com/github/gh-aw/issues/30365) APM cache key collides across reusable workflows when called from a downstream repo — 2026-05-16
- [#30338](https://github.com/github/gh-aw/issues/30338) Activation/agent artifact-name collision when multiple reusable gh-aw workflows are dispatched in parallel from one orchestrator — 2026-08-11
- [#30327](https://github.com/github/gh-aw/issues/30327) Confused-deputy check denies legitimate bot-posted-menu / user-checks-box pattern on issue_comment(edited) — 2026-05-05
- [#28898](https://github.com/github/gh-aw/issues/28898) Flaky awf-api-proxy unhealthy failure in downstream Copilot workflow — 2026-04-29
- [#28895](https://github.com/github/gh-aw/issues/28895) PR labels can be applied too late for opened-event required-label checks — 2026-04-28
- [#28691](https://github.com/github/gh-aw/issues/28691) Safe-output sanitizer escapes template delimiters inside GitHub suggestion blocks — 2026-04-27
- [#28672](https://github.com/github/gh-aw/issues/28672) shared/apm.md checkout step fails in private caller repos with metadata-only token — 2026-04-27
- [#28221](https://github.com/github/gh-aw/issues/28221) PR-context workflows still lose APM-restored skills after v0.71.0 — 2026-04-24
- [#27566](https://github.com/github/gh-aw/issues/27566) PR-context base-branch restore overwrites APM-restored .github/skills before Copilot starts — 2026-04-23
- [#25494](https://github.com/github/gh-aw/issues/25494) Copilot CLI exits with code 1 silently when compiled with v0.67.3 (pre-release) — 2026-04-11
- [#18465](https://github.com/github/gh-aw/issues/18465) safe_output_handler_manager ignores allowed-domains, redacts URLs from allowlisted domains — 2026-02-26

### @bryanchen-d (24 issues)
- [#59785](https://github.com/github/gh-aw/issues/59785) Recompiling with v0.87.10/v0.88.2 drops contents: read from safe_outputs/conclusion jobs that use setup-steps + local composite checkout — 2026-09-11
- [#50740](https://github.com/github/gh-aw/issues/50740) push_to_pull_request_branch cannot apply HEAD-only filtered bundles — 2026-08-11
- [#50670](https://github.com/github/gh-aw/issues/50670) Filtered bundle generation runs checkout hooks and misreports valid branches as missing — 2026-08-06
- [#50362](https://github.com/github/gh-aw/issues/50362) v0.84.4: checkout@v7 includeIf credential still causes duplicate Authorization headers — 2026-08-04
- [#48952](https://github.com/github/gh-aw/issues/48952) v0.83.5: fork create_pull_request still sends duplicate Authorization headers — 2026-07-30
- [#48414](https://github.com/github/gh-aw/issues/48414) Fork-backed create_pull_request fails with duplicate Authorization HTTP 400 — 2026-07-28
- [#47157](https://github.com/github/gh-aw/issues/47157) current checkout: post-agent git credentials assume workspace root — 2026-08-01
- [#47147](https://github.com/github/gh-aw/issues/47147) trial: remote install omits runtime-import dependencies — 2026-07-29
- [#47146](https://github.com/github/gh-aw/issues/47146) trial: logical-repo rewrite duplicates existing checkout with mapping — 2026-07-29
- [#45836](https://github.com/github/gh-aw/issues/45836) Support fork-backed pull requests in safe outputs — 2026-07-16
- [#35284](https://github.com/github/gh-aw/issues/35284) Feature request: post-agent-steps section that runs after the safe_outputs job — 2026-05-28
- [#35283](https://github.com/github/gh-aw/issues/35283) add-reviewer safe-output: ignores target-repo + does not use GraphQL botIds for Copilot bot — 2026-05-28
- [#35075](https://github.com/github/gh-aw/issues/35075) Intermittent `400 The requested model is not supported` for `claude-opus-4.6` — model catalogue varies between runs (30 vs 39 models) — 2026-05-29
- [#34109](https://github.com/github/gh-aw/issues/34109) Add a sync-with-base / rebase primitive for merge-conflict-resolution workflows — 2026-05-25
- [#34108](https://github.com/github/gh-aw/issues/34108) push_to_pull_request_branch: patch base should be the PR's current head SHA, not the target repo's base branch — 2026-05-23
- [#30866](https://github.com/github/gh-aw/issues/30866) AWF JSON-config printf emits unescaped `$schema`, bash expands to empty key, AWF rejects with `config. is not supported` — 2026-05-07
- [#30704](https://github.com/github/gh-aw/issues/30704) feat: lightweight `gh aw lint` — actionlint-only over existing .lock.yml files (no recompile, no zizmor/poutine) — 2026-05-07
- [#30695](https://github.com/github/gh-aw/issues/30695) Compiler JSON-encodes `&&` to `\u0026\u0026` inside `${{ }}` expressions in AWF config printf, breaking workflow parse — 2026-05-07
- [#30472](https://github.com/github/gh-aw/issues/30472) compiler: buildSharedPRCheckoutSteps ignores push-to-pull-request-branch.target-repo (and update-pull-request.target-repo) when create-pull-request is not configured — 2026-05-06
- [#28774](https://github.com/github/gh-aw/issues/28774) copilot-driver: --continue retry fails with 'No authentication information found' after mid-stream server error, no recovery path — 2026-04-30
- [#26696](https://github.com/github/gh-aw/issues/26696) MCP Gateway: port 80 health check fails with no retry on transient container startup delay — 2026-04-16
- [#26487](https://github.com/github/gh-aw/issues/26487) markdown.md 4-backtick rule is over-applied to standalone code blocks (e.g. mermaid) — 2026-04-15
- [#25719](https://github.com/github/gh-aw/issues/25719) bug: compiler single-quotes `--allow-domains` breaking `${{ }}` GA expressions, causing HTTP 422 on workflow dispatch — 2026-04-11
- [#23265](https://github.com/github/gh-aw/issues/23265) Agent fails with "Failed to get response from the AI model; retried 5 times" after noop safe-output — 2026-03-28

### @bbonafed (23 issues)
- [#29174](https://github.com/github/gh-aw/issues/29174) Feature: allow expression inputs for safe-output list constraints — 2026-04-30
- [#29173](https://github.com/github/gh-aw/issues/29173) Feature: parameterize safe-output PR policy fields in workflow_call workflows — 2026-04-30
- [#29172](https://github.com/github/gh-aw/issues/29172) Feature: parameterize safe-output boolean controls for reusable workflows — 2026-04-30
- [#29171](https://github.com/github/gh-aw/issues/29171) Feature: allow safe-outputs.threat-detection to be controlled by workflow_call inputs — 2026-04-30
- [#27670](https://github.com/github/gh-aw/issues/27670) on.github-app credentials cannot be sourced from a custom job's outputs (jobs.{pre_activation,activation}.pre-steps splicing/needs bugs + missing on.needs API) — 2026-04-23
- [#27472](https://github.com/github/gh-aw/issues/27472) Allow extending safe_outputs.needs from frontmatter for custom credential-supply jobs — 2026-04-21
- [#26719](https://github.com/github/gh-aw/issues/26719) pre-steps outputs unavailable to safe_outputs/conclusion/activation jobs that mint GitHub App tokens — 2026-04-19
- [#26045](https://github.com/github/gh-aw/issues/26045) bug: sandbox agent fails with `Argument list too long` (E2BIG) when prompt + env exceed ARG_MAX — 2026-04-16
- [#26043](https://github.com/github/gh-aw/issues/26043) on.github-token not propagated to checkout and hash check steps in activation job (breaks cross-org workflow_call) — 2026-04-14
- [#25646](https://github.com/github/gh-aw/issues/25646) Compiler does not forward OIDC env vars to MCP Gateway `docker run` command — 2026-04-11
- [#25224](https://github.com/github/gh-aw/issues/25224) MCP Gateway container missing `ACTIONS_ID_TOKEN_REQUEST_URL` / `ACTIONS_ID_TOKEN_REQUEST_TOKEN` env vars — 2026-04-10
- [#24949](https://github.com/github/gh-aw/issues/24949) Cross-org workflow_call: resolve_host_repo, checkout, and hash check all fail — 2026-04-12
- [#24918](https://github.com/github/gh-aw/issues/24918) Cross-repo workflow_call: hash check fails because github.workflow_ref and GITHUB_EVENT_NAME resolve to caller, not callee — 2026-04-06
- [#24896](https://github.com/github/gh-aw/issues/24896) Runtime import resolver does not handle repo-root-absolute paths (leading /) — 2026-04-06
- [#24323](https://github.com/github/gh-aw/issues/24323) `auth` field on HTTP MCP servers rejected by frontmatter schema validation — 2026-04-03
- [#23900](https://github.com/github/gh-aw/issues/23900) Fix: Flexible import path resolution and cross-repo agent imports — 2026-04-06
- [#23724](https://github.com/github/gh-aw/issues/23724) Ask: Runtime Parameterization of Compile-Time Frontmatter Fields — 2026-04-04
- [#23566](https://github.com/github/gh-aw/issues/23566) Feature Request: GitHub OIDC token support for custom HTTP MCP server authentication — 2026-03-31
- [#22564](https://github.com/github/gh-aw/issues/22564) PR #22012 fix for `create-pull-request` signed commits on new branches is incorrect — `createCommitOnBranch` does not auto-create branches — 2026-03-24
- [#21990](https://github.com/github/gh-aw/issues/21990) `create-pull-request` signed commits fail when branch does not yet exist on remote — 2026-03-20
- [#20801](https://github.com/github/gh-aw/issues/20801) Feature Request: `skip-if-no-match` / `skip-if-match` support for cross-repo and org-wide queries — 2026-03-13
- [#20378](https://github.com/github/gh-aw/issues/20378) `environment:` frontmatter field not propagated to `safe_outputs` job — breaks environment-level secrets — 2026-03-10
- [#18542](https://github.com/github/gh-aw/issues/18542) Support for external secret managers — 2026-02-27

### @corygehr (20 issues)
- [#38681](https://github.com/github/gh-aw/issues/38681) `gh aw fix`: `move-step-run-expressions-to-env-bindings` codemod inserts invalid env bindings when GitHub expressions appear in bash comments — 2026-06-11
- [#38214](https://github.com/github/gh-aw/issues/38214) v0.79.2: PR #38154 (checkout manifest refactor) is not in the released tag — 2026-06-17
- [#38150](https://github.com/github/gh-aw/issues/38150) Compile fails on v0.78.3+: auto-injected "Build checkout manifest" step embeds workflow_dispatch input expressions directly into shell, tripping template-injection linter — 2026-06-09
- [#36969](https://github.com/github/gh-aw/issues/36969) Temp-ID resolution is structurally fragile — 2026-06-07
- [#36709](https://github.com/github/gh-aw/issues/36709) Multi-org GitHub App support: derive `github-app.owner` per target, or allow a computed value — 2026-06-09
- [#36696](https://github.com/github/gh-aw/issues/36696) Allow OIDC-based credential setup steps before framework-generated `safe_outputs` and `conclusion` jobs mint App tokens — 2026-06-06
- [#35272](https://github.com/github/gh-aw/issues/35272) Request: pin a default model for the threat-detection sub-job — 2026-05-28
- [#33622](https://github.com/github/gh-aw/issues/33622) Bug: `workflow_install_note.md` ENOENT in safe_outputs when PR touches workflow files — 2026-05-21
- [#33436](https://github.com/github/gh-aw/issues/33436) `create_pull_request` safe-output never registers `temporary_id` — `#aw_prN` references silently break — 2026-05-21
- [#33367](https://github.com/github/gh-aw/issues/33367) Add `body-allowed: false` (or equivalent) to `close-discussion` and `close-issue` safe-outputs — 2026-05-21
- [#33366](https://github.com/github/gh-aw/issues/33366) Bash history expansion can silently drop agent-authored safe-output payloads — 2026-05-30
- [#31577](https://github.com/github/gh-aw/issues/31577) Feature request: first-class file attachments in `safe-outputs` comments — 2026-05-17
- [#27638](https://github.com/github/gh-aw/issues/27638) `compute_text` step strips all non-GitHub URLs from issue/PR/discussion bodies before the agent sees them — 2026-04-21
- [#26539](https://github.com/github/gh-aw/issues/26539) `app-id` deprecation warning — migrate to `client-id` in GitHub App token generation — 2026-04-16
- [#26270](https://github.com/github/gh-aw/issues/26270) Bug: `dispatch-workflow` safe-output causes `CAPIError: 400 Bad Request` in strict mode — 2026-04-15
- [#26268](https://github.com/github/gh-aw/issues/26268) `add-comment`: `reply_to_id` not documented in tool schema, causing agents to skip it — 2026-04-14
- [#25680](https://github.com/github/gh-aw/issues/25680) Copilot-engine workflows broken: two distinct failures across v0.67.2 and v0.67.4 — 2026-04-10
- [#24355](https://github.com/github/gh-aw/issues/24355) add-comment: support reply_to_id field in agent output for discussion threading — 2026-04-03
- [#23944](https://github.com/github/gh-aw/issues/23944) [Issue] add-comment for Discussion doesn't allow for replies to a threaded comment reply — 2026-04-02
- [#23753](https://github.com/github/gh-aw/issues/23753) Request: Allow commenting, editing posts within a Discussion — 2026-04-01

### @alondahari (17 issues)
- [#46925](https://github.com/github/gh-aw/issues/46925) Expose schema-derived safeoutputs CLI syntax and validate strict labels synchronously — 2026-07-21
- [#46853](https://github.com/github/gh-aw/issues/46853) Intent-aware mutation descriptions should encourage optional metadata and clearly require strict metadata — 2026-07-20
- [#46833](https://github.com/github/gh-aw/issues/46833) Issue-intent handlers use wrong payload shape (close_issue + assign_to_agent): metadata must be nested, not top-level — 2026-07-20
- [#46825](https://github.com/github/gh-aw/issues/46825) Allow close_issue agents to choose from permitted state reasons at runtime — 2026-07-21
- [#46205](https://github.com/github/gh-aw/issues/46205) Preserve issue intent metadata when frontmatter is omitted — 2026-07-18
- [#45254](https://github.com/github/gh-aw/issues/45254) Remove the `issue_intents` runtime feature gate — 2026-07-14
- [#44535](https://github.com/github/gh-aw/issues/44535) Require rationale/confidence by default with an issue-intents opt-out — 2026-07-17
- [#43164](https://github.com/github/gh-aw/issues/43164) Harden issue-intent confidence handling: clearer suffix + lenient validation — 2026-07-04
- [#42762](https://github.com/github/gh-aw/issues/42762) issue intents: add description suffix to nudge agent to include rationale and confidence — 2026-07-01
- [#42754](https://github.com/github/gh-aw/issues/42754) issue intents: align rationale maxLength to API limit of 280 characters — 2026-07-01
- [#42515](https://github.com/github/gh-aw/issues/42515) set_issue_field: remove org-level issueFields query that fails with GITHUB_TOKEN — 2026-06-30
- [#42227](https://github.com/github/gh-aw/issues/42227) fix(safe-outputs): set_issue_type GraphQL intent path uses wrong query and field name — 2026-06-29
- [#41720](https://github.com/github/gh-aw/issues/41720) Pass intent metadata (rationale/confidence) in add_labels REST request when issue_intents is enabled — 2026-06-27
- [#41710](https://github.com/github/gh-aw/issues/41710) Add support in gh-aw for granular permission `issue_fields: read` (spec) — 2026-06-26
- [#41419](https://github.com/github/gh-aw/issues/41419) Send GraphQL-Features header for issue intent mutations when issue_intents runtime feature is enabled — 2026-06-29
- [#41238](https://github.com/github/gh-aw/issues/41238) Use PATCH /repos/:owner/:repo/issues/:number for set-issue-type safe output — 2026-06-24
- [#21207](https://github.com/github/gh-aw/issues/21207) create-pull-request safe output does not add reviewers configured in workflow — 2026-03-16

### @sg650 (16 issues)
- [#52161](https://github.com/github/gh-aw/issues/52161) BUG: on a non-default-branch workflow_dispatch, generate_git_patch bases the patch on the default branch instead of GITHUB_SHA — 2026-08-12
- [#52140](https://github.com/github/gh-aw/issues/52140) BUG: v0.86.2 does not fix #51433 — `--allow-host-service-ports` is inert because `legacy-security` never leaves network-isolation mode (your smoke-service-ports test cannot pass) — 2026-08-25
- [#51433](https://github.com/github/gh-aw/issues/51433) BUG: `services:` ports are unreachable from the sandboxed agent — `--allow-host-ports` is hardcoded and `allowHostServicePorts` is never emitted — 2026-08-11
- [#45787](https://github.com/github/gh-aw/issues/45787) update_issue body is capped at 10 KB while create_issue / add_comment allow 65 KB — 2026-07-20
- [#44073](https://github.com/github/gh-aw/issues/44073) Extra empty commit for CI triggering is pushed as github-actions[bot], so GH_AW_CI_TRIGGER_TOKEN / github-token-for-extra-empty-commit does not trigger CI — 2026-07-09
- [#41494](https://github.com/github/gh-aw/issues/41494) Custom MCP server `env` secrets are double-escaped in the generated lock → "Configuration is not valid JSON" at Start MCP Gateway (regression introduced in v0.81.2) — 2026-06-27
- [#40886](https://github.com/github/gh-aw/issues/40886) Compile fails on local composite actions (`uses: ./...`) after auto-pin change (#40475): "unversioned action has no available pin" — 2026-06-23
- [#36485](https://github.com/github/gh-aw/issues/36485) `gh aw upgrade` and `gh aw init` fail when `.github/aw` exists but contains no markdown files — 2026-06-02
- [#36466](https://github.com/github/gh-aw/issues/36466) safe_outputs: dispatched worker fails to apply bundle with "couldn't find remote ref" when dispatched from a non-main scanner run — 2026-06-08
- [#35294](https://github.com/github/gh-aw/issues/35294) Cycle prevention false positive: merge commits counted as empty CI-trigger commits — 2026-05-27
- [#33787](https://github.com/github/gh-aw/issues/33787) `gh aw upgrade` adds new action version to actions-lock.json but doesn't update the source .md file — 2026-05-21
- [#32044](https://github.com/github/gh-aw/issues/32044) Agent sandbox PATH puts wrong Ruby first; `bundle exec` fails until agent manually re-prepends toolcache bin — 2026-05-15
- [#31617](https://github.com/github/gh-aw/issues/31617) Upstream workflows that shell out to `gh aw` should install the gh-aw CLI explicitly — 2026-05-15
- [#31616](https://github.com/github/gh-aw/issues/31616) Upstream workflows should disable observability when GH_AW_OTEL_* secrets are unset — 2026-05-15
- [#29009](https://github.com/github/gh-aw/issues/29009) Add `<img>` to safe-outputs HTML tag allowlist — 2026-04-30
- [#28612](https://github.com/github/gh-aw/issues/28612) Add `gh aw run` guidance to the dispatcher agent template — 2026-04-26

### @tore-unumed (16 issues)
- [#36885](https://github.com/github/gh-aw/issues/36885) Cache read tokens are reported as 0 in run usage despite cache hits in per-response metadata — 2026-06-04
- [#35446](https://github.com/github/gh-aw/issues/35446) Sub-agent model selection is ignored and the parent session model is used instead — 2026-05-30
- [#35159](https://github.com/github/gh-aw/issues/35159) safe_outputs: cross-repo base_branch still causes checkout failure (not fixed in v0.76.1) — 2026-05-27
- [#33545](https://github.com/github/gh-aw/issues/33545) safe-outputs: base_branch derived from target repo HEAD causes extract-base-branch to checkout wrong branch — 2026-05-22
- [#31909](https://github.com/github/gh-aw/issues/31909) Docs: `pre-agent-steps:` missing from Allowed Import Fields list — 2026-05-13
- [#31650](https://github.com/github/gh-aw/issues/31650) Runtime import deduplication: inline runtime-imports in workflow body are expanded twice due to recursive self-import — 2026-05-15
- [#30550](https://github.com/github/gh-aw/issues/30550) push_to_pull_request_branch: git am fails with add/add conflict when target branch already has the file — 2026-05-06
- [#30324](https://github.com/github/gh-aw/issues/30324) v0.71 COPILOT_API_KEY dummy-byok-key causes 10-100x premium request over-billing vs v0.68 — 2026-05-07
- [#29312](https://github.com/github/gh-aw/issues/29312) copilot-driver: restart fresh instead of --continue when 400 null-type tool_call poisons history — 2026-04-30
- [#28019](https://github.com/github/gh-aw/issues/28019) Bug: {{#import}} directives in markdown body are never resolved — 2026-04-25
- [#20780](https://github.com/github/gh-aw/issues/20780) create-pull-request: allow disabling branch name sanitization (lowercase + salt suffix) — 2026-03-13
- [#19703](https://github.com/github/gh-aw/issues/19703) Agent imports: .github/agents/ path does not resolve — must be under .github/workflows/ — 2026-04-10
- [#19370](https://github.com/github/gh-aw/issues/19370) Cross-repo create-pull-request fails: GITHUB_TOKEN not available for dynamic checkout — 2026-03-10
- [#18329](https://github.com/github/gh-aw/issues/18329) How to create PRs in multiple repos from a single workflow? — 2026-03-15
- [#18107](https://github.com/github/gh-aw/issues/18107) safe-outputs create_pull_request fails for cross-repo checkouts: uses GITHUB_SHA from workflow repo as merge base — 2026-02-24
- [#17289](https://github.com/github/gh-aw/issues/17289) create-pull-request safe output fails with "No changes to commit" when workspace is a cross-repo checkout — 2026-02-24

### @IEvangelist (14 issues)
- [#50905](https://github.com/github/gh-aw/issues/50905) safe-outputs checkout auto-detection downgrades contents: write to read — 2026-08-07
- [#43021](https://github.com/github/gh-aw/issues/43021) SideRepoOps maintenance workflow ignores github-app checkout auth and falls back to unset GH_AW_GITHUB_TOKEN — 2026-07-05
- [#34998](https://github.com/github/gh-aw/issues/34998) safe_outputs add_comment hard-fails on locked source PR (pr-docs-check recurring failures) — 2026-05-26
- [#33285](https://github.com/github/gh-aw/issues/33285) create_pull_request: git am fallback also fails and cancels unrelated safe outputs — needs stronger retry — 2026-05-19
- [#33069](https://github.com/github/gh-aw/issues/33069) Copilot CLI retry loop in copilot_driver.cjs is futile after entrypoint unsets COPILOT_GITHUB_TOKEN between attempts — 2026-05-18
- [#33068](https://github.com/github/gh-aw/issues/33068) report_incomplete context silently dropped: {report_incomplete_context} placeholder missing from agent_failure_comment.md and agent_failure_issue.md — 2026-05-18
- [#33067](https://github.com/github/gh-aw/issues/33067) install_awf_binary.sh fails permanently when pinned gh-aw-firewall release does not exist (404); v0.25.21–v0.25.39 are missing — 2026-06-05
- [#33060](https://github.com/github/gh-aw/issues/33060) Failure-issue handler matches by title alone, turning one issue into an unbounded multi-PR / multi-cause / post-expiry comment magnet — 2026-05-18
- [#33043](https://github.com/github/gh-aw/issues/33043) Agent step probes the runtime instead of relying solely on safe-outputs (leaves stray test PRs behind) — 2026-05-18
- [#32536](https://github.com/github/gh-aw/issues/32536) Raise / unblock default 100-file cap in create_pull_request safe-output for generated-content workflows — 2026-05-16
- [#32354](https://github.com/github/gh-aw/issues/32354) Generated `*.lock.yml` files quote the top-level `on:` key — 2026-05-15
- [#30848](https://github.com/github/gh-aw/issues/30848) Release `v0.71.1` (and `v0.71.0`, `v0.71.2`, `v0.71.3`) deleted — breaks pinned consumers — 2026-05-11
- [#26908](https://github.com/github/gh-aw/issues/26908) Feature request: dynamic/per-run base branch for `create_pull_request` safe output — 2026-04-17
- [#25467](https://github.com/github/gh-aw/issues/25467) Compiler unconditionally adds invalid `discussions: write` permission to safe-output jobs — 2026-04-10

### @mnkiefer (13 issues)
- [#56652](https://github.com/github/gh-aw/issues/56652) Safe-outputs JSON serialization escapes && as \u0026\u0026 and breaks compiled workflows — 2026-08-28
- [#56006](https://github.com/github/gh-aw/issues/56006) `gh aw add` omits grader evaluator files from packages — 2026-08-27
- [#54075](https://github.com/github/gh-aw/issues/54075) `gh aw update` does not install new includes added to an `aw.yml` — 2026-08-20
- [#53937](https://github.com/github/gh-aw/issues/53937) Generated `Install ripgrep` step can block the agent job indefinitely — 2026-08-19
- [#53932](https://github.com/github/gh-aw/issues/53932) `gh aw update` leaves shared package dependencies stale — 2026-08-20
- [#53761](https://github.com/github/gh-aw/issues/53761) Infer least-privilege setup in add-wizard — 2026-08-19
- [#53703](https://github.com/github/gh-aw/issues/53703) Update workflows cmd replaces valid workflow imports — 2026-08-18
- [#53642](https://github.com/github/gh-aw/issues/53642) Add wizard should support adding workflows without requiring a PR — 2026-08-18
- [#45678](https://github.com/github/gh-aw/issues/45678) Evolve experimental `bootstrap` config into `add`/`add-wizard` — 2026-07-27
- [#44757](https://github.com/github/gh-aw/issues/44757) `gh aw add` does not resolve `uses:` references in imported files — 2026-07-10
- [#41789](https://github.com/github/gh-aw/issues/41789) Add fails for nested agentic workflow bundles — 2026-06-27
- [#22409](https://github.com/github/gh-aw/issues/22409) Option `staged: true` does not work within individual safe outputs — 2026-03-25
- [#19836](https://github.com/github/gh-aw/issues/19836) [research] Overview of docs improver agents — 2026-03-07

### @benvillalobos (12 issues)
- [#25717](https://github.com/github/gh-aw/issues/25717) `inputs.*` expressions in prompt body not resolved when called via `workflow_call` — 2026-04-11
- [#20885](https://github.com/github/gh-aw/issues/20885) Safe-outputs MCP transport silently closes on idle during long agent runs — no outputs produced, workflow reports success — 2026-03-14
- [#19467](https://github.com/github/gh-aw/issues/19467) Default concurrency group for workflow_dispatch causes concurrent runs to cancel each other — 2026-05-26
- [#18557](https://github.com/github/gh-aw/issues/18557) `network: { allowed: [] }` still allows infrastructure domains — same behavior as `network: {}` — 2026-02-26
- [#18407](https://github.com/github/gh-aw/issues/18407) Feature request: per-tool call limits (`max-calls`) in `tools.github.allowed` — 2026-05-28
- [#18115](https://github.com/github/gh-aw/issues/18115) GitHub MCP `issue_read` tool unavailable when app token is scoped to multiple repositories — 2026-02-24
- [#18109](https://github.com/github/gh-aw/issues/18109) `allowed-repos` not accepted inline for `assign-to-user` and `remove-labels` safe outputs (schema gap) — 2026-02-24
- [#18103](https://github.com/github/gh-aw/issues/18103) Compiler drops 'blocked' constraints from safe-outputs configs inconsistently — 2026-02-24
- [#18101](https://github.com/github/gh-aw/issues/18101) Bug: Per-engine job concurrency blocks workflow_dispatch issue workflows from running in parallel — 2026-02-24
- [#17995](https://github.com/github/gh-aw/issues/17995) Confusing error message: `max-turns not supported` example contradicts the error — 2026-02-24
- [#17943](https://github.com/github/gh-aw/issues/17943) Bug: `engine.agent` propagates to threat detection job, causing "No such agent" failure — 2026-02-23
- [#16625](https://github.com/github/gh-aw/issues/16625) Feature request: `blocked` pattern matching for `add-labels` safe output — 2026-02-19

### @jeffhandley (12 issues)
- [#46499](https://github.com/github/gh-aw/issues/46499) Treat an empty expression-based engine.model as omitted — 2026-07-20
- [#43924](https://github.com/github/gh-aw/issues/43924) Allow memory (comment-memory / cache-memory / repo-memory) to be consumed by a deterministic job that runs before the agent, for work-planning — 2026-07-08
- [#43918](https://github.com/github/gh-aw/issues/43918) Allow frontmatter to augment the needs list of any compiler-generated job — 2026-07-07
- [#43917](https://github.com/github/gh-aw/issues/43917) Threat detection 'needs' does not incorporate jobs in engine.env expressions — 2026-07-08
- [#41993](https://github.com/github/gh-aw/issues/41993) Support repo-specific instruction overlays for installed gh-aw agents — 2026-06-29
- [#30790](https://github.com/github/gh-aw/issues/30790) Activation 'needs' does not incorporate jobs in engine.env expressions — 2026-08-03
- [#30780](https://github.com/github/gh-aw/issues/30780) Including on.needs for custom jobs results in invalid workflow — 2026-08-03
- [#30232](https://github.com/github/gh-aw/issues/30232) Agent 'needs' does not incorporate jobs in engine.env expressions — 2026-05-05
- [#30204](https://github.com/github/gh-aw/issues/30204) Multi-line expressions unsupported in `engine.env` values — 2026-05-05
- [#26799](https://github.com/github/gh-aw/issues/26799) Likely false-positive match on single-string role test assert — 2026-04-17
- [#26788](https://github.com/github/gh-aw/issues/26788) Misleading compiler error when 'roles' is set to a string instead of an array — 2026-04-17
- [#24384](https://github.com/github/gh-aw/issues/24384) Fuzzy schedule requires an 'origin' remote — 2026-04-03

### @anthonymastreanvae (11 issues)
- [#41043](https://github.com/github/gh-aw/issues/41043) engine: copilot never discovers APM-delivered skills (.agents/skills/) — supported, or inline-only? — 2026-06-27
- [#39889](https://github.com/github/gh-aw/issues/39889) GitHub Enterprise Server (GHES) compatibility — 2026-08-25
- [#39886](https://github.com/github/gh-aw/issues/39886) `gh aw trial` is unusable on GitHub Enterprise Server — git clone operations hardcode github.com (ignore `GH_HOST`) — 2026-07-06
- [#39882](https://github.com/github/gh-aw/issues/39882) `gh aw compile` never prunes orphaned entries from `actions-lock.json` — 2026-06-18
- [#39881](https://github.com/github/gh-aw/issues/39881) `gh aw trial --clone-repo` clones the source from github.com, ignoring `GH_HOST` (breaks on GitHub Enterprise Server) — 2026-06-27
- [#39792](https://github.com/github/gh-aw/issues/39792) `gh aw compile` can't pin actions and validate the repo on a GHE host — 2026-06-22
- [#32481](https://github.com/github/gh-aw/issues/32481) gh aw add-wizard on GHE: confusing cross-host workflow resolution (github.com workflow source) — 2026-05-25
- [#32479](https://github.com/github/gh-aw/issues/32479) gh aw extension upgrade on GHE falsely reports "already up to date" — 2026-05-25
- [#31018](https://github.com/github/gh-aw/issues/31018) Fuzzy schedule scattering fails to parse GHE SSH remote URLs — 2026-07-10
- [#30897](https://github.com/github/gh-aw/issues/30897) `gh aw compile` pins `actions/github-script@v8` to the v9 SHA when dynamic resolution fails — 2026-05-08
- [#30841](https://github.com/github/gh-aw/issues/30841) `gh aw init` fails with "not in a git repository" on macOS ARM64 (Apple Silicon) — 2026-05-08

### @github-actions (11 issues)
- [#51114](https://github.com/github/gh-aw/issues/51114) [deep-report] Investigate why the image/container/digest Copilot PR cluster has the lowest merge rate (58.8% vs 74.3% fleet average) — 2026-08-07
- [#38226](https://github.com/github/gh-aw/issues/38226) [awf-feature-surfacing] AWF surfacing gaps: conditional `if:` imports, `dangerously-disable-sandbox-agent` flag, and `create_issue` body minLength — 2026-06-10
- [#31288](https://github.com/github/gh-aw/issues/31288) [community-attribution] Workflow execution blocker: sandbox prevents data processing scripts — 2026-05-10
- [#30740](https://github.com/github/gh-aw/issues/30740) [community-attribution] Community attribution workflow blocked: permission denied on data files — 2026-05-07
- [#29561](https://github.com/github/gh-aw/issues/29561) [deep-report] Triage unlabeled community issue #29545 — Docs accessibility problem on Android Chrome — 2026-05-01
- [#29343](https://github.com/github/gh-aw/issues/29343) [deep-report] Fix Quick Start documentation: explain 'frontmatter' and technical terms before first use — 2026-04-30
- [#26257](https://github.com/github/gh-aw/issues/26257) [plan] Warn and handle non-100644 file modes (executables, symlinks) in push_signed_commits.cjs — 2026-04-14
- [#26256](https://github.com/github/gh-aw/issues/26256) [plan] Handle submodule updates gracefully in push_signed_commits.cjs by falling back to git push — 2026-04-14
- [#26255](https://github.com/github/gh-aw/issues/26255) [plan] Fix commit ordering (--topo-order) and add merge commit handling in push_signed_commits.cjs — 2026-04-14
- [#26254](https://github.com/github/gh-aw/issues/26254) [plan] Fix push_signed_commits.cjs to read file content from commit objects, not working tree — 2026-04-14
- [#26253](https://github.com/github/gh-aw/issues/26253) [plan] Fix copy vs rename handling and double-quoted filenames in push_signed_commits.cjs — 2026-04-14

### @johnwilliams-12 (11 issues)
- [#21205](https://github.com/github/gh-aw/issues/21205) `call-workflow` is not wired into the consolidated `safe_outputs` handler-manager path — 2026-03-16
- [#21074](https://github.com/github/gh-aw/issues/21074) HTTP safe-outputs server does not register generated `call-workflow` tools — 2026-03-15
- [#21071](https://github.com/github/gh-aw/issues/21071) `call-workflow` generated caller jobs omit required `permissions:` for reusable workflows — 2026-03-15
- [#21062](https://github.com/github/gh-aw/issues/21062) `call-workflow` fan-out jobs do not forward declared `workflow_call.inputs` beyond payload — 2026-03-15
- [#20821](https://github.com/github/gh-aw/issues/20821) GitHub App token fallback uses full slug instead of repo name in workflow_call relays — 2026-03-13
- [#20779](https://github.com/github/gh-aw/issues/20779) `dispatch-workflow` uses caller's `GITHUB_REF` for cross-repo dispatch instead of target repo's default branch — 2026-03-13
- [#20697](https://github.com/github/gh-aw/issues/20697) Bug: Activation checkout does not preserve callee workflow ref in caller-hosted relays — 2026-03-13
- [#20694](https://github.com/github/gh-aw/issues/20694) Bug: `dispatch_workflow` ignores `target-repo` and dispatches to `context.repo` in cross-repo relays — 2026-03-12
- [#20658](https://github.com/github/gh-aw/issues/20658) Bug: `Checkout actions folder` emitted without `repository:` or `ref:` — `Setup Scripts` fails in cross-repo relay — 2026-03-14
- [#20567](https://github.com/github/gh-aw/issues/20567) Cross-repo activation checkout still broken for event-driven relay workflows after #20301 — 2026-03-12
- [#20508](https://github.com/github/gh-aw/issues/20508) Activation job missing `ref:` in cross-repo checkout for workflow_call triggers — 2026-04-04

### @deyaaeldeen (10 issues)
- [#28966](https://github.com/github/gh-aw/issues/28966) COPILOT_MODEL and GH_AW_INFO_MODEL use different defaults in compiled lock files — 2026-04-29
- [#26486](https://github.com/github/gh-aw/issues/26486) Compiled lock file requests broader permissions than workflow needs (discussions:write, pull-requests:write) — 2026-04-16
- [#25573](https://github.com/github/gh-aw/issues/25573) Codemod 'Convert write permissions to read' incorrectly changes id-token: write to read — 2026-04-10
- [#25359](https://github.com/github/gh-aw/issues/25359) Compiler v0.67.3 pins runtime setup action to v0.67.1, leaving stale entries in actions-lock.json — 2026-04-08
- [#23198](https://github.com/github/gh-aw/issues/23198) Feature: allow restricting Copilot CLI built-in tools via frontmatter — 2026-04-01
- [#23024](https://github.com/github/gh-aw/issues/23024) push_repo_memory fails with ENOBUFS on large repos after disabling sparse checkout — 2026-03-26
- [#23020](https://github.com/github/gh-aw/issues/23020) Concurrency group should include label name to prevent cross-label cancellation — 2026-03-26
- [#22957](https://github.com/github/gh-aw/issues/22957) Compiled lock files hardcode GH_HOST=github.com and ghes-host-config output is unused — 2026-03-25
- [#19773](https://github.com/github/gh-aw/issues/19773) Bug: workflow_dispatch item_number not wired into expression extraction for label trigger shorthand — 2026-03-06
- [#19770](https://github.com/github/gh-aw/issues/19770) Bug: Label trigger shorthand does not produce label filter condition in compiled workflow — 2026-03-08

### @microsasa (10 issues)
- [#53062](https://github.com/github/gh-aw/issues/53062) create-check-run.target is parsed by the compiler and documented, but rejected by the frontmatter schema — 2026-08-16
- [#41551](https://github.com/github/gh-aw/issues/41551) copilot-cli: process hangs indefinitely after final safe-output is submitted; MCP gateway SSE streams remain open until action-step timeout — 2026-06-27
- [#38859](https://github.com/github/gh-aw/issues/38859) `zizmor: ignore[<audit>]` comments emitted by generators are placed on the wrong line — suppression silently fails (regression from #37586) — 2026-06-22
- [#27715](https://github.com/github/gh-aw/issues/27715) Feature request: pin container images by digest in compiled lock files — 2026-04-22
- [#21130](https://github.com/github/gh-aw/issues/21130) Upgrade pinned github-mcp-server from v0.32.0 to v0.33.0+ to fix thread resolution — 2026-06-24
- [#21103](https://github.com/github/gh-aw/issues/21103) Feature request: merge-pull-request safe-output — 2026-04-23
- [#21098](https://github.com/github/gh-aw/issues/21098) check_membership.cjs error branch short-circuits before bot allowlist fallback — 2026-03-15
- [#20851](https://github.com/github/gh-aw/issues/20851) The agent cannot close PRs even though the frontmatter explicitly configures it. — 2026-03-14
- [#20833](https://github.com/github/gh-aw/issues/20833) agent_version: latest causes 400 Bad Request with gemini-3-pro-preview model — 2026-04-04
- [#20586](https://github.com/github/gh-aw/issues/20586) pre_activation role check fails for workflow_run events (should use workflow-based trust) — 2026-03-13

### @PureWeen (10 issues)
- [#50923](https://github.com/github/gh-aw/issues/50923) Action-failure expiry does not trigger maintenance workflow generation — 2026-08-08
- [#50922](https://github.com/github/gh-aw/issues/50922) `slash_command` job gate rejects leading whitespace accepted by runtime matcher — 2026-08-07
- [#50616](https://github.com/github/gh-aw/issues/50616) Safe-output artifacts can expose base64 CI trigger tokens — 2026-08-05
- [#47142](https://github.com/github/gh-aw/issues/47142) Regression: OAuth validation breaks multiline `engine.env.COPILOT_GITHUB_TOKEN` — 2026-07-22
- [#47141](https://github.com/github/gh-aw/issues/47141) `gh aw fix` dry-run mutates dispatcher files without `--write` — 2026-07-22
- [#44131](https://github.com/github/gh-aw/issues/44131) update-pull-request / update-issue silently drop required-labels and required-title-prefix (config parser gap) — 2026-07-08
- [#28767](https://github.com/github/gh-aw/issues/28767) Activation job missing pull-requests:write for slash_command reactions on PR comments — 2026-04-28
- [#27655](https://github.com/github/gh-aw/issues/27655) submit-pull-request-review: add `supersede-older-reviews` option to dismiss stale bot reviews on re-review — 2026-04-21
- [#23769](https://github.com/github/gh-aw/issues/23769) Ability for checkout_pr_branch.cjs to preserve .github/skills/ and .github/instructions/ from base branch — 2026-04-15
- [#23567](https://github.com/github/gh-aw/issues/23567) `roles: [read]` documented as available but rejected by compiler — 2026-03-30

### @blozano-tt (9 issues)
- [#56121](https://github.com/github/gh-aw/issues/56121) dispatch-workflow: omitted `ref` on command (issue_comment) triggers silently dispatches the default branch, bypassing allowed-refs — 2026-08-27
- [#54169](https://github.com/github/gh-aw/issues/54169) Question: gh-aw vs copilot review — 2026-08-25
- [#50027](https://github.com/github/gh-aw/issues/50027) dispatch-workflow: per-call `ref` override lands in `inputs`, causing 422 "Unexpected inputs provided" and/or dispatching the wrong ref — 2026-08-03
- [#49713](https://github.com/github/gh-aw/issues/49713) dispatch-workflow: per-workflow tool schema never exposes the ref parameter added in #49408 — 2026-08-02
- [#49695](https://github.com/github/gh-aw/issues/49695) safeoutputs tools/list can return 0 tools right after gateway reports healthy, with no retry — large dispatch-workflow configs make this likelier — 2026-08-02
- [#49600](https://github.com/github/gh-aw/issues/49600) docs: dispatch-workflow default max disagrees between safe-outputs-specification.md (3) and actual implementation (1) — 2026-08-03
- [#49400](https://github.com/github/gh-aw/issues/49400) dispatch-workflow: let the agent specify the target ref/branch per call — 2026-08-01
- [#49178](https://github.com/github/gh-aw/issues/49178) dispatch-workflow / call-workflow: findWorkflowFile never checks the .yaml extension — 2026-07-31
- [#48038](https://github.com/github/gh-aw/issues/48038) Firewall Spam — 2026-07-28

### @grahame-white (9 issues)
- [#23643](https://github.com/github/gh-aw/issues/23643) defect: YAML indentation bug in compiler causes job permissions block to be mis-indented — 2026-03-31
- [#23093](https://github.com/github/gh-aw/issues/23093) BUG: 'GH_HOST' set with GITHUB_OUTPUT (not env or env-threaded), breaking Process Safe Outputs on GHES — 2026-03-31
- [#23092](https://github.com/github/gh-aw/issues/23092) BUG: Downstream 'GH_AW_SAFE_OUTPUTS_CONFIG_PATH' and 'GH_AW_SAFE_OUTPUTS_TOOLS_PATH' variables not available as env vars due to GITHUB_OUTPUT-only write — 2026-04-04
- [#23088](https://github.com/github/gh-aw/issues/23088) BUG: 'setup-cli' action referenced by mutable tag instead of commit SHA in maintenance workflow — 2026-03-26
- [#23083](https://github.com/github/gh-aw/issues/23083) Agentic Plan: Improve gh aw upgrade warning for github/gh-aw-actions/setup when no GitHub Releases exist — 2026-03-26
- [#20868](https://github.com/github/gh-aw/issues/20868) `gh aw upgrade` does not correct drift between `uses:` comment version and `with: version:` in `copilot-setup-steps.yml` — 2026-03-14
- [#20719](https://github.com/github/gh-aw/issues/20719) Bug: Workflow validator error – Exceeded max expression length in daily-test-improver.lock.yml — 2026-03-13
- [#20629](https://github.com/github/gh-aw/issues/20629) compile --actionlint reports zero errors but exits nonzero (false negative or integration bug) — 2026-03-12
- [#20299](https://github.com/github/gh-aw/issues/20299) Bug: `gh aw upgrade` generates lock files with previous version after upgrade — 2026-03-10

### @ivancea (9 issues)
- [#50835](https://github.com/github/gh-aw/issues/50835) update_project pages all ProjectV2 items and forces overly broad fine-grained PAT repo access — 2026-08-06
- [#50538](https://github.com/github/gh-aw/issues/50538) jobs.*.permissions.id-token dropped from compiled lock for safe_outputs and conclusion — 2026-08-05
- [#47766](https://github.com/github/gh-aw/issues/47766) Allow `${{ steps.*.outputs.* }}` in `safe-outputs.github-token` for same-job token minting — 2026-07-26
- [#46791](https://github.com/github/gh-aw/issues/46791) [aw] No sha added to "ruby/setup-ruby@" in compiled workflow — 2026-07-21
- [#46012](https://github.com/github/gh-aw/issues/46012) [aw] Job-output github-token values are not excluded from the agent sandbox (--exclude-env) — 2026-07-17
- [#45993](https://github.com/github/gh-aw/issues/45993) [aw] Safe-outputs update-project token leaking into other outputs — 2026-07-16
- [#42225](https://github.com/github/gh-aw/issues/42225) Bug: safe-outputs add-comment sanitizer not honoring `mentions.allowed-teams` — 2026-06-29
- [#40345](https://github.com/github/gh-aw/issues/40345) Safe-outputs `add_comment` mentions sanitization being too restrictive — 2026-06-21
- [#40029](https://github.com/github/gh-aw/issues/40029) Safe-outputs requirements failing because of previous outputs — 2026-06-23

### @norrietaylor (9 issues)
- [#54626](https://github.com/github/gh-aw/issues/54626) sandbox filesystem.allowWrite grants tool permissions instead of restricting writes (contradicts schema description) — 2026-08-27
- [#37067](https://github.com/github/gh-aw/issues/37067) observability.otlp with headers produces invalid YAML in safe-outputs job (v0.74.3, v0.77.5) — 2026-06-05
- [#36700](https://github.com/github/gh-aw/issues/36700) safe-outputs: deterministically normalize issue-closing keywords (un-backtick `Closes #N`) before create-pull-request / create-issue / add-comment — 2026-06-03
- [#36510](https://github.com/github/gh-aw/issues/36510) create-issue `deduplicate-by-title` validates but is never emitted to the safe-outputs config (silent no-op) — 2026-06-02
- [#33199](https://github.com/github/gh-aw/issues/33199) Expose network.allowed as a workflow_call input for reusable workflows — 2026-05-19
- [#32312](https://github.com/github/gh-aw/issues/32312) Lockdown check fails on private cross-repo workflow_call: Contents API uses caller's GITHUB_TOKEN, not callee-accessible token — 2026-05-16
- [#32310](https://github.com/github/gh-aw/issues/32310) Bundle-apply race: safe_outputs fetch-depth=1 loses ancestor commits between agent and safe_outputs jobs — 2026-05-15
- [#30733](https://github.com/github/gh-aw/issues/30733) safe-outputs: update-project co-presence regresses handler-derived issues:write to issues:read in minted App token — 2026-05-07
- [#30392](https://github.com/github/gh-aw/issues/30392) safe_outputs minted App token caps issues:* permission at workflow-level value, blocking add-comment / add-labels — 2026-05-05

### @arthurfvives (8 issues)
- [#35682](https://github.com/github/gh-aw/issues/35682) `gh aw add` fails to parse valid workflow path when repository name contains multiple hyphens — 2026-06-08
- [#35483](https://github.com/github/gh-aw/issues/35483) BYOK Azure OpenAI routing fails with 404 or 401 across base URL variants — 2026-06-05
- [#35157](https://github.com/github/gh-aw/issues/35157) `gh aw add` rejects a direct workflow file path with a branch ref — 2026-05-27
- [#30356](https://github.com/github/gh-aw/issues/30356) BYOK with external Azure AI Foundry deployment — model not found in proxy catalog (HTTP 404) — 2026-05-15
- [#30088](https://github.com/github/gh-aw/issues/30088) Bug: `mode: cli` for Playwright not recognized during `gh aw compile` — 2026-05-07
- [#26223](https://github.com/github/gh-aw/issues/26223) Feature: Auto-detect available models or gracefully fallback on 400 errors (Copilot Pro/Education) — 2026-04-14
- [#25993](https://github.com/github/gh-aw/issues/25993) Mention Gemini AI engine in introduction how-they-work docs — 2026-04-14
- [#25294](https://github.com/github/gh-aw/issues/25294) Gemini engine fails with AWF proxy: GEMINI_API_BASE_URL points to proxy but proxy has no Gemini handler — 2026-04-16

### @benissimo (8 issues)
- [#51751](https://github.com/github/gh-aw/issues/51751) arc-dind: Copilot CLI copy step emitted regardless of engine.id, breaking non-Copilot engines — 2026-08-20
- [#47294](https://github.com/github/gh-aw/issues/47294) v0.82.10 regression: imported engine definition rejects Anthropic WIF auth (mapping treated as sequence) — 2026-07-23
- [#39237](https://github.com/github/gh-aw/issues/39237) docs: auth.mdx incorrectly states ANTHROPIC_API_KEY is the "only" auth method for Claude — Anthropic WIF is missing — 2026-06-16
- [#38716](https://github.com/github/gh-aw/issues/38716) feat(harness): defer awf-reflect probe until api-proxy OIDC init is ready to avoid spurious 503 warnings — 2026-06-11
- [#36460](https://github.com/github/gh-aw/issues/36460) Compiler: detection job missing id-token:write under engine.auth: github-oidc (WIF) → api-proxy 401 — 2026-06-02
- [#36234](https://github.com/github/gh-aw/issues/36234) Release notes link to CHANGELOG that hasn't been updated since v0.40.1 — 2026-06-01
- [#36003](https://github.com/github/gh-aw/issues/36003) engine.auth schema rejects Anthropic WIF fields — #35937 acceptance criterion 6 unfulfilled — 2026-05-31
- [#35561](https://github.com/github/gh-aw/issues/35561) Compiler: extend engine.auth for Anthropic Workload Identity Federation; gate ANTHROPIC_API_KEY validation when WIF configured — 2026-05-30

### @Calidus (8 issues)
- [#52547](https://github.com/github/gh-aw/issues/52547) Top-level workflow concurrency group omits queue: max, so push-triggered workflows silently drop queued runs — 2026-08-18
- [#50632](https://github.com/github/gh-aw/issues/50632) Docs: safe-outputs.jobs custom jobs run once per workflow run, not once per tool call — 2026-08-05
- [#47804](https://github.com/github/gh-aw/issues/47804) legacy-security: enable emits `sudo -E awf` but installs awf with --rootless, so the agent fails at startup with `sudo: awf: command not found` — 2026-07-28
- [#47643](https://github.com/github/gh-aw/issues/47643) Safe-outputs sanitizer breaks Slack mrkdwn links (`<url|label>`) in custom safe-job string inputs — 2026-07-27
- [#42490](https://github.com/github/gh-aw/issues/42490) Feature: support runtime/dynamic reviewers & assignees on create-pull-request (e.g. triggering PR author) — 2026-07-01
- [#38210](https://github.com/github/gh-aw/issues/38210) submit_pull_request_review safe output silently fails when workflow is triggered by workflow_run (no PR   context) — 2026-06-18
- [#33188](https://github.com/github/gh-aw/issues/33188) bug: `gh aw compile` should validate required `workflows:` field on `workflow_run` trigger — 2026-05-19
- [#26923](https://github.com/github/gh-aw/issues/26923) Safe-output patch generator uses triggering repo's default branch instead of configured `base_branch` — 2026-04-18

### @danielmeppiel (8 issues)
- [#56949](https://github.com/github/gh-aw/issues/56949) Make Copilot SDK tool catalogs match compiled workflow tools — 2026-08-30
- [#56948](https://github.com/github/gh-aw/issues/56948) Use authoritative AWF AI-credit totals in usage reporting — 2026-08-30
- [#35688](https://github.com/github/gh-aw/issues/35688) Expression-harvesting pass hoists ${{ ... }} tokens from inside bash # comments into step env, breaking workflow load (regression since v0.76) — 2026-05-29
- [#29076](https://github.com/github/gh-aw/issues/29076) Import-input arrays are stringified as Go-slice `[a b]` instead of JSON, breaking `jq --argjson` consumers — 2026-04-29
- [#28678](https://github.com/github/gh-aw/issues/28678) Feature request: first-class label-name filter on `pull_request_target.types: [labeled]` (avoid red "skip via exit 1" idiom) — 2026-04-27
- [#20663](https://github.com/github/gh-aw/issues/20663) The `dependencies:` documentation undersells APM and lacks guidance for users — 2026-03-12
- [#20380](https://github.com/github/gh-aw/issues/20380) feat: Move APM dependency resolution to activation job via pack/unpack — 2026-03-11
- [#19810](https://github.com/github/gh-aw/issues/19810) Step summary truncates agent output at 500 chars with no visible warning — 2026-03-06

### @lpcox (8 issues)
- [#51252](https://github.com/github/gh-aw/issues/51252) Make Docker sandbox the default runtime on GitHub-hosted runners — 2026-08-25
- [#51124](https://github.com/github/gh-aw/issues/51124) add-labels safe output fails on pull requests with invalid UpdatePullRequestInput mutation — 2026-08-07
- [#35972](https://github.com/github/gh-aw/issues/35972) Bump firewall to v0.25.58 and gateway to v0.3.22 — 2026-05-30
- [#35937](https://github.com/github/gh-aw/issues/35937) [awf] Compiler lacks Anthropic WIF support — EngineAuthConfig and ClaudeEngine need extension — 2026-05-30
- [#30634](https://github.com/github/gh-aw/issues/30634) Support importing engine.mcp.tool-timeout from shared workflows — 2026-05-06
- [#29353](https://github.com/github/gh-aw/issues/29353) Support configurable session timeout in workflow frontmatter — 2026-04-30
- [#29191](https://github.com/github/gh-aw/issues/29191) feat: Model fallback when configured model is unavailable — 2026-05-16
- [#22281](https://github.com/github/gh-aw/issues/22281) push_repo_memory: total memory size check accumulates git diff history instead of measuring current files — 2026-03-22

### @mason-tim (8 issues)
- [#45755](https://github.com/github/gh-aw/issues/45755) OTLP OIDC audience auth: id-token: write missing on activation/conclusion/safe_outputs jobs → "Unable to get ACTIONS_ID_TOKEN_REQUEST_URL" — 2026-07-16
- [#33084](https://github.com/github/gh-aw/issues/33084) push_repo_memory broken on signed-commit rulesets: ls-remote missing gitAuthEnv (regression from #31478) — 2026-05-19
- [#33074](https://github.com/github/gh-aw/issues/33074) Compound `||` expressions in prompt markdown body never substitute at runtime (compiler/runtime env-var naming mismatch) — 2026-05-19
- [#31489](https://github.com/github/gh-aw/issues/31489) Regression of #29301: orphan-branch first commit pushes unsigned, fails on "Require signed commits" rulesets — 2026-05-15
- [#30336](https://github.com/github/gh-aw/issues/30336) Activation comment / reaction not posted for `pull_request_review` triggers — `buildReactionLikeCondition` allowlist is incomplete — 2026-05-05
- [#29301](https://github.com/github/gh-aw/issues/29301) `repo-memory` push fails with "Commits must have verified signatures" — `push_repo_memory.cjs` should use `pushSignedCommits` — 2026-04-30
- [#21562](https://github.com/github/gh-aw/issues/21562) Enterprise blocker: create-pull-request safe output fails with org-level required_signatures ruleset — 2026-03-18
- [#19765](https://github.com/github/gh-aw/issues/19765) `assign-to-agent` fails with GitHub App tokens — Copilot assignment API requires a PAT — 2026-03-06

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

### @mrjf (7 issues)
- [#32271](https://github.com/github/gh-aw/issues/32271) push_to_pull_request_branch: merge commits blocked by both signed and unsigned push paths — 2026-05-15
- [#32069](https://github.com/github/gh-aw/issues/32069) safe_outputs: git fetch fails when bundle targets the currently checked-out branch — 2026-05-14
- [#31600](https://github.com/github/gh-aw/issues/31600) Bundle transport still fails in shallow checkout: git fetch rejects bundle prerequisites — 2026-05-12
- [#29152](https://github.com/github/gh-aw/issues/29152) create_pull_request should reuse existing branch when preserve-branch-name is enabled — 2026-04-29
- [#28955](https://github.com/github/gh-aw/issues/28955) create_pull_request patch uses stale origin/branchName instead of merge-base with default branch — 2026-04-28
- [#28471](https://github.com/github/gh-aw/issues/28471) create_pull_request 100-file limit counts full branch diff, not per-push diff — 2026-04-25
- [#28197](https://github.com/github/gh-aw/issues/28197) push_to_pull_request_branch should compute patch size relative to PR branch head, not checkout base — 2026-04-24

### @v1v (7 issues)
- [#60228](https://github.com/github/gh-aw/issues/60228) Feature Request: Support GH_AW_DEFAULT_OTLP_ENDPOINT as a Secret — 2026-09-12
- [#59213](https://github.com/github/gh-aw/issues/59213) Request: OTLP empty-secret guard misses Authorization headers with a literal scheme prefix — 2026-09-08
- [#57960](https://github.com/github/gh-aw/issues/57960) feature: disable opentelemetry if secrets in the Authorization key are empty — 2026-09-04
- [#47285](https://github.com/github/gh-aw/issues/47285) bug: from version v0.82.11 onwards — 2026-07-26
- [#46213](https://github.com/github/gh-aw/issues/46213) Feature Request: override OTEL_SERVICE_NAME when using the observability feature — 2026-07-20
- [#41482](https://github.com/github/gh-aw/issues/41482) allow to customise report-failure-as-issue without the need to modify the GH_AW_FAILURE_REPORT_AS_ISSUE in the lock file manually — 2026-06-29
- [#39372](https://github.com/github/gh-aw/issues/39372) on.workflow_call event does not support on.reactions — 2026-06-17

### @arezero (6 issues)
- [#20515](https://github.com/github/gh-aw/issues/20515) (Feature Request): `allowed-files` is an allowlist, not an "additionally allow" list — undocumented and counterintuitive — 2026-03-12
- [#20514](https://github.com/github/gh-aw/issues/20514) `AGENTS.md` in `protected_files` list blocks legitimate modifications — 2026-04-15
- [#20513](https://github.com/github/gh-aw/issues/20513) `protected_path_prefixes` overrides `allowed-files` — no way to allow `.github/` files via frontmatter — 2026-03-15
- [#20512](https://github.com/github/gh-aw/issues/20512) `reply_to_pull_request_review_comment` tool generated in `tools.json` but missing from `config.json` — 2026-03-11
- [#20511](https://github.com/github/gh-aw/issues/20511) `clean_git_credentials.sh` breaks `push_to_pull_request_branch` — 2026-03-11
- [#20510](https://github.com/github/gh-aw/issues/20510) `bots:` allowlist does not override `pre_activation` team membership check — 2026-03-11

### @j-srodka (6 issues)
- [#25199](https://github.com/github/gh-aw/issues/25199) Configurable or documented runs-on for generated agentics maintenance workflow (self-hosted fleets) — 2026-04-08
- [#23485](https://github.com/github/gh-aw/issues/23485) Generated jobs lack a compile-stable runner override/inheritance mechanism — 2026-03-30
- [#23484](https://github.com/github/gh-aw/issues/23484) Compiled <safe-output-tools> can omit custom safe-output tools/jobs — 2026-03-29
- [#23483](https://github.com/github/gh-aw/issues/23483) Custom safe-output jobs cannot declare needs / ordering relative to generated jobs (e.g. safe_outputs) — 2026-03-29
- [#23482](https://github.com/github/gh-aw/issues/23482) Compiler-generated repo-memory push concurrency is broader than the actual write surface — 2026-03-30
- [#23461](https://github.com/github/gh-aw/issues/23461) gh pr checkout fails when GH_HOST points at a local proxy host while git remotes use the real GitHub host — 2026-03-31

### @loganrosen (6 issues)
- [#56365](https://github.com/github/gh-aw/issues/56365) Runtime-imported prompt preserves needs output expression literally — 2026-08-28
- [#55893](https://github.com/github/gh-aw/issues/55893) `remove-labels` always requests `pull-requests: write`; add an issue-only opt-out — 2026-08-27
- [#50584](https://github.com/github/gh-aw/issues/50584) trial: forwards `issue_number` to workflows that don't declare it, causing HTTP 422 and a silently skipped dispatch — 2026-08-05
- [#50583](https://github.com/github/gh-aw/issues/50583) compile: re-adds ineffective `merge=ours` to .gitattributes, overwriting repo-owned policy — 2026-08-05
- [#50581](https://github.com/github/gh-aw/issues/50581) trial: reports "All trials completed successfully" and exits 0 when safe-output results contain errors — 2026-08-06
- [#50580](https://github.com/github/gh-aw/issues/50580) trial: `--logical-repo` leaves `<github-context>.repository` pointing at the host repo — 2026-08-05

### @MattSkala (6 issues)
- [#59777](https://github.com/github/gh-aw/issues/59777) Copilot engine reports 0 tokens / no AIC when `sandbox.agent: false` — 2026-09-11
- [#57648](https://github.com/github/gh-aw/issues/57648) `gh aw compile <workflow-id>` leaves implicit GH_AW_ACTION_FAILURE_ISSUE_EXPIRES_HOURS="168" that full `gh aw compile` patches to "0" — lock file output is not deterministic — 2026-09-02
- [#52754](https://github.com/github/gh-aw/issues/52754) `gh aw validate` rejects the valid `typed` / `untyped` issues activity types — 2026-08-17
- [#40354](https://github.com/github/gh-aw/issues/40354) `gh aw init/upgrade` installs undocumented `.github/agents/agentic-workflows.md` that references unresolvable local `.github/aw/*.md` paths — 2026-06-21
- [#24567](https://github.com/github/gh-aw/issues/24567) Invalid tavily MCP search link and config in docs — 2026-04-05
- [#21203](https://github.com/github/gh-aw/issues/21203) Allow conditional trigger filtering without failing workflow runs — 2026-03-16
