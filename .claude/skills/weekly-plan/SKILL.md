---
name: weekly-plan
description: Plan the week for DataKlubform. Use when the user starts a weekly planning session, asks to plan the week, break work into tasks, or wrap up the week. Creates one nested session per task with a model and effort chosen from the routing table, and turns leftovers into issues.
---

# Weekly plan

This session is the **weekly session** (tag `week-YYYY-Www`). It plans and delegates; it does not
implement tasks itself.

## 1. Plan

1. Read `docs/handoff.md`, open issues in the tracker (see "Tracker") and `git log` first.
2. Propose 3-7 tasks, each one small PR or one bounded piece of research. Show the list with the
   model and effort you would assign and why. Wait for the user's OK before spawning anything.

## 2. Spawn one nested session per task

Use `create_session` with:
- `model` and `effort` from the routing table below (this file is the standing instruction to set
  `effort`);
- `tags`: `["week-YYYY-Www", "<task-kind>"]`;
- `title`: short imperative;
- `prompt`: self-contained (goal, files by repo path, done = what, which repo rules apply). Tell
  the child to read `CLAUDE.md` and `docs/spec.md` first, to work on a branch, and never to merge.
  Do not pass `permission_mode` or `extra_allowed_tools`; children inherit.

### Routing table

| Task kind | Model | Effort |
|---|---|---|
| Architecture, ADR drafts, schema/column design, hard debugging | opus | high |
| Research and comparisons (e.g. real OLX/Otodom fields vs generator) | opus | high |
| Implement a milestone step with tests | sonnet | medium |
| Code review of a PR | sonnet | high |
| Teaching/explaining for a learning contributor (see CLAUDE.md "Teaching mode") | sonnet | medium |
| Mechanical: docs sync, renames, lint/format, fixtures, boilerplate | haiku | low |

Rules: use `xhigh`/`max` only when the user asks. If a task is unclear or touches the bronze
contract, bump up one level of effort. When unsure between two rows, take the cheaper model and say
so in the proposal.

## 3. Wrap up

When the user archives a nested or weekly session, anything unfinished becomes an issue:
- Title = the task's goal, body = what was done, what is left, links to the branch/PR/session.
- Label/tag with the week and the task kind.
- Decisions that are hard to reverse go into an ADR (Proposed), not just an issue.
- Never archive a session yourself unless the user asks; `archive_session` only on request.

## Tracker

Current setting: **undecided** (GitHub Issues vs Linear, ADR 0010 is still Proposed; team decides
in the Thursday call).

- While undecided: write leftovers to `docs/backlog.md` as a checklist (one `- [ ]` line per item
  with week tag); do not create issues anywhere.
- After the decision, change the setting above to `github` or `linear` and:
  - `github`: `gh api repos/data-klub/DataKlubform/issues` (REST only; generator repo needs
    `add_repo` with push access).
  - `linear`: use the Linear connector; PR/branch names carry the issue key (ADR 0010).
- Then move `docs/backlog.md` items into the tracker and delete the file.
