# Community Contributors

Updated: 2026-12-23

Top community members whose issues were resolved in GitHub Agentic Workflows.

This page tracks all 469 community contributors with resolved issues across the entire project history.

---

## @yskopets (53)
- [#49424](https://github.com/github/gh-aw/issues/49424) Non-Copilot stdio/container MCP server env secrets are raw-substituted into gateway JSON config, breaking on quote/backslash characters — 2026-07-31

## @strawgate (48)
- [#51723](https://github.com/github/gh-aw/issues/51723) Skip ripgrep apt install when rg is already available on custom runners — 2026-08-10

## @jaroslawgajewski (47)
- [#69313](https://github.com/github/gh-aw/issues/69313) Allow fork PRs from trusted authors via author_association, not only fork owner patterns — 2026-10-16

## @dsyme (44)
- [#83380](https://github.com/github/gh-aw/issues/83380) Failure reporting: deduplicate recurring incidents and surface Copilot authentication errors instead of driver_crash — 2026-12-02

## @ekbritecore (38)
- [#89473](https://github.com/github/gh-aw/issues/89473) Self-hosted/arc-dind: docker_lease.cjs acquire fails with the generic "Docker lease operation failed" after a 30 s docker timeout, then later steps fail with "Cannot find module setup_globals.cjs" — 2026-12-16

## @theletterf (30)
- [#75203](https://github.com/github/gh-aw/issues/75203) [step-reference] warning on engine.env that references a step from the agent job (copied into activation secret validation) — 2026-11-05

## @samuelkahessay (30)
- [#33016](https://github.com/github/gh-aw/issues/33016) Generated locks emit secret-shaped dummy COPILOT_API_KEY value — 2026-05-18

## @bryanchen-d (25)
- [#64566](https://github.com/github/gh-aw/issues/64566) gpt-6-astra stopped working with Actions-token auth on Sep 29: reduced catalog and retries exhausted — 2026-09-30

## @bbonafed (23)
- [#29174](https://github.com/github/gh-aw/issues/29174) Feature: allow expression inputs for safe-output list constraints — 2026-04-29

## @corygehr (22)
- [#64311](https://github.com/github/gh-aw/issues/64311) `gh aw --version` prints to stderr instead of stdout — 2026-09-29

## @benissimo (21)
- [#85912](https://github.com/github/gh-aw/issues/85912) Threat detection (Claude) records no verdict when the model runs any other Bash command first, and safe outputs are still published — 2026-12-08

## @basher83 (1)
- [#92139](https://github.com/github/gh-aw/issues/92139) App token mint failure is still not reported: hardcoded /opt/gh-aw/prompts path, and reaction-comment step has no fallback token (follow-up to #73075) — 2026-12-24 — direct issue

## @alondahari (19)
- [#73054](https://github.com/github/gh-aw/issues/73054) Send duplicate issue ID with close-issue intents — 2026-10-29

## @sg650 (18)
- [#89448](https://github.com/github/gh-aw/issues/89448) Safe-output bodies escape GitHub-flavored Markdown HTML and entities since v1.0.1 (`<br>`, `<code>`, `<sup>`, `&nbsp;`, …) — 2026-12-16

## @MattSkala (18)
- [#85953](https://github.com/github/gh-aw/issues/85953) Daily AIC guardrail always misses cache on `pull_request`-only workflows (~2 min + ~250 API calls per push) — 2026-12-08

## @tore-unumed (17)
- [#60021](https://github.com/github/gh-aw/issues/60021) safe-outputs: find_repo_checkout git-scan fallback cannot see step-cloned repositories inside the container (dubious ownership); error message points at actions/checkout which fails the same way — 2026-09-10

## @sudivate (16)
- [#89403](https://github.com/github/gh-aw/issues/89403) Default OpenTelemetry exports to GenAI semantic conventions — 2026-12-16

## @johnwilliams-12 (15)
- [#78708](https://github.com/github/gh-aw/issues/78708) Status comment stays on "started" when the agent calls report_incomplete, because the conclusion step that updates it is skipped — 2026-11-17

## @lmiller-accenture (15)
- [#60357](https://github.com/github/gh-aw/issues/60357) Threat detection: failed cloud AIC verdicts are not retried, and all-clear is assumed — 2026-09-11

## @jonathangreen (14)
- [#50823](https://github.com/github/gh-aw/issues/50823) `workflow_call` on runner with custom labels fails: `gh-aw setup` can't provision on a subset of labels — 2026-08-07

## @jtrip (14)
- [#55698](https://github.com/github/gh-aw/issues/55698) Standalone Copilot CLI activation JSON schema errors hide failures and may send model responses to stdout — 2026-08-25

## @pichel-tf (13)
- [#89457](https://github.com/github/gh-aw/issues/89457) Auto-routed model `gpt-6-luna-aio` returned from `agentic_harness.cjs` for Copilot Free — 2026-12-16

## @stefanvoss (13)
- [#89351](https://github.com/github/gh-aw/issues/89351) Copilot Free: Copilot CLI `auto` now resolves to invalid `gpt-6-luna-aio` (router regression, 2026-12-15) — 2026-12-16

## @bverhage (13)
- [#64570](https://github.com/github/gh-aw/issues/64570) Threat detection fails with custom runners that don't cache the security container: "Cannot find module 'globals.cjs'" after first run — 2026-09-30

## @JCyro (12)
- [#53389](https://github.com/github/gh-aw/issues/53389) `gh aw run --dry-run` doesn't support `--debug` with workflows that activate on `pull_request` — 2026-08-18

## @benvillalobos (12)
- [#25717](https://github.com/github/gh-aw/issues/25717) `inputs.*` expressions in prompt body not resolved when called via `workflow_call` — 2026-04-11

## @wunderrich (11)
- [#80639](https://github.com/github/gh-aw/issues/80639) `gh aw auth login --logout` doesn't delete `~/.config/github-cli/copilot_creds.json` — 2026-11-23

## @blozano-tt (11)
- [#75540](https://github.com/github/gh-aw/issues/75540) Threat detection fails to restore a custom runner's scratch after a failed run; subsequent runs with artifacts fail to publish outputs — 2026-11-05

## @DylanHarrison (11)
- [#53348](https://github.com/github/gh-aw/issues/53348) CodeQL Auto-Builder fails with git submodules on GitHub-hosted runners running Windows — 2026-08-18

## @wess (11)
- [#20926](https://github.com/github/gh-aw/issues/20926) Make ANTHROPIC_API_KEY optional for local/self-hosted engine runs — 2026-03-14

## @seoulite (10)
- [#57892](https://github.com/github/gh-aw/issues/57892) `gh aw add --draft` creates workflow with invalid activation jq — 2026-09-05

## @deyaaeldeen (10)
- [#79196](https://github.com/github/gh-aw/issues/79196) Deprecate the `github` jq engine in favour of inline `github()` — 2026-11-18

## @trstringer (10)
- [#79031](https://github.com/github/gh-aw/issues/79031) `gh aw add` does not support adding to .gitignore — 2026-11-17

## @quetzy (9)
- [#89515](https://github.com/github/gh-aw/issues/89515) Activation job spins on GITHUB_TOKEN scope warnings in every GITHUB_TOKEN read operation (~30% runtime cost per activation) — 2026-12-17

## @arthurfvives (8)
- [#35682](https://github.com/github/gh-aw/issues/35682) `gh aw add` fails to parse valid workflow path when repository name contains multiple hyphens — 2026-06-08

## @chrizbo (7)
- [#30868](https://github.com/github/gh-aw/issues/30868) The compiled lock file triggers the git commit without full context — 2026-05-18

## @DeagleGross (7)
- [#51485](https://github.com/github/gh-aw/issues/51485) Feature-request: Pass `run_id` via `gh aw run` / in activation to easily identify the run itself — 2026-08-10

## @danielmeppiel (9)
- [#43305](https://github.com/github/gh-aw/issues/43305) `run_id` available on published outputs but not in activation or agent prompts — 2026-07-05

## @arezero (6)
- [#20515](https://github.com/github/gh-aw/issues/20515) (Feature Request): `allowed-files` is an allowlist, not an "additionally allow" list — undocumented and counterintuitive — 2026-03-12

## @Calidus (9)
- [#89489](https://github.com/github/gh-aw/issues/89489) Actions dashboard runtime graphs show mixed "Agentic Workflows" metrics for all workflows, not per-team attribution — 2026-12-16

## @ckittel (5)
- [#71055](https://github.com/github/gh-aw/issues/71055) `create_pull_request` with auto-close enabled silently ignores close_message in favor of default — 2026-10-24

## @crmitchelmore (3)
- [#52156](https://github.com/github/gh-aw/issues/52156) Fix: undefined jq variable "$trigger_event" in generated workflows — 2026-08-14

## @davidslater (4)
- [#50195](https://github.com/github/gh-aw/issues/50195) Feature Request: Dedicated input description for `cache_ttl` input — 2026-08-01

## @danquirk (4)
- [#64316](https://github.com/github/gh-aw/issues/64316) `create-pull-request` missing GITHUB_TOKEN scope `pull-requests: write` in scopes audit — 2026-09-29

## @adriancole (5)
- [#80976](https://github.com/github/gh-aw/issues/80976) Invalid reference in comment created by `create_pull_request` when `target_repo` is used — 2026-11-25

## @wvanvliemberge (5)
- [#71078](https://github.com/github/gh-aw/issues/71078) `gh aw audit` times out for large repo with many PRs — 2026-10-24

## @raimondasl (1)
- [#91536](https://github.com/github/gh-aw/issues/91536) Extend gh aw audit to recover dependency failure evidence for npm, uv, and NuGet — 2026-12-24 — direct issue
