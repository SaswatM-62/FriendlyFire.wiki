The [FriendlyFire project board](https://github.com/users/SaswatM-62/projects/3) is where we track who is doing what. The [Backlog](Backlog) page explains what each story means; the board says where it stands.

## Views

| View | Use it for |
|---|---|
| **Sprint 1** … **Sprint 4** | One board per sprint, with its stories by status. Use this week's sprint day to day |
| **Prioritized backlog** | Everything not done, grouped by priority |
| **Roadmap** | Sprints on a timeline, grouped by feature |
| **In review** | Pull requests waiting for Saswat |
| **My items** | Your open stories |

## Fields

| Field | Values |
|---|---|
| **Status** | Backlog → Ready → In progress → In review → Done |
| **Iteration** | Sprint 1–4, one week each (empty = after the demo) |
| **Size** | **S** about 2 h · **M** about 4 h · **L** about 8 h (split it if it grows) |
| **Priority** | **P1** core path, do first · **P2** must-have · **P3** polish, do last |
| **Feature** | F0 Setup … F6 Launch |

The F0–F6 issues are parents that group the stories. Don't assign them or move them; their progress bar fills as stories close.

## Picking up a story

1. Open this week's sprint view (**Sprint 1**–**Sprint 4**) and take the top **Ready** story with the highest priority (P1 first). Check its **Blocked by** list on the issue: if a blocker isn't Done, pick another.
2. **Assign yourself** and move it to **In progress**. Have **at most two** stories in progress at a time.
3. Branch from `main` named after the story, e.g. `ff-503-home-page`.
4. Open a pull request (a draft is fine early) with **`Closes #<issue number>`** in the description. That links the PR, and the board moves the story to **In review** on its own.
5. When CI (`ci-ok`) is green and Saswat approves, **squash merge**. The issue closes and the story moves to **Done** on its own.

Check the story's **Definition of Done** on the [Backlog](Backlog) page before asking for review: tests, green CI, `TODO(ff)` comments removed, docs updated.

## What moves on its own

| When | The board does |
|---|---|
| An issue is opened in the repo | Adds it to the board in **Backlog** |
| A PR that closes an issue is opened | Moves the issue to **In review** |
| The PR is merged or the issue is closed | Moves it to **Done** |
| An issue is reopened | Moves it to **In progress** |
| An item has been Done for 2 weeks | Archives it |

Everything else (assigning, **Ready → In progress**, setting fields on new issues) is done by hand.

## When things go off plan

- **Stuck for more than a day?** Comment on the issue with what's blocking you and post in the team channel. Leave it **In progress** with your name on it.
- **Can't finish it?** Unassign yourself, move it back to **Ready** and comment on how far you got (link your branch).
- **Story turning out bigger than L?** Ask Saswat to split it before carrying on.
- **Found new work?** Open an issue with a clear title, then set **Size**, **Priority** and **Feature** on the board. Saswat decides the sprint; leave **Iteration** empty.
- **Sprint running over?** Stories labelled `cut-line` drop first. Unfinished stories move to the next sprint at the sprint review.

## Sprint rhythm

- **Monday:** the new sprint starts. Saswat moves its stories from Backlog to **Ready**. Also sprint review. Demo what's Done, then move the leftovers.
- **During the week:** keep your cards current. The board is the status update, so nobody has to ask.