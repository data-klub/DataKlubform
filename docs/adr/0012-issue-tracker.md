# 0012: Where issues live: GitHub Issues or Linear

- **Status:** Proposed (for the team call on Thursday 2026-12-17)
- **Date:** 2026-12-13

## Context

ADR 0010 (Proposed, 2026-11-25) put tasks in Linear with one Linear team per repo. Since then
three things changed:

- **There are three repos, not two:** `DataKlubform`, `house-prices-generator` and
  `databricks-jobs` (added 2026-11-26).
- **Claude weekly sessions** now plan the week and spawn one session per task. Anything unfinished
  at wrap-up becomes an issue (the `weekly-plan` skill, on the unmerged branch
  `claude/wonderful-noether-8qb373`). Until the tracker is decided, those leftovers go to a
  temporary `docs/backlog.md` (same branch).
- **People will join later.** ADR 0007 (Accepted) says anything people need to find later lives
  in GitHub, and Discord is for conversation.

0010 was never accepted, so the question is open again. This ADR lays out the options for the
call and leaves 0010 untouched. Whichever option wins, 0012 supersedes 0010.

Facts checked on 2026-12-13 (pricing pages change, so recheck before the call):

- Linear Free: $0, unlimited members, **2 teams**, **250 issues**. Archived issues don't count
  toward the 250. Past the limit, nobody can create new issues until issues are archived or the
  plan is upgraded. Basic is $10 per user per month (5 teams, unlimited issues).
- GitHub Free (organization): unlimited issues and organization-level Projects, which can hold
  issues from every repo in the org. A Project gets only **1 auto-add workflow** on the Free plan,
  and each workflow watches one repo.
- `DataKlubform` is public, so anyone can read its issues without an account.

## Options

1. **GitHub Issues with one org-level Project (board) for all three repos**
   - **For:**
     - Issues sit next to the code, PRs and ADRs, so ADR 0007 covers them with no exception.
     - No limit and no cost. No extra account: everyone already needs GitHub.
     - Closing on merge is built in. `Fixes #12` closes an issue in the same repo, and
       `Fixes data-klub/house-prices-generator#4` closes one in another repo. The issue's
       Development panel shows the branch and PR.
     - Late joiners see issues, linked PRs and comments in one place. In the public repo that
       works without an invite.
     - Discord: a GitHub webhook can post to a Discord channel directly (Discord accepts GitHub
       webhooks at `<discord webhook URL>/github`), so no bridge service is needed.
     - Claude sessions already create issues with `gh api repos/.../issues` (REST). For the
       other two repos, a session first needs `add_repo` with push access.
     - Learning value: issues, labels, milestones, closing keywords and Projects are what most
       open-source projects and many companies use day to day.
   - **Against:**
     - Planning is slower and less pleasant than in Linear. Triage, cycles and keyboard flow are
       weaker.
     - The free auto-add workflow covers one repo. Issues in the other two repos have to be added
       to the board by hand, through an issue template that names the Project, or by a GitHub
       Action that needs a token stored as a secret.
     - Claude sessions can create issues through REST. Adding them to a Project has mostly gone
       through GraphQL, which these sessions can't use, so the board step may stay manual or
       depend on auto-add. Test this before relying on it.
     - It is split by repo. Each repo has its own issue list, and only the Project shows them
       together.

2. **Linear Free plan (0010, adjusted for three repos)**
   - **For:**
     - Fast and pleasant to use: cycles, triage, keyboard-driven, good for weekly planning.
     - One place for all repos and unlimited members.
     - The GitHub integration links a PR through the issue key in the branch name or title
       (`DK-12`) or through `Fixes DK-12`. It moves the issue to In Progress when the PR opens and
       to Done on merge, across all connected repos.
     - The team has already started using it, so nothing has to move.
     - Learning value: Linear is common in startups and teaches a cycle-based planning workflow.
   - **Against:**
     - **2 teams for 3 repos:** "one team per repo" (0010) doesn't fit the free plan. The
       workaround is one team for everything with a `repo:` label per repo, or two teams with
       `databricks-jobs` under the pipeline team.
     - **250-issue cap:** weekly Claude sessions add issues every week. Leftovers, research notes
       and milestone splits use up the cap faster than human-only planning. Staying under it
       means archiving regularly, and when the cap is reached, creating issues is blocked.
     - **Another account:** every member and late joiner needs an invite to read the task
       history. ADR 0007 keeps durable knowledge in GitHub, so Linear would be an exception to it
       (0010 already says decisions in Linear comments still need an ADR).
     - **Discord:** Linear's Discord integration creates and searches issues from Discord. Posting
       Linear updates into a channel needs a third-party bridge (Zapier, Pipedream or a
       self-hosted webhook forwarder).
     - **Claude sessions** need a Linear connector authorized in each environment that runs the
       weekly session. Without one they can't write issues and fall back to `docs/backlog.md`.
     - Exporting later is possible (CSV or API), but the history stays outside the repo.

