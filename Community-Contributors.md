# All-Time Community Contributors

This page honors community members who reported issues that were resolved in GitHub Agentic Workflows.

> For the complete list, see the [community issues filter](https://github.com/github/gh-aw/issues?label=community).

### @a-sjogren-accenture (2 issues)
- [#56618](https://github.com/github/gh-aw/issues/56618) gh-aw workshop docs incorrect — 2026-08-30
- [#51732](https://github.com/github/gh-aw/issues/51732) gh add-wizard fails to add workflow in empty git repository — 2026-08-11

### @aaronspindler (1 issues)
- [#18714](https://github.com/github/gh-aw/issues/18714) MCP gateway /close teardown fails with invalid API key (gateway-api-key output quoted) — 2026-03-01

### @abbottdev (1 issues)
- [#59952](https://github.com/github/gh-aw/issues/59952) `on.bots:` allowlist is never consulted when the confused-deputy check fires on `pull_request(_target):synchronize` — 2026-09-11

### @abillingsley (2 issues)
- [#23736](https://github.com/github/gh-aw/issues/23736) Make `create-pull-request` auto-close issue behavior configurable — 2026-03-31
- [#19099](https://github.com/github/gh-aw/issues/19099) create-agent-session require wants an OAuth Token — 2026-05-24

### @adam-cobb (1 issues)
- [#18295](https://github.com/github/gh-aw/issues/18295) MCP tool calling loop issues — 2026-03-13

### @adamhenson (2 issues)
- [#25345](https://github.com/github/gh-aw/issues/25345) compiled lock files hardcode github.token in Configure Git credentials steps -- breaks in sandboxed runners — 2026-04-10
- [#24282](https://github.com/github/gh-aw/issues/24282) feat: expose compiled token data as job outputs or artifact (not just step summary) — 2026-04-03

### @adamtasteslikegood (1 issues)
- [#48751](https://github.com/github/gh-aw/issues/48751) Gemini engine: MCP gateway addressed as localhost:8080 is denied by the egress firewall (60+ TCP_DENIED per run) — 2026-07-29

### @adhikjoshi (1 issues)
- [#18781](https://github.com/github/gh-aw/issues/18781) Add ModelsLab Engine for Multi-Modal AI Generation Support — 2026-03-09

### @ahmadabdalla (1 issues)
- [#27473](https://github.com/github/gh-aw/issues/27473) `list_commits` on a feature branch: my own commits get filtered out — 2026-04-22

### @ajfeldman6 (1 issues)
- [#23924](https://github.com/github/gh-aw/issues/23924) Error: "Failed to add workflow" during Quick Start Guide for creating an agentic workflow — 2026-04-01

### @akkikumar72 (1 issues)
- [#59992](https://github.com/github/gh-aw/issues/59992) zizmor github-env false positive on the generated "Set runtime paths" step — 2026-09-11

### @AkshatRaj00 (1 issues)
- [#34302](https://github.com/github/gh-aw/issues/34302) Bug: `IsCompatible` returns `true` for two invalid/unparseable semver strings — 2026-05-23

### @alanpeabody (1 issues)
- [#44103](https://github.com/github/gh-aw/issues/44103) [bug] runtimes.elixir exposes mix but not erl inside AWF sandbox — 2026-07-09

### @alcastaneda (1 issues)
- [#43042](https://github.com/github/gh-aw/issues/43042) Make Copilot/Claude harness retry count and backoff cap configurable (transient API outages) — 2026-07-04

### @AlexanderWert (1 issues)
- [#18703](https://github.com/github/gh-aw/issues/18703) safeoutputs-push_to_pull_request_branch fails on fetch — 2026-03-05

### @AlexDeMichieli (1 issues)
- [#26645](https://github.com/github/gh-aw/issues/26645) environment: frontmatter does not propagate to activation job — environment-level secrets fail validation — 2026-04-16

### @alexsiilvaa (2 issues)
- [#20781](https://github.com/github/gh-aw/issues/20781) Issue #20664 still unresolved in v0.58.0: target-repo remains unsupported in safe-outputs.submit-pull-request-review — 2026-03-13
- [#20664](https://github.com/github/gh-aw/issues/20664) submit_pull_request_review lacks target-repo support and fails in cross-repo workflows — 2026-03-12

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

### @alvistar (2 issues)
- [#49952](https://github.com/github/gh-aw/issues/49952) Daily AI Credits guardrail permanently fails open under org-level required workflows — 2026-08-03
- [#45923](https://github.com/github/gh-aw/issues/45923) Threat detection always fails with codex + custom OPENAI_BASE_URL: detection api-proxy never receives the custom target — 2026-07-17

### @AmoebaChant (1 issues)
- [#17975](https://github.com/github/gh-aw/issues/17975) Code Simplification agent silently fails to create PRs when the repo stores line endings as CRLF — 2026-02-24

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

### @aoxiangtianyu-go (1 issues)
- [#39479](https://github.com/github/gh-aw/issues/39479) Treat `CAPIError: 429 429 quota exceeded` as non-retryable in `copilot_harness.cjs` — 2026-06-16

### @apenab (1 issues)
- [#25626](https://github.com/github/gh-aw/issues/25626) MCP servers blocked by policy on GHE — unable to find "MCP servers in Copilot" policy setting — 2026-04-11

### @arabkin (1 issues)
- [#46807](https://github.com/github/gh-aw/issues/46807) cache-memory: update_cache_memory (+ conclusion AIC cache) save fails "token has no writable scopes" — job lacks actions: write — 2026-07-21

### @arezero (6 issues)
- [#20515](https://github.com/github/gh-aw/issues/20515) (Feature Request): `allowed-files` is an allowlist, not an "additionally allow" list — undocumented and counterintuitive — 2026-03-12
- [#20514](https://github.com/github/gh-aw/issues/20514) `AGENTS.md` in `protected_files` list blocks legitimate modifications — 2026-04-15
- [#20513](https://github.com/github/gh-aw/issues/20513) `protected_path_prefixes` overrides `allowed-files` — no way to allow `.github/` files via frontmatter — 2026-03-15
- [#20512](https://github.com/github/gh-aw/issues/20512) `reply_to_pull_request_review_comment` tool generated in `tools.json` but missing from `config.json` — 2026-03-11
- [#20511](https://github.com/github/gh-aw/issues/20511) `clean_git_credentials.sh` breaks `push_to_pull_request_branch` — 2026-03-11
- [#20510](https://github.com/github/gh-aw/issues/20510) `bots:` allowlist does not override `pre_activation` team membership check — 2026-03-11

### @arthurfvives (8 issues)
- [#35682](https://github.com/github/gh-aw/issues/35682) `gh aw add` fails to parse valid workflow path when repository name contains multiple hyphens — 2026-06-08
- [#35483](https://github.com/github/gh-aw/issues/35483) BYOK Azure OpenAI routing fails with 404 or 401 across base URL variants — 2026-06-05
- [#35157](https://github.com/github/gh-aw/issues/35157) `gh aw add` rejects a direct workflow file path with a branch ref — 2026-05-27
- [#30356](https://github.com/github/gh-aw/issues/30356) BYOK with external Azure AI Foundry deployment — model not found in proxy catalog (HTTP 404) — 2026-05-15
- [#30088](https://github.com/github/gh-aw/issues/30088) Bug: `mode: cli` for Playwright not recognized during `gh aw compile` — 2026-05-07
- [#26223](https://github.com/github/gh-aw/issues/26223) Feature: Auto-detect available models or gracefully fallback on 400 errors (Copilot Pro/Education) — 2026-04-14
- [#25993](https://github.com/github/gh-aw/issues/25993) Mention Gemini AI engine in introduction how-they-work docs — 2026-04-14
- [#25294](https://github.com/github/gh-aw/issues/25294) Gemini engine fails with AWF proxy: GEMINI_API_BASE_URL points to proxy but proxy has no Gemini handler — 2026-04-16

### @Artur- (1 issues)
- [#39532](https://github.com/github/gh-aw/issues/39532) Injection warnings from Sonar in generated maintenance workflow — 2026-06-16

### @asatara (1 issues)
- [#54371](https://github.com/github/gh-aw/issues/54371) Artifact ZIP downloads always fail under sandbox: agent: awf with restricted network.allowed (cli-proxy egress vs. mcpg redirect passthrough) — 2026-08-27

### @askpaisa (1 issues)
- [#29240](https://github.com/github/gh-aw/issues/29240) Can GitHub Copilot Agent (Jira integration) use a branch specified in the Jira issue description? — 2026-05-16

### @askpt (1 issues)
- [#17763](https://github.com/github/gh-aw/issues/17763) Unable to use ci-coach — 2026-02-22

### @astefan (1 issues)
- [#41024](https://github.com/github/gh-aw/issues/41024) `gh aw` still hangs at startup under Windows ConPTY (Cursor integrated terminal) on v0.80.9 — PR #37823 guard doesn't cover live pseudo-consoles — 2026-06-23

### @awoisoak (1 issues)
- [#50217](https://github.com/github/gh-aw/issues/50217) [ARC/DinD] create_pull_request fails with "No patch file found" — 2026-08-05

### @b-dantas (1 issues)
- [#53204](https://github.com/github/gh-aw/issues/53204) Support github-app permissions in source frontmatter for secret-scanning-alerts (avoid lock-only workaround) — 2026-08-17

### @b2pacific (1 issues)
- [#28720](https://github.com/github/gh-aw/issues/28720) Agentic plan: strengthen engines table wrapper coverage (#28716) — 2026-04-28

### @babaakihiro (2 issues)
- [#45591](https://github.com/github/gh-aw/issues/45591) Bug: `gh aw` activation hash check still fails for symlinked imports even after #43897 fix — 2026-07-15
- [#43897](https://github.com/github/gh-aw/issues/43897) Bug: sparse checkout does not follow symlinks for .github/agents, causing runtime-import failures — 2026-07-07

### @bartul (1 issues)
- [#29499](https://github.com/github/gh-aw/issues/29499) `Upload activation artifact` step missing `include-hidden-files: true` — silently drops `.claude`/`.github` from activation snapshot — 2026-05-01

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

### @beardofedu (1 issues)
- [#18723](https://github.com/github/gh-aw/issues/18723) Feature Request: Option to suppress "Generated by..." text — 2026-03-01

### @benissimo (8 issues)
- [#51751](https://github.com/github/gh-aw/issues/51751) arc-dind: Copilot CLI copy step emitted regardless of engine.id, breaking non-Copilot engines — 2026-08-20
- [#47294](https://github.com/github/gh-aw/issues/47294) v0.82.10 regression: imported engine definition rejects Anthropic WIF auth (mapping treated as sequence) — 2026-07-23
- [#39237](https://github.com/github/gh-aw/issues/39237) docs: auth.mdx incorrectly states ANTHROPIC_API_KEY is the "only" auth method for Claude — Anthropic WIF is missing — 2026-06-16
- [#38716](https://github.com/github/gh-aw/issues/38716) feat(harness): defer awf-reflect probe until api-proxy OIDC init is ready to avoid spurious 503 warnings — 2026-06-11
- [#36460](https://github.com/github/gh-aw/issues/36460) Compiler: detection job missing id-token:write under engine.auth: github-oidc (WIF) → api-proxy 401 — 2026-06-02
- [#36234](https://github.com/github/gh-aw/issues/36234) Release notes link to CHANGELOG that hasn't been updated since v0.40.1 — 2026-06-01
- [#36003](https://github.com/github/gh-aw/issues/36003) engine.auth schema rejects Anthropic WIF fields — #35937 acceptance criterion 6 unfulfilled — 2026-05-31
- [#35561](https://github.com/github/gh-aw/issues/35561) Compiler: extend engine.auth for Anthropic Workload Identity Federation; gate ANTHROPIC_API_KEY validation when WIF configured — 2026-05-30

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

### @blavity-machine-user (1 issues)
- [#54906](https://github.com/github/gh-aw/issues/54906) update_pull_request cannot use replace-island, but update_issue can — shared helper, asymmetric enums — 2026-08-23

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

### @bmerkle (3 issues)
- [#31689](https://github.com/github/gh-aw/issues/31689) regression in gh aw version v0.72.1 with daily-repo-status.md — 2026-05-12
- [#26621](https://github.com/github/gh-aw/issues/26621) problem after gh aw update: Two different actions share the exact same commit SHA — 2026-04-16
- [#20646](https://github.com/github/gh-aw/issues/20646) invalid html anchor used in error message: CONTRIBUTING.md#prerequisites and missing description of necessary tools — 2026-03-12

### @boydj (2 issues)
- [#33777](https://github.com/github/gh-aw/issues/33777) [ARC-DinD] auto-detection should also engage --docker-host-path-prefix when DOCKER_HOST is a unix socket from a sibling daemon pod — 2026-05-29
- [#33605](https://github.com/github/gh-aw/issues/33605) create-pull-request: protected-files fallback-to-issue + bundle transport drops the branch (no link in fallback issue) — 2026-05-30

### @Bra1nFartz (1 issues)
- [#35192](https://github.com/github/gh-aw/issues/35192) engine: support custom auth headers for AWF apiProxy — 2026-05-29

### @BrandonLewis (1 issues)
- [#18263](https://github.com/github/gh-aw/issues/18263) Add support for the android-arm64 architecture — 2026-02-27

### @brendanlapuma (1 issues)
- [#56088](https://github.com/github/gh-aw/issues/56088) `gh aw env update --scope org` cannot create variables that do not already exist (HTTP 422: missing `visibility`) — 2026-08-27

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

### @bryanknox (1 issues)
- [#25351](https://github.com/github/gh-aw/issues/25351) gh aw add-wizard not logged in to GitHub CLI — 2026-04-08

### @bshore-bf (1 issues)
- [#45837](https://github.com/github/gh-aw/issues/45837) `buildActivationAppTokenMintStep` ignores  `repositories: ["*"]`  sentinel — always scopes token to `github.event.repository.name` — 2026-07-16

### @Calidus (8 issues)
- [#52547](https://github.com/github/gh-aw/issues/52547) Top-level workflow concurrency group omits queue: max, so push-triggered workflows silently drop queued runs — 2026-08-18
- [#50632](https://github.com/github/gh-aw/issues/50632) Docs: safe-outputs.jobs custom jobs run once per workflow run, not once per tool call — 2026-08-05
- [#47804](https://github.com/github/gh-aw/issues/47804) legacy-security: enable emits `sudo -E awf` but installs awf with --rootless, so the agent fails at startup with `sudo: awf: command not found` — 2026-07-28
- [#47643](https://github.com/github/gh-aw/issues/47643) Safe-outputs sanitizer breaks Slack mrkdwn links (`<url|label>`) in custom safe-job string inputs — 2026-07-27
- [#42490](https://github.com/github/gh-aw/issues/42490) Feature: support runtime/dynamic reviewers & assignees on create-pull-request (e.g. triggering PR author) — 2026-07-01
- [#38210](https://github.com/github/gh-aw/issues/38210) submit_pull_request_review safe output silently fails when workflow is triggered by workflow_run (no PR   context) — 2026-06-18
- [#33188](https://github.com/github/gh-aw/issues/33188) bug: `gh aw compile` should validate required `workflows:` field on `workflow_run` trigger — 2026-05-19
- [#26923](https://github.com/github/gh-aw/issues/26923) Safe-output patch generator uses triggering repo's default branch instead of configured `base_branch` — 2026-04-18

### @camposbrunocampos (2 issues)
- [#23726](https://github.com/github/gh-aw/issues/23726) assign_to_agent: allow multiple assignments to same issue when pull_request_repo differs — 2026-04-12
- [#22897](https://github.com/github/gh-aw/issues/22897) Assign to agent seems to be limited for 1 assignment per issue, I would like to extend it to multiple assignments so agent can work on multiple repos. — 2026-04-23

### @carlincherry (1 issues)
- [#22017](https://github.com/github/gh-aw/issues/22017) Add VEX auto-generator workflow for dismissed Dependabot alerts — 2026-03-20

### @carlosflorencio (1 issues)
- [#42199](https://github.com/github/gh-aw/issues/42199) Add Augment Code "Auggie" CLI as a new agentic engine — 2026-08-02

### @CatsMiaow (1 issues)
- [#42598](https://github.com/github/gh-aw/issues/42598) Error: model 'claude-sonnet-5' is retired or unsupported. — 2026-07-04

### @chepa92 (1 issues)
- [#20322](https://github.com/github/gh-aw/issues/20322) Commits made by AI do not have signature — 2026-03-18

### @chrisfregly (2 issues)
- [#25349](https://github.com/github/gh-aw/issues/25349) Bug in `safe-outputs` Frontmatter Merging Schematics — 2026-04-09
- [#23963](https://github.com/github/gh-aw/issues/23963) Missing Threat Detection Custom Pre-Steps — 2026-04-03

### @chrizbo (7 issues)
- [#34980](https://github.com/github/gh-aw/issues/34980) Use Codex structured outputs for threat detection parsing — 2026-05-27
- [#32446](https://github.com/github/gh-aw/issues/32446) Codex OpenAI proxy fails because OPENAI_API_KEY is excluded from AWF sandbox — 2026-05-21
- [#31399](https://github.com/github/gh-aw/issues/31399) labels: filter causes push-triggered runs to fail instead of skip — 2026-05-11
- [#28158](https://github.com/github/gh-aw/issues/28158) create-pull-request with target-repo: safe_outputs checkout uses triggering repo's ref instead of target repo's default branch — 2026-04-27
- [#22510](https://github.com/github/gh-aw/issues/22510) upload-asset safe output doesn't work for private repos — 2026-03-25
- [#21863](https://github.com/github/gh-aw/issues/21863) `add-comment` safe output declared in frontmatter but missing from compiled handler config — 2026-03-20
- [#19347](https://github.com/github/gh-aw/issues/19347) Bug: Cross-repo `update-issue` safe-outputs broken — `repo` missing from tool schema + wildcard validation fails — 2026-03-03

### @CiscoRob (2 issues)
- [#35032](https://github.com/github/gh-aw/issues/35032) Copilot engine model selection should validate unsupported models before AWF provider with BYOK auth failure — 2026-06-11
- [#20416](https://github.com/github/gh-aw/issues/20416) GitHub Agentic Workflow Engine Enhancement Proposal — 2026-03-11

### @ckittel (2 issues)
- [#57190](https://github.com/github/gh-aw/issues/57190) Too many mentions in allow lists cases too few names to be considered — 2026-09-02
- [#54054](https://github.com/github/gh-aw/issues/54054) detection -> Install ripgrep not completing — 2026-08-20

### @cknight (2 issues)
- [#43034](https://github.com/github/gh-aw/issues/43034) Incorrect delta AI credits (and therefore running total AI Credits) shown in token usage — 2026-07-03
- [#39837](https://github.com/github/gh-aw/issues/39837) No cache read tokens used, run was expensive — 2026-06-22

### @clementbolin (1 issues)
- [#28888](https://github.com/github/gh-aw/issues/28888) MCP gateway fails on ARC self-hosted runners with dind sidecar — "Invalid container ID format" + "Docker socket not found" — 2026-05-16

### @cogni-ai-ee (2 issues)
- [#32803](https://github.com/github/gh-aw/issues/32803) docs: Non-existing patterns — 2026-05-17
- [#32741](https://github.com/github/gh-aw/issues/32741) engines.md: Fix broken link to crush repo — 2026-05-17

### @consulthys (3 issues)
- [#39748](https://github.com/github/gh-aw/issues/39748) safeoutputs MCP: git dubious ownership blocks create_pull_request in agent job (bundle branch pinning); workflow-level safe.directory workarounds ineffective — 2026-06-17
- [#39670](https://github.com/github/gh-aw/issues/39670) v0.80.0: safeoutputs MCP container uses GITHUB_WORKSPACE/actions path that does not exist in consumer repos — 2026-06-16
- [#39504](https://github.com/github/gh-aw/issues/39504) update_issue safe output fails on workflow_dispatch from centralized slash-command routing (issue context missing) — 2026-06-16

### @Corb3nik (3 issues)
- [#21306](https://github.com/github/gh-aw/issues/21306) Make push_to_pull_request_branch cross-repo — 2026-04-25
- [#19080](https://github.com/github/gh-aw/issues/19080) create_pull_request generates wrong patch (subproject commit) when current: true is on non-root checkout — 2026-05-26
- [#18825](https://github.com/github/gh-aw/issues/18825) Fix checkout frontmatter: emit token (not github-token) for actions/checkout — 2026-02-28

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

### @corymhall (1 issues)
- [#19839](https://github.com/github/gh-aw/issues/19839) `gh aw add` cannot be used from an agentic workflow to roll out shared workflows cross-repo, even when the source repo is public — 2026-03-07

### @crmitchelmore (3 issues)
- [#52848](https://github.com/github/gh-aw/issues/52848) safeoutputs JSON stdin mode reports invalid JSON as "No arguments provided" and prints help — 2026-08-17
- [#48583](https://github.com/github/gh-aw/issues/48583) Compiler model inventory and AWF SUPPORTED_COPILOT_MODELS drift on every release; clean compile, guaranteed runtime abort — 2026-08-20
- [#48441](https://github.com/github/gh-aw/issues/48441) Imported engine.model is silently dropped when max-ai-credits is set — 2026-07-28

### @DaanLucas (1 issues)
- [#56621](https://github.com/github/gh-aw/issues/56621) on.workflow_run.conclusion is documented and compiled, but rejected by the frontmatter schema — 2026-08-29

### @dagecko (1 issues)
- [#24743](https://github.com/github/gh-aw/issues/24743) CI/CD Security Hardening: Extract tokens and secrets from run blocks into env mappings — 2026-04-05

### @Daidanny008 (1 issues)
- [#27402](https://github.com/github/gh-aw/issues/27402) Extra Token-Usage Section Rendered in Agent Summary — 2026-04-20

### @Dan-Albrecht (1 issues)
- [#33892](https://github.com/github/gh-aw/issues/33892) fix: DIFC/CLI proxy containers run as root, causing permission denied on shared rpc-messages.jsonl — 2026-05-27

### @Dan-Co (2 issues)
- [#22707](https://github.com/github/gh-aw/issues/22707) gh-aw 0.63 BUG - Newly fixed vulnerability-alerts adds the right "Github App" permission but doesnt remove from the lock file and is not validated by github actions parser — 2026-03-24
- [#17978](https://github.com/github/gh-aw/issues/17978) gh-aw: GitHub App token narrowing omits Dependabot alerts permission for GitHub MCP (403 on list_dependabot_alerts) — 2026-03-21

### @danielmeppiel (8 issues)
- [#56949](https://github.com/github/gh-aw/issues/56949) Make Copilot SDK tool catalogs match compiled workflow tools — 2026-08-30
- [#56948](https://github.com/github/gh-aw/issues/56948) Use authoritative AWF AI-credit totals in usage reporting — 2026-08-30
- [#35688](https://github.com/github/gh-aw/issues/35688) Expression-harvesting pass hoists ${{ ... }} tokens from inside bash # comments into step env, breaking workflow load (regression since v0.76) — 2026-05-29
- [#29076](https://github.com/github/gh-aw/issues/29076) Import-input arrays are stringified as Go-slice `[a b]` instead of JSON, breaking `jq --argjson` consumers — 2026-04-29
- [#28678](https://github.com/github/gh-aw/issues/28678) Feature request: first-class label-name filter on `pull_request_target.types: [labeled]` (avoid red "skip via exit 1" idiom) — 2026-04-27
- [#20663](https://github.com/github/gh-aw/issues/20663) The `dependencies:` documentation undersells APM and lacks guidance for users — 2026-03-12
- [#20380](https://github.com/github/gh-aw/issues/20380) feat: Move APM dependency resolution to activation job via pack/unpack — 2026-03-11
- [#19810](https://github.com/github/gh-aw/issues/19810) Step summary truncates agent output at 500 chars with no visible warning — 2026-03-06

### @danquirk (2 issues)
- [#52782](https://github.com/github/gh-aw/issues/52782) Model catalog 429 leaves alias unresolved and produces misleading pricing failure — 2026-08-17
- [#30403](https://github.com/github/gh-aw/issues/30403) Bug: dispatch-workflow receives job.workflow_sha as target-ref and fails with No ref found — 2026-05-05

### @darwin-gonzales (1 issues)
- [#42878](https://github.com/github/gh-aw/issues/42878) Compiler emits deprecated `actions/upload-artifact@v3` / `download-artifact@v3`, causing hard HTTP 400 on every run — 2026-07-04

### @davidahmann (3 issues)
- [#18121](https://github.com/github/gh-aw/issues/18121) Add explicit CI state classification command for gh-aw PR triage — 2026-02-24
- [#17151](https://github.com/github/gh-aw/issues/17151) Stabilize frontmatter hash across LF/CRLF newline conventions — 2026-02-20
- [#16360](https://github.com/github/gh-aw/issues/16360) Add lock schema compatibility gate for compiled .lock.yml files — 2026-02-17

### @davidslater (3 issues)
- [#50656](https://github.com/github/gh-aw/issues/50656) Meta: enable gh-aw-threat-detection v0.4.0 on the external detection path — 2026-08-07
- [#50651](https://github.com/github/gh-aw/issues/50651) threat-detection: enable and upload the structured JSONL run log on the external path — 2026-08-07
- [#50647](https://github.com/github/gh-aw/issues/50647) threat-detection: stage prompt-template, prompt-import-tree, aw_info.json and comment-memory into the detection dir — 2026-08-06

### @dbudym-cs (1 issues)
- [#22913](https://github.com/github/gh-aw/issues/22913) Failed to register MCP tools | HTTP 400: Bad Request — 2026-04-10

### @DeagleGross (3 issues)
- [#53654](https://github.com/github/gh-aw/issues/53654) add_labels: GraphQL intent path silently removes an already-applied label when confidence is below the repo automation threshold — 2026-08-18
- [#46826](https://github.com/github/gh-aw/issues/46826) Copilot MCP tools fail on v0.82.x: Squid denies internal gateway (awmg-mcpg) with 403 TCP_DENIED — 2026-07-26
- [#35161](https://github.com/github/gh-aw/issues/35161) safe-outputs.call-workflow workers cancel each other under parallel fan-out due to gh-aw-copilot-${{ github.workflow }} job concurrency group' — 2026-05-27

### @devantler (2 issues)
- [#25768](https://github.com/github/gh-aw/issues/25768) Support temporary ID resolution for `update_issue` and `add_comment` targeting — 2026-04-11
- [#25767](https://github.com/github/gh-aw/issues/25767) Compiler does not auto-infer `workflows: write` on GitHub App tokens when `allowed-files` targets `.github/workflows/` — 2026-04-11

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

### @dfrysinger (2 issues)
- [#34886](https://github.com/github/gh-aw/issues/34886) Lock metadata should cover .md body, not just frontmatter — 2026-05-26
- [#34885](https://github.com/github/gh-aw/issues/34885) Safe-output schema validation in safeoutputs MCP server: drop unknown keys before forwarding — 2026-05-26

### @dgolombek (1 issues)
- [#40775](https://github.com/github/gh-aw/issues/40775) actions toolset allow-list uses pre-consolidation tool names → agent blocked from actions_get/actions_list — 2026-06-22

### @dholmes (3 issues)
- [#34949](https://github.com/github/gh-aw/issues/34949) Update hide-older-comments in add-comment to support multiple comments — 2026-06-09
- [#29228](https://github.com/github/gh-aw/issues/29228) Allow for setting team_reviewers on add_reviewer tool call — 2026-04-30
- [#23578](https://github.com/github/gh-aw/issues/23578) Can not fetch members from org when using an app token — 2026-03-31

### @dhrapson (2 issues)
- [#18385](https://github.com/github/gh-aw/issues/18385) Squid config error on self-hosted ARC Runners — 2026-03-12
- [#17962](https://github.com/github/gh-aw/issues/17962) Full self-hosted runner support — 2026-02-24

### @DimaBir (1 issues)
- [#20483](https://github.com/github/gh-aw/issues/20483) Repeated tarball download timeouts for external repos consuming gh-aw actions — 2026-03-15

### @dkurepa (1 issues)
- [#25511](https://github.com/github/gh-aw/issues/25511) Enabling workflow-wide Docker-in-Docker configuration breaks gh aw workflows — 2026-04-16

### @dneimke (1 issues)
- [#35818](https://github.com/github/gh-aw/issues/35818) Antigravity engine: CI fails with API key; need documented non-interactive auth path — 2026-08-25

### @DogeAmazed (1 issues)
- [#22703](https://github.com/github/gh-aw/issues/22703) GitHub CLI unauthenticated on Action runs — 2026-03-25

### @Dongbumlee (2 issues)
- [#52770](https://github.com/github/gh-aw/issues/52770) Support source-to-destination mappings for inert nested packages — 2026-08-18
- [#52769](https://github.com/github/gh-aw/issues/52769) Support declarative repository assets and composable package ownership — 2026-08-20

### @doughgle (1 issues)
- [#23655](https://github.com/github/gh-aw/issues/23655) Gemini CLI Failed: API proxy enabled but no API keys found in environment — 2026-04-16

### @drehelis (4 issues)
- [#42419](https://github.com/github/gh-aw/issues/42419) retry loop drained all tokens #3 — 2026-06-30
- [#41364](https://github.com/github/gh-aw/issues/41364) retry loop drained all tokens #2 — 2026-06-25
- [#39149](https://github.com/github/gh-aw/issues/39149) retry loop drained all tokens — 2026-06-17
- [#25304](https://github.com/github/gh-aw/issues/25304) codex exec command line argument misplaced — 2026-04-10

### @DrPye (1 issues)
- [#18711](https://github.com/github/gh-aw/issues/18711) runtime-import fails for .github/workflows/* paths (resolved as workflows/*) — 2026-03-01

### @dsfaccini (4 issues)
- [#59755](https://github.com/github/gh-aw/issues/59755) Repoint the `pydantic-ai` catalog entry to `pydantic/pydantic-ai-harness` and retire the shared copy — 2026-09-09
- [#58340](https://github.com/github/gh-aw/issues/58340) `engine.command` skips the AWF firewall install, so the hand-pinned binary drifts from the config gh-aw writes — 2026-09-04
- [#56225](https://github.com/github/gh-aw/issues/56225) Gateway credential lands in the agent's own workspace as a readable file, not just in process state — 2026-08-30
- [#48661](https://github.com/github/gh-aw/issues/48661) PR review `commit_id` is the head at post time, not the commit the agent reviewed — 2026-07-29

### @dsibilio (4 issues)
- [#52723](https://github.com/github/gh-aw/issues/52723) safe outputs not working anymore after upgrading to v0.86.2 — 2026-08-17
- [#50894](https://github.com/github/gh-aw/issues/50894) Still unable to add labels on PRs after recompiling with latest gh aw 0.85.4 — 2026-08-07
- [#50631](https://github.com/github/gh-aw/issues/50631) 'add_labels' does not seem to work anymore since a couple weeks — 2026-08-05
- [#36196](https://github.com/github/gh-aw/issues/36196) DependaBot ignore rule for gh-aw-actions not respected by DependaBot — 2026-06-01

### @dsolteszopyn (2 issues)
- [#18421](https://github.com/github/gh-aw/issues/18421) gh aw update fails — 2026-02-26
- [#17058](https://github.com/github/gh-aw/issues/17058) Daily Documentation Updater fails to run — 2026-02-22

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

### @duncankmckinnon (1 issues)
- [#25944](https://github.com/github/gh-aw/issues/25944) bug: gemini API key rejected by proxy sidecar despite valid key — 2026-04-29

### @eaftan (3 issues)
- [#23257](https://github.com/github/gh-aw/issues/23257) bug: missing-tool and missing-data have surprising create-issue behavior depending on implicit vs explicit enablement — 2026-03-28
- [#20457](https://github.com/github/gh-aw/issues/20457) Codex is able to use web search even when tool is not provided — 2026-03-12
- [#18412](https://github.com/github/gh-aw/issues/18412) User feedback: Actions run page should link to .md file instead of .lock.yml — 2026-03-28

### @edburns (1 issues)
- [#26920](https://github.com/github/gh-aw/issues/26920) 🐳 MCP Fail Whale: `gh aw mcp-server` writes diagnostic banners to `stdout`, poisoning the JSON-RPC stream — 2026-04-17

### @edgeq (2 issues)
- [#28315](https://github.com/github/gh-aw/issues/28315) [Bug] protected-files object form fails compilation despite being documented — 2026-04-24
- [#28308](https://github.com/github/gh-aw/issues/28308) [Bug] gh aw add writes short-form source: path that breaks gh aw update for cross-repo workflows — 2026-04-24

### @elika56 (1 issues)
- [#16163](https://github.com/github/gh-aw/issues/16163) Cannot create PR modifying .github/workflows/* due to disallowed workflows:write permission — 2026-02-18

### @emexelem (1 issues)
- [#49417](https://github.com/github/gh-aw/issues/49417) workflow_dispatch: "Checkout PR branch" succeeds without checking out — guard honours aw_context, checkout_pr_branch.cjs ignores it — 2026-08-01

### @enbw-mmattes (1 issues)
- [#46799](https://github.com/github/gh-aw/issues/46799) assign-to-agent: custom-agent/custom-instructions/model/base-branch are logged but never sent to GitHub's API — 2026-07-21

### @eran-medan (1 issues)
- [#16457](https://github.com/github/gh-aw/issues/16457) assign-to-user / unassign-from-user safe outputs are ignored — 2026-02-18

### @ericchansen (1 issues)
- [#20222](https://github.com/github/gh-aw/issues/20222) repo-assist: __GH_AW_WIKI_NOTE__ placeholder not substituted when Wiki is disabled — 2026-03-09

### @ericstj (2 issues)
- [#30260](https://github.com/github/gh-aw/issues/30260) Feature Request: OIDC authentication for BYOK model provider (engine.auth) — 2026-05-09
- [#23766](https://github.com/github/gh-aw/issues/23766) Feature request: allow for templating of steps — 2026-04-01

### @Esomoire-consultancy-Company (1 issues)
- [#20207](https://github.com/github/gh-aw/issues/20207) ✨ Set up Copilot instructions — 2026-04-04

### @Etienne-M (5 issues)
- [#57740](https://github.com/github/gh-aw/issues/57740) Imported `steps:` run in traversal order, and import cycles in subdirectories are not detected — 2026-09-01
- [#54061](https://github.com/github/gh-aw/issues/54061) observability.otlp.endpoint with a non-HTTPS URL silently crashes MCP Gateway startup — no compile-time validation or warning — 2026-08-20
- [#52575](https://github.com/github/gh-aw/issues/52575) Docs still reference copilot-otel.jsonl artifact removed in #32280 — 2026-08-18
- [#52303](https://github.com/github/gh-aw/issues/52303) safe-outputs.jobs.<id>.runs-on rejects the runner-group object form — 2026-08-20
- [#50068](https://github.com/github/gh-aw/issues/50068) check_permissions: `inherited_role` does not exist in the GitHub API, so custom repository roles are always denied — 2026-08-04

### @Evangelink (5 issues)
- [#48358](https://github.com/github/gh-aw/issues/48358) DefaultCopilotVersion drifts past compat.json max-agent, forcing a network install on every job and disabling the toolcache path — 2026-08-01
- [#43189](https://github.com/github/gh-aw/issues/43189) ^Gll: <level> + write-only scope expands to invalid id-token: read in generated lock file — 2026-07-04
- [#38566](https://github.com/github/gh-aw/issues/38566) Feature: built-in AI-authorship disclosure footer for safe-outputs (or shared snippet support) — 2026-07-10
- [#38565](https://github.com/github/gh-aw/issues/38565) Feature: classify failure causes (infra vs agent) before eport-failure-as-issue triggers — 2026-07-09
- [#38564](https://github.com/github/gh-aw/issues/38564) Feature: agent-job-level if:/
eeds: hook to gate the agent on a custom setup job — 2026-08-02

### @fbecar22 (2 issues)
- [#47053](https://github.com/github/gh-aw/issues/47053) GEMINI ENGINE - Add new authentication methods — 2026-07-27
- [#39514](https://github.com/github/gh-aw/issues/39514) Runs-on-slim property doesn't accept array — 2026-06-16

### @fchareyr (1 issues)
- [#53943](https://github.com/github/gh-aw/issues/53943) GHES mode emits artifact actions unsupported by GHES — 2026-08-19

### @FDevTakima (1 issues)
- [#49102](https://github.com/github/gh-aw/issues/49102) Compiler emits {{#runtime-import}} but skips the step that resolves it, silently delivering an empty prompt — 2026-07-30

### @ferryhinardi (1 issues)
- [#24128](https://github.com/github/gh-aw/issues/24128) Threat detection compile path ignores workflow network.allowed domains — 2026-04-03

### @flatiron32 (2 issues)
- [#36473](https://github.com/github/gh-aw/issues/36473) fix: mark_pull_request_as_ready_for_review safe output uses wrong GraphQL mutation name — 2026-06-02
- [#22469](https://github.com/github/gh-aw/issues/22469) mark_pull_request_as_ready_for_review handler uses REST API which cannot undraft PRs — 2026-03-24

### @florianbader (1 issues)
- [#47768](https://github.com/github/gh-aw/issues/47768) Azure and Azure DevOps MCP and CLI authentication not passed through agent — 2026-07-28

### @fr4nc1sc0-r4m0n (1 issues)
- [#20657](https://github.com/github/gh-aw/issues/20657) Activation Upload Artifact Conflict — 2026-03-13

### @funkymonkeyjam (2 issues)
- [#50114](https://github.com/github/gh-aw/issues/50114) opencode engine: `--ignore-scripts` install cannot satisfy the adjacent `opencode --version` verify step for opencode-ai 1.15.1+ — 2026-08-04
- [#50113](https://github.com/github/gh-aw/issues/50113) API-proxy token steering overrides explicit provider and model config, routing to a provider the proxy itself reports as unconfigured (opencode and copilot BYOK) — 2026-08-20

### @G1Vh (1 issues)
- [#20308](https://github.com/github/gh-aw/issues/20308) `max-patch-size` under `tools.repo-memory` rejected by compiler but documented as valid — 2026-03-10

### @GandrotulaRajesh (1 issues)
- [#33981](https://github.com/github/gh-aw/issues/33981) Process Safe Outputs crashes with ENOENT on workflow_install_note.md, blocking all PR/issue creation — 2026-05-26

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

### @github-antoine-brechon (4 issues)
- [#44530](https://github.com/github/gh-aw/issues/44530) Follow-up to #44249: threat-detection still no-ops on `arc-dind` pull step omits `build-tools`, so the sysroot-stage fails (`No such image`) — 2026-07-13
- [#44251](https://github.com/github/gh-aw/issues/44251) MCP gateway can't reach the Docker daemon on split-daemon topologies (ARC/DinD, `DOCKER_HOST=tcp://`): socket-GID resolution assumes a local `/var/run/docker.sock` — 2026-07-10
- [#44249](https://github.com/github/gh-aw/issues/44249) Threat-detection job silently no-ops on `arc-dind` runners: Copilot binary not staged into the chroot (`spawn /usr/local/bin/copilot ENOENT`) — 2026-07-09
- [#34896](https://github.com/github/gh-aw/issues/34896) [ARC-DinD] ARC/DinD support in v0.75.4 still requires workflow-level workarounds — 2026-07-08

### @GKersten (1 issues)
- [#44260](https://github.com/github/gh-aw/issues/44260) Model alias not resolved to correct model for Github Copilot CLI — 2026-07-13

### @glitch-ux (1 issues)
- [#24403](https://github.com/github/gh-aw/issues/24403) docs: add CLI and operator environment variable reference — 2026-04-04

### @golivax (1 issues)
- [#58572](https://github.com/github/gh-aw/issues/58572) `http://` API targets: scheme stripped from `apiProxy.targets.<provider>.host`, defeating AWF v0.28.13 HTTP support — 2026-09-05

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

### @graphaelli (1 issues)
- [#48070](https://github.com/github/gh-aw/issues/48070) deduplicate-by-title never runs: rate-limit guard compares the search bucket (max 30/min) against a threshold of 500 — 2026-07-26

### @GregoireW (1 issues)
- [#40107](https://github.com/github/gh-aw/issues/40107) Self hosted runner pre-requisite on kubernetes are not clear — 2026-07-26

### @gregsmi (2 issues)
- [#53749](https://github.com/github/gh-aw/issues/53749) copilot engine: threat-detection step touches an unused agent-step-summary.md — 2026-08-21
- [#53748](https://github.com/github/gh-aw/issues/53748) dispatch-workflow: untyped dispatch_workflow tool accepts empty args and displaces the typed per-workflow tool — 2026-08-23

### @h-no (1 issues)
- [#41006](https://github.com/github/gh-aw/issues/41006) `bots:`/`roles:` under `on:` corrupts `workflow_run` trigger (regression since v0.71.x; hard error since v0.74.5) — 2026-06-23

### @h3y6e (2 issues)
- [#38797](https://github.com/github/gh-aw/issues/38797) set_issue_field cannot discover issue fields because its GraphQL query is invalid for IssueFields — 2026-06-17
- [#27794](https://github.com/github/gh-aw/issues/27794) `update-project` safe output missing `issues: read` when using github-app — 2026-04-22

### @haavamoa (1 issues)
- [#30191](https://github.com/github/gh-aw/issues/30191) Release new gh-aw CLI version with firewall v0.25.29 (healthcheck fix) — 2026-05-07

### @haolpku (1 issues)
- [#49933](https://github.com/github/gh-aw/issues/49933) Make the DataFlow dataset workflow bounded and compatible with the current API — 2026-08-03

### @HardMax71 (1 issues)
- [#60313](https://github.com/github/gh-aw/issues/60313) Compiler silently drops jobs.agent.continue-on-error — 2026-09-12

### @harrisoncramer (2 issues)
- [#19441](https://github.com/github/gh-aw/issues/19441) The Setup CLI Action Ignores Pinned Version — 2026-03-08
- [#18763](https://github.com/github/gh-aw/issues/18763) Your Docs Provide an Unsafe Expression — 2026-02-28

### @heaversm (1 issues)
- [#18747](https://github.com/github/gh-aw/issues/18747) gh-aw binary not present in runner working directory for portfolio-analyst — 2026-03-25

### @heiskr (7 issues)
- [#51843](https://github.com/github/gh-aw/issues/51843) Cached Copilot CLI activation skips the /usr/local/bin wrapper, so agent spawn fails with ENOENT — 2026-08-13
- [#48934](https://github.com/github/gh-aw/issues/48934) create_pull_request: pushed commit can contain files that allowed-files/excluded-files should have kept out — 2026-08-01
- [#47638](https://github.com/github/gh-aw/issues/47638) runtime: push_to_pull_request_branch resolves branch/base against workspace root in multi-repo checkout when subrepo origin/HEAD is unset — 2026-07-29
- [#46099](https://github.com/github/gh-aw/issues/46099) push_to_pull_request_branch: no repo param, so target:'*' can't push to sub-repo checkouts in multi-repo workflows — 2026-08-02
- [#45297](https://github.com/github/gh-aw/issues/45297) create_pull_request push-failure fallback hard-fails when the target repo has issues disabled — 2026-07-14
- [#39841](https://github.com/github/gh-aw/issues/39841) compile rewrites dependabot.yml: strips comments and reorders keys (not prettier-compliant) — 2026-06-18
- [#20394](https://github.com/github/gh-aw/issues/20394) Support configuring a different repository for failure issues — 2026-03-11

### @hermanho (1 issues)
- [#32197](https://github.com/github/gh-aw/issues/32197) `gpt-5.4-mini` fails via `/chat/completions` in strict AWF mode — 2026-05-15

### @holwerda (3 issues)
- [#44844](https://github.com/github/gh-aw/issues/44844) github MCP tools never registered by Claude Code despite the server answering gateway RPC calls successfully — 2026-07-13
- [#42926](https://github.com/github/gh-aw/issues/42926) `safe_outputs` default checkout of workflow repo uses `safe-outputs.github-app` token, breaking cross-org workflows — 2026-07-09
- [#21243](https://github.com/github/gh-aw/issues/21243) Support `github-app:` auth and Claude Code plugin registration for `dependencies:` (APM) — 2026-03-16

### @hpsin (1 issues)
- [#35611](https://github.com/github/gh-aw/issues/35611) Update ghs_ token regex to support new stateless token format — 2026-05-29

### @hrishikeshathalye (1 issues)
- [#19547](https://github.com/github/gh-aw/issues/19547) [Question] Can I not use a PAT for Copilot? — 2026-03-05

### @ianreay (1 issues)
- [#44856](https://github.com/github/gh-aw/issues/44856) submit_pull_request_review max > 1 collapses batch to first target and last body — 2026-07-15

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

### @ilja (5 issues)
- [#59512](https://github.com/github/gh-aw/issues/59512) push-to-pull-request-branch omits PR read permission when fallback is disabled — 2026-09-09
- [#59274](https://github.com/github/gh-aw/issues/59274) `report_incomplete` leaves workflow green when the agent exits 0 — 2026-09-08
- [#58458](https://github.com/github/gh-aw/issues/58458) docker-sudo-iptables loses setup-ruby PATH before AWF — 2026-09-05
- [#57950](https://github.com/github/gh-aw/issues/57950) GetNpmBinPathSetup overrides the Ruby version selected by ruby/setup-ruby — 2026-09-04
- [#56676](https://github.com/github/gh-aw/issues/56676) Pi engine: support OpenAI Responses API for reasoning with tools — 2026-08-29

### @Infinnerty (1 issues)
- [#21957](https://github.com/github/gh-aw/issues/21957) safe_outputs job: agent_output.json not found (nested artifact path) — 2026-03-20

### @insop (1 issues)
- [#21686](https://github.com/github/gh-aw/issues/21686) agentic-wiki-writer template uses invalid 'protected-files' property in create-pull-request — 2026-03-19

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

### @j-srodka (6 issues)
- [#25199](https://github.com/github/gh-aw/issues/25199) Configurable or documented runs-on for generated agentics maintenance workflow (self-hosted fleets) — 2026-04-08
- [#23485](https://github.com/github/gh-aw/issues/23485) Generated jobs lack a compile-stable runner override/inheritance mechanism — 2026-03-30
- [#23484](https://github.com/github/gh-aw/issues/23484) Compiled <safe-output-tools> can omit custom safe-output tools/jobs — 2026-03-29
- [#23483](https://github.com/github/gh-aw/issues/23483) Custom safe-output jobs cannot declare needs / ordering relative to generated jobs (e.g. safe_outputs) — 2026-03-29
- [#23482](https://github.com/github/gh-aw/issues/23482) Compiler-generated repo-memory push concurrency is broader than the actual write surface — 2026-03-30
- [#23461](https://github.com/github/gh-aw/issues/23461) gh pr checkout fails when GH_HOST points at a local proxy host while git remotes use the real GitHub host — 2026-03-31

### @JaganGopalkrish (1 issues)
- [#58446](https://github.com/github/gh-aw/issues/58446) Skill install failure is only a warning, so the job succeeds without the skill — 2026-09-05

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

### @JasonYeMSFT (1 issues)
- [#27424](https://github.com/github/gh-aw/issues/27424) 0.68.3 gh aw compile no longer pin actions to commit hash — 2026-04-22

### @Jasper13006 (1 issues)
- [#54140](https://github.com/github/gh-aw/issues/54140) Claude engine + ANTHROPIC_BASE_URL (OpenRouter): api-proxy 404s current Anthropic model slugs — 2026-08-21

### @jbaruch (1 issues)
- [#30832](https://github.com/github/gh-aw/issues/30832) v0.71.5 dropped --ignore-scripts from compiled npm install steps for claude-code / codex CLIs (supply-chain regression) — 2026-05-10

### @jcooklin (1 issues)
- [#36785](https://github.com/github/gh-aw/issues/36785) Why was Spec Kit removed, and is it still recommended for spec-driven cloud agent workflows? — 2026-06-04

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

### @jeremiah-snee-openx (1 issues)
- [#18196](https://github.com/github/gh-aw/issues/18196) Editor Link is invalid — 2026-02-24

### @jfomhover (1 issues)
- [#25420](https://github.com/github/gh-aw/issues/25420) `conclusion` job uses static concurrency group, causing random cancellations in batch dispatches — 2026-05-16

### @jhamon (2 issues)
- [#50013](https://github.com/github/gh-aw/issues/50013) Feature request: OTLP export auth via cloud Workload Identity Federation (exchange GitHub OIDC → cloud access token) for cloud-native endpoints (e.g. Google telemetry.googleapis.com) — 2026-08-04
- [#47845](https://github.com/github/gh-aw/issues/47845) Cross-repo create_pull_request silently drops the PR (green run) when target-repo is a dynamic expression — 2026-07-28

### @jiec-msft (1 issues)
- [#59984](https://github.com/github/gh-aw/issues/59984) fix(aic): Persist complete scan observations and stop quota fan-out — 2026-09-11

### @jitran (5 issues)
- [#54404](https://github.com/github/gh-aw/issues/54404) gh aw update does not pull down the latest upstream skills — 2026-08-21
- [#47418](https://github.com/github/gh-aw/issues/47418) Bug: Permissions block is not supported in custom jobs — 2026-07-23
- [#38969](https://github.com/github/gh-aw/issues/38969) Bug: safe-outputs::dispatch-workflow does not support cross repo dispatch — 2026-06-18
- [#37052](https://github.com/github/gh-aw/issues/37052) close_pull_request safe output doesn't interpolate dynamic input — 2026-06-05
- [#33649](https://github.com/github/gh-aw/issues/33649) Bug: Checkout settings only apply to the agents job of the AW run — 2026-05-21

### @JKamsker (1 issues)
- [#41929](https://github.com/github/gh-aw/issues/41929) Support secret-backed custom OpenAI-compatible endpoint for Codex workflows — 2026-08-27

### @joesturge (1 issues)
- [#40063](https://github.com/github/gh-aw/issues/40063) on.permissions schema rejects `vulnerability-alerts`, blocking Dependabot-alert pre-activation gates — 2026-06-18

### @johndowns (1 issues)
- [#55679](https://github.com/github/gh-aw/issues/55679) [bug] Copilot tools.web-fetch compiles but web_fetch is missing from the runtime schema — 2026-08-25

### @johnpreed (5 issues)
- [#49010](https://github.com/github/gh-aw/issues/49010) update_project: numeric fields are inferred as SINGLE_SELECT and skipped — 2026-07-30
- [#25687](https://github.com/github/gh-aw/issues/25687) dispatch_workflow handler does not resolve #temporary_id references in input values — 2026-04-10
- [#23777](https://github.com/github/gh-aw/issues/23777) `gh aw update` rewrites local `imports:` to cross-repo paths that fail at runtime — 2026-04-01
- [#23212](https://github.com/github/gh-aw/issues/23212) gh aw add rewrites {{#import shared/X.md}} with incorrect cross-repo path (resolves from repo root instead of .github/workflows/) — 2026-04-01
- [#21334](https://github.com/github/gh-aw/issues/21334) update_project safe output: add content_repo for cross-repo project item resolution — 2026-03-17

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

### @jonathanpeppers (5 issues)
- [#54331](https://github.com/github/gh-aw/issues/54331) `allowed-events` should constrain the generated PR review tool schema — 2026-08-21
- [#46847](https://github.com/github/gh-aw/issues/46847) Safeoutputs backend starts after gateway timeout, remains at zero tools, and workflow reports success — 2026-07-20
- [#38900](https://github.com/github/gh-aw/issues/38900) Top-level `environment:` frontmatter is not propagated to the `detection` job — 2026-06-12
- [#32893](https://github.com/github/gh-aw/issues/32893) copilot_driver.cjs not found - workflow compiled with v0.68.3 but setup action is v0.74.1 — 2026-06-08
- [#30662](https://github.com/github/gh-aw/issues/30662) Conclusion comment shows success when safe_outputs fails to submit PR review — 2026-05-06

### @joperezr (1 issues)
- [#17243](https://github.com/github/gh-aw/issues/17243) cache-memory: GH_AW_WORKFLOW_ID_SANITIZED not defined in update_cache_memory job, causing cache key mismatch — 2026-02-21

### @JoshGreenslade (2 issues)
- [#18480](https://github.com/github/gh-aw/issues/18480) gh-aw not working in cloud enterprise environments — 2026-03-20
- [#16312](https://github.com/github/gh-aw/issues/16312) compiled agentic workflows require modification when in a enterprise cloud environment — 2026-02-17

### @joshjohanning (1 issues)
- [#54025](https://github.com/github/gh-aw/issues/54025) Fix generated Dependabot ignore for gh-aw action subpaths — 2026-08-22

### @joshuadavidson (1 issues)
- [#60332](https://github.com/github/gh-aw/issues/60332) Add reasoning_effort support to assign-to-agent safe output — 2026-09-12

### @jsalmassy (1 issues)
- [#44809](https://github.com/github/gh-aw/issues/44809) Azure OpenAI isn't supported by Agentic Workflows. — 2026-07-14

### @jsoref (2 issues)
- [#38928](https://github.com/github/gh-aw/issues/38928) Documentation is incoherent — 2026-06-12
- [#27230](https://github.com/github/gh-aw/issues/27230) Types of parameters 'options' and 'encoding' are incompatible. -- Type 'string' is not assignable to type 'WriteFileOptions | undefined'. — 2026-04-19

### @jsquire (1 issues)
- [#26069](https://github.com/github/gh-aw/issues/26069) Systemic MCP registry 401 failures block all agentic workflow safe outputs — 2026-06-24

### @jtracey93 (1 issues)
- [#26176](https://github.com/github/gh-aw/issues/26176) Question: How do I run an agentic workflow for issue triage on issues created prior to the agentic workflow existing? — 2026-04-22

### @kaovilai (4 issues)
- [#32596](https://github.com/github/gh-aw/issues/32596) protected-files fallback-to-issue: handler attempts git push before short-circuiting, produces inferior fallback issue — 2026-05-16
- [#32587](https://github.com/github/gh-aw/issues/32587) protected-files fallback-to-issue: include `Closes #N` in pre-filled compare URL so merging auto-closes the issue — 2026-05-16
- [#32482](https://github.com/github/gh-aw/issues/32482) Feature: title-based deduplication for create-issue safe-output handler — 2026-05-16
- [#32467](https://github.com/github/gh-aw/issues/32467) Bundle apply fails due to shallow clone (fetch-depth: 1) in safe_outputs job — 2026-05-15

### @karl-petter-sj (1 issues)
- [#36209](https://github.com/github/gh-aw/issues/36209) gh-aw-mcpg proxy returns 404 on /api/graphql on GHE Cloud with data residency — 2026-06-07

### @katriendg (1 issues)
- [#38561](https://github.com/github/gh-aw/issues/38561) `gh-aw-firewall/{agent,api-proxy,squid}` images emitted by tag only in v0.79.x lock files (digest pinning regressed; not covered by #36579 fix) — 2026-06-11

### @kbreit-insight (5 issues)
- [#24930](https://github.com/github/gh-aw/issues/24930) SARIF upload gives "Resource not accessible by integration" error — 2026-04-11
- [#23940](https://github.com/github/gh-aw/issues/23940) SARIF upload requires additional git commit references — 2026-04-03
- [#23725](https://github.com/github/gh-aw/issues/23725) create-code-scanning-alert safe-output doesn't seem to work as it should — 2026-04-01
- [#22430](https://github.com/github/gh-aw/issues/22430) create_code_scanning_alert may be broken — 2026-03-24
- [#21978](https://github.com/github/gh-aw/issues/21978) gh aw new safe-outputs are not always valid — 2026-03-20

### @KGoovaer (1 issues)
- [#18556](https://github.com/github/gh-aw/issues/18556) Workflows fail with 'Copilot is not a user' error on agent-created PRs — 2026-02-27

### @kkruel8100 (4 issues)
- [#57780](https://github.com/github/gh-aw/issues/57780) gh aw compile generates CodeQL injection alert for GH_AW_DEFAULT_DETECTION_MAX_AI_CREDITS in shell run block — 2026-09-03
- [#57775](https://github.com/github/gh-aw/issues/57775) gh aw compile generates CodeQL code-injection alert for ${{ runner.tool_cache }} in shell run block — 2026-09-02
- [#54295](https://github.com/github/gh-aw/issues/54295) gh aw compile generates CODEQL actions/code-inject alerts by inlining ${{ runner.temp }} in github-script — 2026-08-20
- [#30867](https://github.com/github/gh-aw/issues/30867) [compiler-bug] Cross-repo safe-outputs PR creation broken — allowed-repos ${{ }} expressions never resolved, all dynamic workflows affected — 2026-05-07

### @Knufle (1 issues)
- [#54333](https://github.com/github/gh-aw/issues/54333) create_issue fields fails on removed IssueField GraphQL fragments — 2026-08-21

### @Krzysztof-Cieslak (1 issues)
- [#18488](https://github.com/github/gh-aw/issues/18488) Add issue type add/remove safe output — 2026-03-01

### @kthompson (1 issues)
- [#25550](https://github.com/github/gh-aw/issues/25550) Latest Copilot CLI v1.0.22 blocks safeoutputs MCP server — 2026-04-15

### @kubaflo (1 issues)
- [#53532](https://github.com/github/gh-aw/issues/53532) Copilot strict no-Bash workflows receive CLI-only safeoutputs instructions — 2026-08-18

### @labudis (2 issues)
- [#43150](https://github.com/github/gh-aw/issues/43150) Support native duplicate marking in close-issue safe output (link canonical issue instead of a comment) — 2026-07-04
- [#30846](https://github.com/github/gh-aw/issues/30846) Implement Issue Fields Support in Safe Outputs — 2026-05-15

### @ladamski (1 issues)
- [#33641](https://github.com/github/gh-aw/issues/33641) Decouple engine.permission-mode from bash-wildcard auto-selection — 2026-05-25

### @lecoursen (1 issues)
- [#50017](https://github.com/github/gh-aw/issues/50017) apiProxy.defaultAiCreditsPricing is dropped during AWF config resolution, making the documented fallback inert — 2026-08-03

### @lilseyi (2 issues)
- [#49697](https://github.com/github/gh-aw/issues/49697) engine: codex — tools.bash allowlist is silently ignored; agent runs with sandbox bypass — 2026-08-02
- [#49479](https://github.com/github/gh-aw/issues/49479) engine: codex drops timeout-minutes — agent step compiles with no timeout — 2026-08-01

### @lindeberg (1 issues)
- [#34006](https://github.com/github/gh-aw/issues/34006) jobs: runs-on does not accept group: object form — schema validator rejects it while top-level runs-on accepts it fine — 2026-05-22

### @lkraav (1 issues)
- [#55733](https://github.com/github/gh-aw/issues/55733) 0.86.2: generated `agentics-maintenance.yml` fails actionlint — 2026-08-28

### @loganrosen (6 issues)
- [#56365](https://github.com/github/gh-aw/issues/56365) Runtime-imported prompt preserves needs output expression literally — 2026-08-28
- [#55893](https://github.com/github/gh-aw/issues/55893) `remove-labels` always requests `pull-requests: write`; add an issue-only opt-out — 2026-08-27
- [#50584](https://github.com/github/gh-aw/issues/50584) trial: forwards `issue_number` to workflows that don't declare it, causing HTTP 422 and a silently skipped dispatch — 2026-08-05
- [#50583](https://github.com/github/gh-aw/issues/50583) compile: re-adds ineffective `merge=ours` to .gitattributes, overwriting repo-owned policy — 2026-08-05
- [#50581](https://github.com/github/gh-aw/issues/50581) trial: reports "All trials completed successfully" and exits 0 when safe-output results contain errors — 2026-08-06
- [#50580](https://github.com/github/gh-aw/issues/50580) trial: `--logical-repo` leaves `<github-context>.repository` pointing at the host repo — 2026-08-05

### @look (1 issues)
