# Issue tracker: GitHub

Issues and specs for this repo live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`. Use a heredoc for multi-line bodies.
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments --jq '[.[] | {number, title, body, labels: [.labels[].name], comments: [.comments[].body]}]'` with appropriate `--label` and `--state` filters.
- **Make an issue a sub-issue of a parent**: `gh issue create --parent <parent> ...`, or `gh issue edit <parent> --add-sub-issue <child>` afterwards (`gh` 2.94+). Older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>` (database id, as in **Blocking** below). Without sub-issues, put `Part of #<parent>` at the top of the child body.
- **Comment on an issue**: `gh issue comment <number> --body "..."`
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`
- **Close**: `gh issue close <number> --comment "..."`

Infer the repo from `git remote -v`; `gh` does this automatically when run inside a clone.

## Bulk ticket creation

`/to-tickets` creates a set of interdependent issues in one run. GitHub's API is occasionally flaky (transient `TLS handshake timeout` on `gh issue create`), so a naive loop can leave a half-created set that's awkward to resume. Create the set with this pattern:

- **Topological order.** Create blockers before the tickets they block, so each ticket's `blocked_by` edge can reference an issue number that already exists. Capture each returned number (`gh issue create … | grep -oE '[0-9]+$'`) and feed it into later tickets.
- **Retry transient failures.** Wrap `gh issue create` in a 2–3 attempt retry with a short sleep; a single TLS/network blip shouldn't abort the batch.
- **Stay idempotent.** Before creating, list existing titles (`gh issue list --state open --json title`) and skip any already present, so a re-run after a partial failure resumes rather than duplicates.

**Blocking edges are native dependencies, not prose.** Record each ticket's dependencies with GitHub's native issue dependencies (the canonical form in **Blocking** under **Wayfinding operations**), so the frontier query can see them — a `## Blocked by` body section alone is invisible to tooling and makes every ticket look startable:

```sh
# child is blocked by blocker; issue_id is the BLOCKER's numeric database id
blocker_id=$(gh api repos/<owner>/<repo>/issues/<blocker> --jq .id)
gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=$blocker_id
```

A human-readable `## Blocked by` list may accompany the native edges, but the native edge is the source of truth.

## Label vocabulary

The labels the engineering skills apply. This is the source of truth for their names, colours, and descriptions — create any that are missing with the exact values below so colours and wording don't drift across runs. A skill that needs a label should expect it to already exist; create it here rather than inventing one ad hoc.

| Label | Colour | Description | Applied by |
|---|---|---|---|
| `ready-for-agent` | `0e8a16` | Spec is ready for an agent to implement | `/to-spec`, `/triage` |
| `wayfinder:map` | `5319e7` | The wayfinder map issue (Notes / Decisions-so-far / Fog) | `/wayfinder` |
| `wayfinder:research` | `1d76db` | Wayfinder child ticket: research | `/wayfinder` |
| `wayfinder:prototype` | `1d76db` | Wayfinder child ticket: prototype | `/wayfinder` |
| `wayfinder:grilling` | `1d76db` | Wayfinder child ticket: grilling | `/wayfinder` |
| `wayfinder:task` | `1d76db` | Wayfinder child ticket: task | `/wayfinder` |

Provision all of them at once (idempotent — `--force` updates an existing label to match):

```sh
gh label create "ready-for-agent"     --color 0e8a16 --description "Spec is ready for an agent to implement" --force
gh label create "wayfinder:map"        --color 5319e7 --description "The wayfinder map issue (Notes / Decisions-so-far / Fog)" --force
gh label create "wayfinder:research"   --color 1d76db --description "Wayfinder child ticket: research" --force
gh label create "wayfinder:prototype"  --color 1d76db --description "Wayfinder child ticket: prototype" --force
gh label create "wayfinder:grilling"   --color 1d76db --description "Wayfinder child ticket: grilling" --force
gh label create "wayfinder:task"       --color 1d76db --description "Wayfinder child ticket: task" --force
```

## Pull requests as a triage surface

**PRs as a request surface: no.** _(Set to `yes` if this repo treats external PRs as feature requests; `/triage` reads this flag.)_

When set to `yes`, PRs run through the same labels and states as issues, using the `gh pr` equivalents:

- **Read a PR**: `gh pr view <number> --comments` and `gh pr diff <number>` for the diff.
- **List external PRs for triage**: `gh api --paginate 'repos/{owner}/{repo}/pulls?state=open' --jq '.[] | select(.author_association | IN("OWNER","MEMBER","COLLABORATOR") | not) | {number, title, author: .user.login, author_association, labels: [.labels[].name]}'`.
- **Comment / label / close**: `gh pr comment`, `gh pr edit --add-label`/`--remove-label`, `gh pr close`.

GitHub shares one number space across issues and PRs, so a bare `#42` may be either: resolve with `gh pr view 42` and fall back to `gh issue view 42`.

## When a skill says "publish to the issue tracker"

Create a GitHub issue.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a single issue with **child** issues as tickets.

- **Map**: a single issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body. `gh issue create --label wayfinder:map`.
- **Child ticket**: an issue linked to the map as a GitHub sub-issue (see **Make an issue a sub-issue of a parent**). Where sub-issues aren't enabled, add the child to a task list in the map body and put `Part of #<map>` at the top of the child body. Labels: `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: GitHub's **native issue dependencies**, the canonical, UI-visible representation. Add an edge with `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`, where `<blocker-db-id>` is the blocker's numeric **database id** (`gh api repos/<owner>/<repo>/issues/<n> --jq .id`, _not_ the `#number` or `node_id`). GitHub reports `issue_dependencies_summary.blocked_by` (open blockers only, the live gate). Where dependencies aren't available, fall back to a `Blocked by: #<n>, #<n>` line at the top of the child body. A ticket is unblocked when every blocker is closed.
- **Frontier query**: list the map's open children (`gh issue list --state open`, scoped to the map's sub-issues / task list), drop any with an open blocker (`issue_dependencies_summary.blocked_by > 0`, or an open issue in the `Blocked by` line) or an assignee; first in map order wins.
- **Claim**: `gh issue edit <n> --add-assignee @me`, the session's first write.
- **Resolve**: `gh issue comment <n> --body "<answer>"`, then `gh issue close <n>`, then append a context pointer (gist + link) to the map's Decisions-so-far.
