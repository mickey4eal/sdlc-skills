---
name: claim-audit
description: Read-only check that every factual claim in a piece of writing is backed by evidence — list the sources, pull out each claim, find the file and line that proves it, mark it supported, too strong, wrong or unproven, and draft a true replacement that adds no new facts. Use before publishing or reviewing a portfolio, CV, case study, README, architecture diagram, release note, proposal or any text drafted by AI, and as the first step of sdlc:persona-review. Not for code correctness (use sdlc:code-review).
argument-hint: "[path | URL | document]"
---

# Audit Claims Against Evidence

Check that writing says only what the evidence supports. Read-only: this skill
produces a report. Approved corrections are made afterwards. Follow every rule
in `[workspace]\CLAUDE.md`. Best run in `Mode: analysis`.

> **Workspace.** `[workspace]` below is the workspace root named in
> `.claude/sdlc.md`: look in the current project, then its parent folders,
> then `~/.claude/sdlc.md`. If none exists, stop and offer
> `/sdlc:setup-workspace`.

## Before starting
1. Read `[workspace]\CLAUDE.md` if not already read this session.
2. If a repo is involved, read its `bootstrap.md`.
3. If a ticket id is known, read `[workspace]\tasks\[ticket-id]\` if it
   exists.

## Inputs required from the human
- The text to audit, and who will read it.
- Every source of truth: repositories, CVs, contracts, test reports.
- Which source wins when two disagree.
- Anything that must not be opened, such as secrets or personal files.

Ask for any that are missing before Step 1.

## Step 1 — List the sources
For each repository, record the exact commit. If the text links to a public
copy, audit the **public** default branch, not the local folder. List
uncommitted work separately; readers cannot see it.

| Source | Version or commit | Public? | Covers |
|---|---|---|---|

If two sources disagree, stop and ask which is right. Do not choose.
Wait for approval of the list.

## Step 2 — Pull out the claims
Read all of it: body text, labels, diagrams, captions, code samples, link text,
page descriptions and downloads. Give each checkable statement an ID (`C-1`…).
Leave out opinions and plans that are clearly labelled as plans.

Look hardest at:
- numbers, dates, job titles and employer names
- "always", "never", "every", "all"
- "tested", "verified", "deployed", "secure", "in production"
- strong verbs: led, built, designed, enforces
- links that promise something at the other end

## Step 3 — Check each claim
Find the evidence yourself. A README, plan or code comment shows intent. It
does not prove that something was built, tested or run. A test file proves a
test exists, not that it passes.

| ID | Exact text | Where | Evidence (file:line @ commit) | Result |
|---|---|---|---|---|

Results:
- **Supported**: the evidence says the same thing.
- **Too strong**: partly true.
- **Wrong**: the evidence says otherwise.
- **Unproven**: no evidence found. Say where you looked.
- **Owner only**: only a person can confirm it.

Recount every number. Never open, quote or copy a secret. Report only that one
exists and where.

## Step 4 — Draft corrections
For every claim that is not Supported or Owner only, give replacement text.
- Add no new facts. Prefer true but smaller over impressive.
- Keep the writer's voice.
- If the text cannot be made true by rewording, suggest removing it.
- If the thing described should change instead, such as a missing repository
  file, list it as an action for its owner.

| ID | Replacement text or action | Who must approve |
|---|---|---|

## Step 5 — Human decides
Present results with wrong claims first, then too strong, then unproven. List
Owner only questions separately. Wait for a decision on each.

Save the report as `claim-audit.md` in the task folder, or in the folder the
human names. After corrections are applied, search for the old wording. It
must be gone everywhere, including diagrams and page descriptions.

## Completion
Summarise: claims checked, number per result, corrections accepted and
rejected, open owner questions, secrets found (location only), and anything not
checked. Suggest recording the audited commits beside the text, so a later
audit can start from what changed.
