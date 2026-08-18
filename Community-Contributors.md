# Community Contributors

This page recognizes community members whose issue reports and contributions have been resolved in gh-aw.

**Last Updated:** 2026-08-18 — Keep under 100 KB by showing recent and high-contribution authors.

### @a-sjogren-accenture (1 issues)
- [#51732](https://github.com/github/gh-aw/issues/51732) gh add-wizard fails to add workflow in empty git repository — 2026-08-11

### @aaronspindler (1 issues)
- [#18714](https://github.com/github/gh-aw/issues/18714) MCP gateway /close teardown fails with invalid API key (gateway-api-key output quoted) — 2026-03-01

### @abillingsley (2 issues)
- [#19099](https://github.com/github/gh-aw/issues/19099) create-agent-session require wants an OAuth Token — 2026-05-24
- [#23736](https://github.com/github/gh-aw/issues/23736) Make `create-pull-request` auto-close issue behavior configurable — 2026-03-31

### @adam-cobb (1 issues)
- [#18295](https://github.com/github/gh-aw/issues/18295) MCP tool calling loop issues — 2026-03-13

### @adamhenson (2 issues)
- [#24282](https://github.com/github/gh-aw/issues/24282) feat: expose compiled token data as job outputs or artifact (not just step summary) — 2026-04-03
- [#25345](https://github.com/github/gh-aw/issues/25345) compiled lock files hardcode github.token in Configure Git credentials steps -- breaks in sandboxed runners — 2026-04-10

### @adamtasteslikegood (1 issues)
- [#48751](https://github.com/github/gh-aw/issues/48751) Gemini engine: MCP gateway addressed as localhost:8080 is denied by the egress firewall (60+ TCP_DENIED per run) — 2026-07-29

### @adhikjoshi (1 issues)
- [#18781](https://github.com/github/gh-aw/issues/18781) Add ModelsLab Engine for Multi-Modal AI Generation Support — 2026-03-09

### @ahmadabdalla (1 issues)
- [#27473](https://github.com/github/gh-aw/issues/27473) `list_commits` on a feature branch: my own commits get filtered out — 2026-04-22

### @ajfeldman6 (1 issues)
- [#23924](https://github.com/github/gh-aw/issues/23924) Error: "Failed to add workflow" during Quick Start Guide for creating an agentic workflow — 2026-04-01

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
- [#20664](https://github.com/github/gh-aw/issues/20664) submit_pull_request_review lacks target-repo support and fails in cross-repo workflows — 2026-03-12
- [#20781](https://github.com/github/gh-aw/issues/20781) Issue #20664 still unresolved in v0.58.0: target-repo remains unsupported in safe-outputs.submit-pull-request-review — 2026-03-13

### @alondahari (17 issues)
- [#21207](https://github.com/github/gh-aw/issues/21207) create-pull-request safe output does not add reviewers configured in workflow — 2026-03-16
- [#41238](https://github.com/github/gh-aw/issues/41238) Use PATCH /repos/:owner/:repo/issues/:number for set-issue-type safe output — 2026-06-24
- [#41419](https://github.com/github/gh-aw/issues/41419) Send GraphQL-Features header for issue intent mutations when issue_intents runtime feature is enabled — 2026-06-29
- [#41710](https://github.com/github/gh-aw/issues/41710) Add support in gh-aw for granular permission `issue_fields: read` (spec) — 2026-06-26
- [#41720](https://github.com/github/gh-aw/issues/41720) Pass intent metadata (rationale/confidence) in add_labels REST request when issue_intents is enabled — 2026-06-27
- [#42227](https://github.com/github/gh-aw/issues/42227) fix(safe-outputs): set_issue_type GraphQL intent path uses wrong query and field name — 2026-06-29
- [#42515](https://github.com/github/gh-aw/issues/42515) set_issue_field: remove org-level issueFields query that fails with GITHUB_TOKEN — 2026-06-30
- [#42754](https://github.com/github/gh-aw/issues/42754) issue intents: align rationale maxLength to API limit of 280 characters — 2026-07-01
- [#42762](https://github.com/github/gh-aw/issues/42762) issue intents: add description suffix to nudge agent to include rationale and confidence — 2026-07-01
- [#43164](https://github.com/github/gh-aw/issues/43164) Harden issue-intent confidence handling: clearer suffix + lenient validation — 2026-07-04
- [#44535](https://github.com/github/gh-aw/issues/44535) Require rationale/confidence by default with an issue-intents opt-out — 2026-07-17
- [#45254](https://github.com/github/gh-aw/issues/45254) Remove the `issue_intents` runtime feature gate — 2026-07-14
- [#46205](https://github.com/github/gh-aw/issues/46205) Preserve issue intent metadata when frontmatter is omitted — 2026-07-18
- [#46825](https://github.com/github/gh-aw/issues/46825) Allow close_issue agents to choose from permitted state reasons at runtime — 2026-07-21
- [#46833](https://github.com/github/gh-aw/issues/46833) Issue-intent handlers use wrong payload shape (close_issue + assign_to_agent): metadata must be nested, not top-level — 2026-07-20
- [#46853](https://github.com/github/gh-aw/issues/46853) Intent-aware mutation descriptions should encourage optional metadata and clearly require strict metadata — 2026-07-20
- [#46925](https://github.com/github/gh-aw/issues/46925) Expose schema-derived safeoutputs CLI syntax and validate strict labels synchronously — 2026-07-21

### @alvistar (2 issues)
- [#45923](https://github.com/github/gh-aw/issues/45923) Threat detection always fails with codex + custom OPENAI_BASE_URL: detection api-proxy never receives the custom target — 2026-07-17
- [#49952](https://github.com/github/gh-aw/issues/49952) Daily AI Credits guardrail permanently fails open under org-level required workflows — 2026-08-03

### @AmoebaChant (1 issues)
- [#17975](https://github.com/github/gh-aw/issues/17975) Code Simplification agent silently fails to create PRs when the repo stores line endings as CRLF — 2026-02-24

### @anthonymastreanvae (10 issues)
- [#30841](https://github.com/github/gh-aw/issues/30841) `gh aw init` fails with "not in a git repository" on macOS ARM64 (Apple Silicon) — 2026-05-08
- [#30897](https://github.com/github/gh-aw/issues/30897) `gh aw compile` pins `actions/github-script@v8` to the v9 SHA when dynamic resolution fails — 2026-05-08
- [#31018](https://github.com/github/gh-aw/issues/31018) Fuzzy schedule scattering fails to parse GHE SSH remote URLs — 2026-07-10
- [#32479](https://github.com/github/gh-aw/issues/32479) gh aw extension upgrade on GHE falsely reports "already up to date" — 2026-05-25
- [#32481](https://github.com/github/gh-aw/issues/32481) gh aw add-wizard on GHE: confusing cross-host workflow resolution (github.com workflow source) — 2026-05-25
- [#39792](https://github.com/github/gh-aw/issues/39792) `gh aw compile` can't pin actions and validate the repo on a GHE host — 2026-06-22
- [#39881](https://github.com/github/gh-aw/issues/39881) `gh aw trial --clone-repo` clones the source from github.com, ignoring `GH_HOST` (breaks on GitHub Enterprise Server) — 2026-06-27
- [#39882](https://github.com/github/gh-aw/issues/39882) `gh aw compile` never prunes orphaned entries from `actions-lock.json` — 2026-06-18
- [#39886](https://github.com/github/gh-aw/issues/39886) `gh aw trial` is unusable on GitHub Enterprise Server — git clone operations hardcode github.com (ignore `GH_HOST`) — 2026-07-06
- [#41043](https://github.com/github/gh-aw/issues/41043) engine: copilot never discovers APM-delivered skills (.agents/skills/) — supported, or inline-only? — 2026-06-27

### @aoxiangtianyu-go (1 issues)
- [#39479](https://github.com/github/gh-aw/issues/39479) Treat `CAPIError: 429 429 quota exceeded` as non-retryable in `copilot_harness.cjs` — 2026-06-16

### @apenab (1 issues)
- [#25626](https://github.com/github/gh-aw/issues/25626) MCP servers blocked by policy on GHE — unable to find "MCP servers in Copilot" policy setting — 2026-04-11

### @arabkin (1 issues)
- [#46807](https://github.com/github/gh-aw/issues/46807) cache-memory: update_cache_memory (+ conclusion AIC cache) save fails "token has no writable scopes" — job lacks actions: write — 2026-07-21

### @arezero (6 issues)
- [#20510](https://github.com/github/gh-aw/issues/20510) `bots:` allowlist does not override `pre_activation` team membership check — 2026-03-11
- [#20511](https://github.com/github/gh-aw/issues/20511) `clean_git_credentials.sh` breaks `push_to_pull_request_branch` — 2026-03-11
- [#20512](https://github.com/github/gh-aw/issues/20512) `reply_to_pull_request_review_comment` tool generated in `tools.json` but missing from `config.json` — 2026-03-11
- [#20513](https://github.com/github/gh-aw/issues/20513) `protected_path_prefixes` overrides `allowed-files` — no way to allow `.github/` files via frontmatter — 2026-03-15
- [#20514](https://github.com/github/gh-aw/issues/20514) `AGENTS.md` in `protected_files` list blocks legitimate modifications — 2026-04-15
- [#20515](https://github.com/github/gh-aw/issues/20515) (Feature Request): `allowed-files` is an allowlist, not an "additionally allow" list — undocumented and counterintuitive — 2026-03-12

### @arthurfvives (8 issues)
- [#25294](https://github.com/github/gh-aw/issues/25294) Gemini engine fails with AWF proxy: GEMINI_API_BASE_URL points to proxy but proxy has no Gemini handler — 2026-04-16
- [#25993](https://github.com/github/gh-aw/issues/25993) Mention Gemini AI engine in introduction how-they-work docs — 2026-04-14
- [#26223](https://github.com/github/gh-aw/issues/26223) Feature: Auto-detect available models or gracefully fallback on 400 errors (Copilot Pro/Education) — 2026-04-14
- [#30088](https://github.com/github/gh-aw/issues/30088) Bug: `mode: cli` for Playwright not recognized during `gh aw compile` — 2026-05-07
- [#30356](https://github.com/github/gh-aw/issues/30356) BYOK with external Azure AI Foundry deployment — model not found in proxy catalog (HTTP 404) — 2026-05-15
- [#35157](https://github.com/github/gh-aw/issues/35157) `gh aw add` rejects a direct workflow file path with a branch ref — 2026-05-27
- [#35483](https://github.com/github/gh-aw/issues/35483) BYOK Azure OpenAI routing fails with 404 or 401 across base URL variants — 2026-06-05
- [#35682](https://github.com/github/gh-aw/issues/35682) `gh aw add` fails to parse valid workflow path when repository name contains multiple hyphens — 2026-06-08

### @Artur- (1 issues)
- [#39532](https://github.com/github/gh-aw/issues/39532) Injection warnings from Sonar in generated maintenance workflow — 2026-06-16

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
- [#43897](https://github.com/github/gh-aw/issues/43897) Bug: sparse checkout does not follow symlinks for .github/agents, causing runtime-import failures — 2026-07-07
- [#45591](https://github.com/github/gh-aw/issues/45591) Bug: `gh aw` activation hash check still fails for symlinked imports even after #43897 fix — 2026-07-15

### @bartul (1 issues)
- [#29499](https://github.com/github/gh-aw/issues/29499) `Upload activation artifact` step missing `include-hidden-files: true` — silently drops `.claude`/`.github` from activation snapshot — 2026-05-01

### @bbonafed (23 issues)
- [#18542](https://github.com/github/gh-aw/issues/18542) Support for external secret managers — 2026-02-27
- [#20378](https://github.com/github/gh-aw/issues/20378) `environment:` frontmatter field not propagated to `safe_outputs` job — breaks environment-level secrets — 2026-03-10
- [#20801](https://github.com/github/gh-aw/issues/20801) Feature Request: `skip-if-no-match` / `skip-if-match` support for cross-repo and org-wide queries — 2026-03-13
- [#21990](https://github.com/github/gh-aw/issues/21990) `create-pull-request` signed commits fail when branch does not yet exist on remote — 2026-03-20
- [#22564](https://github.com/github/gh-aw/issues/22564) PR #22012 fix for `create-pull-request` signed commits on new branches is incorrect — `createCommitOnBranch` does not auto-create branches — 2026-03-24
- [#23566](https://github.com/github/gh-aw/issues/23566) Feature Request: GitHub OIDC token support for custom HTTP MCP server authentication — 2026-03-31
- [#23724](https://github.com/github/gh-aw/issues/23724) Ask: Runtime Parameterization of Compile-Time Frontmatter Fields — 2026-04-04
- [#23900](https://github.com/github/gh-aw/issues/23900) Fix: Flexible import path resolution and cross-repo agent imports — 2026-04-06
- [#24323](https://github.com/github/gh-aw/issues/24323) `auth` field on HTTP MCP servers rejected by frontmatter schema validation — 2026-04-03
- [#24896](https://github.com/github/gh-aw/issues/24896) Runtime import resolver does not handle repo-root-absolute paths (leading /) — 2026-04-06
- [#24918](https://github.com/github/gh-aw/issues/24918) Cross-repo workflow_call: hash check fails because github.workflow_ref and GITHUB_EVENT_NAME resolve to caller, not callee — 2026-04-06
- [#24949](https://github.com/github/gh-aw/issues/24949) Cross-org workflow_call: resolve_host_repo, checkout, and hash check all fail — 2026-04-12
- [#25224](https://github.com/github/gh-aw/issues/25224) MCP Gateway container missing `ACTIONS_ID_TOKEN_REQUEST_URL` / `ACTIONS_ID_TOKEN_REQUEST_TOKEN` env vars — 2026-04-10
- [#25646](https://github.com/github/gh-aw/issues/25646) Compiler does not forward OIDC env vars to MCP Gateway `docker run` command — 2026-04-11
- [#26043](https://github.com/github/gh-aw/issues/26043) on.github-token not propagated to checkout and hash check steps in activation job (breaks cross-org workflow_call) — 2026-04-14
- [#26045](https://github.com/github/gh-aw/issues/26045) bug: sandbox agent fails with `Argument list too long` (E2BIG) when prompt + env exceed ARG_MAX — 2026-04-16
- [#26719](https://github.com/github/gh-aw/issues/26719) pre-steps outputs unavailable to safe_outputs/conclusion/activation jobs that mint GitHub App tokens — 2026-04-19
- [#27472](https://github.com/github/gh-aw/issues/27472) Allow extending safe_outputs.needs from frontmatter for custom credential-supply jobs — 2026-04-21
- [#27670](https://github.com/github/gh-aw/issues/27670) on.github-app credentials cannot be sourced from a custom job's outputs (jobs.{pre_activation,activation}.pre-steps splicing/needs bugs + missing on.needs API) — 2026-04-23
- [#29171](https://github.com/github/gh-aw/issues/29171) Feature: allow safe-outputs.threat-detection to be controlled by workflow_call inputs — 2026-04-30
- [#29172](https://github.com/github/gh-aw/issues/29172) Feature: parameterize safe-output boolean controls for reusable workflows — 2026-04-30
- [#29173](https://github.com/github/gh-aw/issues/29173) Feature: parameterize safe-output PR policy fields in workflow_call workflows — 2026-04-30
- [#29174](https://github.com/github/gh-aw/issues/29174) Feature: allow expression inputs for safe-output list constraints — 2026-04-30

### @beardofedu (1 issues)
- [#18723](https://github.com/github/gh-aw/issues/18723) Feature Request: Option to suppress "Generated by..." text — 2026-03-01

### @benissimo (7 issues)
- [#35561](https://github.com/github/gh-aw/issues/35561) Compiler: extend engine.auth for Anthropic Workload Identity Federation; gate ANTHROPIC_API_KEY validation when WIF configured — 2026-05-30
- [#36003](https://github.com/github/gh-aw/issues/36003) engine.auth schema rejects Anthropic WIF fields — #35937 acceptance criterion 6 unfulfilled — 2026-05-31
- [#36234](https://github.com/github/gh-aw/issues/36234) Release notes link to CHANGELOG that hasn't been updated since v0.40.1 — 2026-06-01
- [#36460](https://github.com/github/gh-aw/issues/36460) Compiler: detection job missing id-token:write under engine.auth: github-oidc (WIF) → api-proxy 401 — 2026-06-02
- [#38716](https://github.com/github/gh-aw/issues/38716) feat(harness): defer awf-reflect probe until api-proxy OIDC init is ready to avoid spurious 503 warnings — 2026-06-11
- [#39237](https://github.com/github/gh-aw/issues/39237) docs: auth.mdx incorrectly states ANTHROPIC_API_KEY is the "only" auth method for Claude — Anthropic WIF is missing — 2026-06-16
- [#47294](https://github.com/github/gh-aw/issues/47294) v0.82.10 regression: imported engine definition rejects Anthropic WIF auth (mapping treated as sequence) — 2026-07-23

### @benvillalobos (12 issues)
- [#16625](https://github.com/github/gh-aw/issues/16625) Feature request: `blocked` pattern matching for `add-labels` safe output — 2026-02-19
- [#17943](https://github.com/github/gh-aw/issues/17943) Bug: `engine.agent` propagates to threat detection job, causing "No such agent" failure — 2026-02-23
- [#17995](https://github.com/github/gh-aw/issues/17995) Confusing error message: `max-turns not supported` example contradicts the error — 2026-02-24
- [#18101](https://github.com/github/gh-aw/issues/18101) Bug: Per-engine job concurrency blocks workflow_dispatch issue workflows from running in parallel — 2026-02-24
- [#18103](https://github.com/github/gh-aw/issues/18103) Compiler drops 'blocked' constraints from safe-outputs configs inconsistently — 2026-02-24
- [#18109](https://github.com/github/gh-aw/issues/18109) `allowed-repos` not accepted inline for `assign-to-user` and `remove-labels` safe outputs (schema gap) — 2026-02-24
- [#18115](https://github.com/github/gh-aw/issues/18115) GitHub MCP `issue_read` tool unavailable when app token is scoped to multiple repositories — 2026-02-24
- [#18407](https://github.com/github/gh-aw/issues/18407) Feature request: per-tool call limits (`max-calls`) in `tools.github.allowed` — 2026-05-28
- [#18557](https://github.com/github/gh-aw/issues/18557) `network: { allowed: [] }` still allows infrastructure domains — same behavior as `network: {}` — 2026-02-26
- [#19467](https://github.com/github/gh-aw/issues/19467) Default concurrency group for workflow_dispatch causes concurrent runs to cancel each other — 2026-05-26
- [#20885](https://github.com/github/gh-aw/issues/20885) Safe-outputs MCP transport silently closes on idle during long agent runs — no outputs produced, workflow reports success — 2026-03-14
- [#25717](https://github.com/github/gh-aw/issues/25717) `inputs.*` expressions in prompt body not resolved when called via `workflow_call` — 2026-04-11

### @blozano-tt (7 issues)
- [#48038](https://github.com/github/gh-aw/issues/48038) Firewall Spam — 2026-07-28
- [#49178](https://github.com/github/gh-aw/issues/49178) dispatch-workflow / call-workflow: findWorkflowFile never checks the .yaml extension — 2026-07-31
- [#49400](https://github.com/github/gh-aw/issues/49400) dispatch-workflow: let the agent specify the target ref/branch per call — 2026-08-01
- [#49600](https://github.com/github/gh-aw/issues/49600) docs: dispatch-workflow default max disagrees between safe-outputs-specification.md (3) and actual implementation (1) — 2026-08-03
- [#49695](https://github.com/github/gh-aw/issues/49695) safeoutputs tools/list can return 0 tools right after gateway reports healthy, with no retry — large dispatch-workflow configs make this likelier — 2026-08-02
- [#49713](https://github.com/github/gh-aw/issues/49713) dispatch-workflow: per-workflow tool schema never exposes the ref parameter added in #49408 — 2026-08-02
- [#50027](https://github.com/github/gh-aw/issues/50027) dispatch-workflow: per-call `ref` override lands in `inputs`, causing 422 "Unexpected inputs provided" and/or dispatching the wrong ref — 2026-08-03

### @bmerkle (3 issues)
- [#20646](https://github.com/github/gh-aw/issues/20646) invalid html anchor used in error message: CONTRIBUTING.md#prerequisites and missing description of necessary tools — 2026-03-12
- [#26621](https://github.com/github/gh-aw/issues/26621) problem after gh aw update: Two different actions share the exact same commit SHA — 2026-04-16
- [#31689](https://github.com/github/gh-aw/issues/31689) regression in gh aw version v0.72.1 with daily-repo-status.md — 2026-05-12

### @boydj (2 issues)
- [#33605](https://github.com/github/gh-aw/issues/33605) create-pull-request: protected-files fallback-to-issue + bundle transport drops the branch (no link in fallback issue) — 2026-05-30
- [#33777](https://github.com/github/gh-aw/issues/33777) [ARC-DinD] auto-detection should also engage --docker-host-path-prefix when DOCKER_HOST is a unix socket from a sibling daemon pod — 2026-05-29

### @Bra1nFartz (1 issues)
- [#35192](https://github.com/github/gh-aw/issues/35192) engine: support custom auth headers for AWF apiProxy — 2026-05-29

### @BrandonLewis (1 issues)
- [#18263](https://github.com/github/gh-aw/issues/18263) Add support for the android-arm64 architecture — 2026-02-27

### @bryanchen-d (23 issues)
- [#23265](https://github.com/github/gh-aw/issues/23265) Agent fails with "Failed to get response from the AI model; retried 5 times" after noop safe-output — 2026-03-28
- [#25719](https://github.com/github/gh-aw/issues/25719) bug: compiler single-quotes `--allow-domains` breaking `${{ }}` GA expressions, causing HTTP 422 on workflow dispatch — 2026-04-11
- [#26487](https://github.com/github/gh-aw/issues/26487) markdown.md 4-backtick rule is over-applied to standalone code blocks (e.g. mermaid) — 2026-04-15
- [#26696](https://github.com/github/gh-aw/issues/26696) MCP Gateway: port 80 health check fails with no retry on transient container startup delay — 2026-04-16
- [#28774](https://github.com/github/gh-aw/issues/28774) copilot-driver: --continue retry fails with 'No authentication information found' after mid-stream server error, no recovery path — 2026-04-30
- [#30472](https://github.com/github/gh-aw/issues/30472) compiler: buildSharedPRCheckoutSteps ignores push-to-pull-request-branch.target-repo (and update-pull-request.target-repo) when create-pull-request is not configured — 2026-05-06
- [#30695](https://github.com/github/gh-aw/issues/30695) Compiler JSON-encodes `&&` to `\u0026\u0026` inside `${{ }}` expressions in AWF config printf, breaking workflow parse — 2026-05-07
- [#30704](https://github.com/github/gh-aw/issues/30704) feat: lightweight `gh aw lint` — actionlint-only over existing .lock.yml files (no recompile, no zizmor/poutine) — 2026-05-07
- [#30866](https://github.com/github/gh-aw/issues/30866) AWF JSON-config printf emits unescaped `$schema`, bash expands to empty key, AWF rejects with `config. is not supported` — 2026-05-07
- [#34108](https://github.com/github/gh-aw/issues/34108) push_to_pull_request_branch: patch base should be the PR's current head SHA, not the target repo's base branch — 2026-05-23
- [#34109](https://github.com/github/gh-aw/issues/34109) Add a sync-with-base / rebase primitive for merge-conflict-resolution workflows — 2026-05-25
- [#35075](https://github.com/github/gh-aw/issues/35075) Intermittent `400 The requested model is not supported` for `claude-opus-4.6` — model catalogue varies between runs (30 vs 39 models) — 2026-05-29
- [#35283](https://github.com/github/gh-aw/issues/35283) add-reviewer safe-output: ignores target-repo + does not use GraphQL botIds for Copilot bot — 2026-05-28
- [#35284](https://github.com/github/gh-aw/issues/35284) Feature request: post-agent-steps section that runs after the safe_outputs job — 2026-05-28
- [#45836](https://github.com/github/gh-aw/issues/45836) Support fork-backed pull requests in safe outputs — 2026-07-16
- [#47146](https://github.com/github/gh-aw/issues/47146) trial: logical-repo rewrite duplicates existing checkout with mapping — 2026-07-29
- [#47147](https://github.com/github/gh-aw/issues/47147) trial: remote install omits runtime-import dependencies — 2026-07-29
- [#47157](https://github.com/github/gh-aw/issues/47157) current checkout: post-agent git credentials assume workspace root — 2026-08-01
- [#48414](https://github.com/github/gh-aw/issues/48414) Fork-backed create_pull_request fails with duplicate Authorization HTTP 400 — 2026-07-28
- [#48952](https://github.com/github/gh-aw/issues/48952) v0.83.5: fork create_pull_request still sends duplicate Authorization headers — 2026-07-30
- [#50362](https://github.com/github/gh-aw/issues/50362) v0.84.4: checkout@v7 includeIf credential still causes duplicate Authorization headers — 2026-08-04
- [#50670](https://github.com/github/gh-aw/issues/50670) Filtered bundle generation runs checkout hooks and misreports valid branches as missing — 2026-08-06
- [#50740](https://github.com/github/gh-aw/issues/50740) push_to_pull_request_branch cannot apply HEAD-only filtered bundles — 2026-08-11

### @bryanknox (1 issues)
- [#25351](https://github.com/github/gh-aw/issues/25351) gh aw add-wizard not logged in to GitHub CLI — 2026-04-08

### @bshore-bf (1 issues)
- [#45837](https://github.com/github/gh-aw/issues/45837) `buildActivationAppTokenMintStep` ignores  `repositories: ["*"]`  sentinel — always scopes token to `github.event.repository.name` — 2026-07-16

### @Calidus (7 issues)
- [#26923](https://github.com/github/gh-aw/issues/26923) Safe-output patch generator uses triggering repo's default branch instead of configured `base_branch` — 2026-04-18
- [#33188](https://github.com/github/gh-aw/issues/33188) bug: `gh aw compile` should validate required `workflows:` field on `workflow_run` trigger — 2026-05-19
- [#38210](https://github.com/github/gh-aw/issues/38210) submit_pull_request_review safe output silently fails when workflow is triggered by workflow_run (no PR   context) — 2026-06-18
- [#42490](https://github.com/github/gh-aw/issues/42490) Feature: support runtime/dynamic reviewers & assignees on create-pull-request (e.g. triggering PR author) — 2026-07-01
- [#47643](https://github.com/github/gh-aw/issues/47643) Safe-outputs sanitizer breaks Slack mrkdwn links (`<url|label>`) in custom safe-job string inputs — 2026-07-27
- [#47804](https://github.com/github/gh-aw/issues/47804) legacy-security: enable emits `sudo -E awf` but installs awf with --rootless, so the agent fails at startup with `sudo: awf: command not found` — 2026-07-28
- [#50632](https://github.com/github/gh-aw/issues/50632) Docs: safe-outputs.jobs custom jobs run once per workflow run, not once per tool call — 2026-08-05

### @camposbrunocampos (2 issues)
- [#22897](https://github.com/github/gh-aw/issues/22897) Assign to agent seems to be limited for 1 assignment per issue, I would like to extend it to multiple assignments so agent can work on multiple repos. — 2026-04-23
- [#23726](https://github.com/github/gh-aw/issues/23726) assign_to_agent: allow multiple assignments to same issue when pull_request_repo differs — 2026-04-12

### @carlincherry (1 issues)
- [#22017](https://github.com/github/gh-aw/issues/22017) Add VEX auto-generator workflow for dismissed Dependabot alerts — 2026-03-20

### @carlosflorencio (1 issues)
- [#42199](https://github.com/github/gh-aw/issues/42199) Add Augment Code "Auggie" CLI as a new agentic engine — 2026-08-02

### @CatsMiaow (1 issues)
- [#42598](https://github.com/github/gh-aw/issues/42598) Error: model 'claude-sonnet-5' is retired or unsupported. — 2026-07-04

