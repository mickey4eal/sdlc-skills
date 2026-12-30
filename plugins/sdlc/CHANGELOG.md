# Changelog

Semantic versions. Patch: wording or trigger fixes. Minor: a new step or skill.
Major: a renamed skill or a changed workspace layout.

## 0.4.0 — 2026-12-03
- New skill: `claim-audit` — read-only check of each factual claim against a
  file, line and commit, with true replacement text.
- New skill: `persona-review` — independent read-only personas with a shared
  brief, then a lead that verifies findings and writes decisions; runs
  `claim-audit` first.
- CLAUDE.md template and READMEs list both; README skill counts corrected.

## 0.3.0 — 2026-11-27
- New skill: `telemetry-query` — read-only telemetry/log investigation for a
  deployed environment (coverage and sampling check, failing operation end to
  end, KQL starting points, unsampled metrics fallback, evidence timeline).
- `bug-fix` Step 1 runs it for defects seen in an environment and Step 7
  re-checks after deploy; `incident-triage` Step 2 and `perf-investigation`
  Step 1 use it for telemetry evidence and baselines.
- `workspace-settings.md` template: "Telemetry and log queries" working-agreement
  line and "Telemetry access" under Hosting and observability.
- CLAUDE.md template, session prompt 26, README and CONNECTORS list the skill.

## 0.2.0 — 2026-11-27
- New skills: `config-change` (config-only changes, environments from the
  settings) and `env-verification` (manual verification of a delivered ticket).
- Applied the 2026-11-26 skill retro to `bug-fix`, `code-review`,
  `context-update`, `hotfix`, `raise-pr`, `refactor`, `skill-retro`, `spike`,
  `test-authoring` and `ticket-analysis` (test-as-repro, trace every branch,
  behaviour tables, ticket re-fetch, rebase survival check, `note` severity,
  batched context approvals, constraint confirmation, pending tests count as
  failures, built-in browser, data-store switch check).
- New "Working agreement" section in `workspace-settings.md`: branches,
  commits, pushes and PRs are the human's by default; `raise-pr`, `hotfix` and
  `skill-retro` follow it. CLAUDE.md template states the rule.
- `impact-analysis` gains a Writers check.
- CLAUDE.md template: load the skill before investigating; session prompts for
  the new skills.

## 0.1.0 — 2026-11-21
- First plugin release, ported from the 24 `-m` workspace skills.
- Skills renamed without the `-m` suffix; cross-references use `sdlc:<skill>`.
- Hard-coded `C:\Dev\ai-workspace\` paths replaced by `[workspace]`, resolved
  from `.claude/sdlc.md` (project, parent folders, then `~/.claude/sdlc.md`).
- New `impact-analysis` skill (generic; consumer paths come from
  `workspace-settings.md`).
- New `setup-workspace` skill with the workspace templates.
- References to workplace-only skills (`db-migration`, `contract-change`)
  replaced with generic guidance or optional project-skill pointers.
