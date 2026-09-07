# All-Time Community Contributors

This page honors community members who reported issues that were resolved in GitHub Agentic Workflows.

> For the complete list, see the [community issues filter](https://github.com/github/gh-aw/issues?label=community).

### @yskopets (53 issues)
- [#49424](https://github.com/github/gh-aw/issues/49424) Non-Copilot stdio/container MCP server env secrets are raw-substituted into gateway JSON config, breaking on quote/backslash characters — 2026-08-01
- [#43846](https://github.com/github/gh-aw/issues/43846) discussion-task-miner: repo-memory never persists — Step 1/6 write to a subdirectory excluded by the default file-glob — 2026-07-09
- [#39605](https://github.com/github/gh-aw/issues/39605) Feature: configurable custom OTel resource attributes for observability traces — 2026-06-12
- [#39595](https://github.com/github/gh-aw/issues/39595) OTEL_RESOURCE_ATTRIBUTES: un-encoded workflow names (spaces) make strict OTel consumers discard the entire resource — 2026-06-12
- [#39462](https://github.com/github/gh-aw/issues/39462) engine.env: non-string values (numbers/booleans) are silently dropped at compile time — 2026-06-10

### @alondahari (17 issues)
- [#46925](https://github.com/github/gh-aw/issues/46925) Expose schema-derived safeoutputs CLI syntax and validate strict labels synchronously — 2026-07-21
- [#46853](https://github.com/github/gh-aw/issues/46853) Intent-aware mutation descriptions should encourage optional metadata and clearly require strict metadata — 2026-07-20
- [#46833](https://github.com/github/gh-aw/issues/46833) Issue-intent handlers use wrong payload shape (close_issue + assign_to_agent): metadata must be nested, not top-level — 2026-07-20
- [#46825](https://github.com/github/gh-aw/issues/46825) Allow close_issue agents to choose from permitted state reasons at runtime — 2026-07-21
- [#46205](https://github.com/github/gh-aw/issues/46205) Preserve issue intent metadata when frontmatter is omitted — 2026-07-18

### @anthonymastreanvae (11 issues)
- [#48913](https://github.com/github/gh-aw/issues/48913) fix(safe-outputs): create_pull_request branch override not applied when source-type is 'local-cwd' — 2026-07-30
- [#45921](https://github.com/github/gh-aw/issues/45921) Warn on non-existent workflow before kicking off a dispatch_workflow step — 2026-07-17
- [#45851](https://github.com/github/gh-aw/issues/45851) feat: support 'keep-alive' option in dispatch_workflow for "poll until completion" patterns — 2026-07-16
- [#44533](https://github.com/github/gh-aw/issues/44533) feat(workflow/dispatch): add event_number field to aid external dispatcher debugging — 2026-07-17
- [#43164](https://github.com/github/gh-aw/issues/43164) Harden issue-intent confidence handling: clearer suffix + lenient validation — 2026-07-04

### @arthurfvives (8 issues)
- [#49357](https://github.com/github/gh-aw/issues/49357) Memory file sizes in a single run: task agent accesses 92.9 MB of session memory (typical from agent re-run) — 2026-07-28
- [#48914](https://github.com/github/gh-aw/issues/48914) Memory file sizes in run workflow: task agents ~15 MB/min, leading to memory file fetch timeouts and re-run loops — 2026-07-30
- [#45943](https://github.com/github/gh-aw/issues/45943) feat(safe-outputs): expose `version` and `run-id` as top-level fields for workflow self-reference — 2026-07-17
- [#45855](https://github.com/github/gh-aw/issues/45855) feat: support session-scoped GitHub tokens (time-bounded, repo-scoped, task-specific) for remote CI/CD and cloud deployments — 2026-07-16
- [#44533](https://github.com/github/gh-aw/issues/44533) feat(workflow/dispatch): add event_number field to aid external dispatcher debugging — 2026-07-17

### @arezero (6 issues)
- [#47066](https://github.com/github/gh-aw/issues/47066) tool_requests table in session state should expose call_id for async result retrieval — 2026-07-22
- [#46974](https://github.com/github/gh-aw/issues/46974) feat: make tool-deny audit telemetry available in OTEL_ENDPOINT (not just action output) — 2026-07-21
- [#45857](https://github.com/github/gh-aw/issues/45857) feat: integrate OpenTelemetry correlationIds for distributed tracing across CI/CD fork-joins and cloud deployments — 2026-07-16

### ⚠️ Attribution Candidates Need Review

The following community issues were closed during this period but could not be automatically linked to a specific merged PR. Please verify whether they should be credited:

### @pelikhan

- [#57520](https://github.com/github/gh-aw/issues/57520) Recreate the Dreaming task router as a repository skill — 2026-09-01

### @silambarasan

- [#55516](https://github.com/github/gh-aw/issues/55516) GH_AW_GITHUB_TOKEN secret not propagated to safeoutputs MCP container in agent job — 2026-08-25