3. **Hybrid: Linear for planning, synced with GitHub Issues**

   Linear can sync issues with a GitHub repo, so tasks are visible in both places. This keeps the
   Linear workflow and puts a copy of the history in GitHub. However, it adds a second source of
   truth and sync rules to learn. It is subject to the same 2-team and 250-issue limits, and it is
   unclear which plans include the sync. It is rejected unless the team strongly wants Linear and
   GitHub-visible history at once.

4. **Jira (rejected in 0010, kept for the record)**

   Jira is the industry standard, but it is heavy for a small learning group and is one more
   account. It has no advantage here that options 1 and 2 don't already give.

5. **Only `docs/backlog.md` (today's stopgap)**

   A Markdown checklist in the repo has no account, no limit and works with Claude. It has no
   assignees, no linking or closing on merge and no board, and every change needs a PR. It is
   fine as a stopgap but not as the tracker.

## Decision

Not decided. The team chooses between option 1 and option 2 on Thursday 2026-12-17. Until then the
weekly sessions keep writing leftovers to `docs/backlog.md`.

## Consequences

### If option 1 (GitHub Issues + org Project) is chosen

- Create one org-level Project ("DataKlubform board") with a `repo` field or labels. Turn on
  auto-add for `DataKlubform`. Add issues from the other repos by hand, or with an issue template
  that names the Project.
- Shared labels in all three repos: `kind:*` (same list as the weekly-plan routing table),
  `week-YYYY-Www`, `good first issue`.
- PRs use `Fixes #N` or `Fixes data-klub/<repo>#N`. Issue keys in branch names are no longer
  needed.
- Add a GitHub webhook to the Discord channel for issues and PRs (optional).
- Move the existing Linear issues across (Linear export to CSV, then create the issues by script
  or by hand), then close the Linear workspace or leave it read-only.

### If option 2 (Linear) is chosen

- Fix the team layout for the free plan: either one team with `repo:` labels, or two teams
  (pipeline + generator) with `databricks-jobs` under the pipeline team. Record which one.
- Make archiving a habit (auto-archive done issues, for example after 1 month) and check the
  issue count at each weekly wrap-up. Agree in advance what happens at about 200 issues: archive
  harder, or move to option 1. Upgrading costs money, which goes against "everything is free" in the README.
- Connect the Linear connector in the environment that runs the weekly Claude session, so
  leftovers go straight to Linear.
- Decide whether Linear updates should reach Discord. If they should, pick and set up a bridge.
- Late joiners need an invite on day one. Say so in the README.

### Follow-ups in either case (not done in this PR)

| File | Option 1: GitHub Issues | Option 2: Linear |
|---|---|---|
| `docs/adr/0010-linear-for-tasks.md` | Status → "Superseded by 0012" | Status → "Superseded by 0012" |
| `README.md` "How we work" | "Tasks" bullet: GitHub Issues and the org board, link to the board. "Where to start": PR says `Fixes #N` | "Tasks" bullet: keep Linear, fix "one team per repo", link 0012. "Where to start": unchanged |
| `docs/handoff.md` | "Since then" 2026-11-25 line, Decisions row (0012), "How to work": open issues are on the board | Same lines: note the team layout and the 250 cap. Add the cap to "Traps" |
| `CLAUDE.md` | "Weekly planning" section (once that branch is merged): leftovers become GitHub issues | Same section: leftovers become Linear issues through the connector |
| `.claude/skills/weekly-plan/SKILL.md` "Tracker" | Setting → `github`. List the three repos, labels and `add_repo` push access for the two sibling repos. Say how issues get onto the board | Setting → `linear`. Name the team(s) and labels, add the issue-count check at wrap-up, keep the `docs/backlog.md` fallback if the connector is missing |
| `docs/backlog.md` | Create one issue per line with its week and kind labels, then delete the file | Create one Linear issue per line, then delete the file |
| Sibling repos (`house-prices-generator`, `databricks-jobs`) | Same labels and PR convention, link the board from their READMEs | Link the Linear team from their READMEs |

The skill and the backlog file are on the unmerged branch `claude/wonderful-noether-8qb373`.
Merge that branch first, or fold these follow-ups into it.

### Note: recommendation (for discussion, not a decision)

**Option 1, GitHub Issues with one org Project.** Two facts weigh most:

- Three repos don't fit Linear Free's two teams.
- Weekly Claude sessions will keep adding issues against a 250-issue cap.

Option 1 also follows ADR 0007: late joiners find tasks, PRs and decisions in one public place
with no invite, and Claude sessions can already write there. The cost is a less pleasant planning
experience and some manual board upkeep for the two sibling repos.

If the team values Linear's planning flow more than that, option 2 works too, as long as the team
layout and the archiving habit above are agreed on the same call.
