# Delivery, sessions, and recovery

Read this when part of the work leaves the current chat, two slices run at once, or a run has to be resumed. Use the project's existing records and tools.

## Roles

| Role | Owns and returns |
| --- | --- |
| Plan | The owner conversation, route, decisions, acceptance tests, assignment prompts, merges, and run record. |
| Implement | One candidate inside its assignment. Returns the exact revision, changed files, check results, and doubts. Updates the docs its behavior changes affect. |
| Review | A fresh, independent look at the exact candidate. Returns a verdict and findings with expected behavior, observed behavior, and a way to reproduce each. Leaves fixes to Implement. |

One role can bring in helpers for independent questions. The role that starts a helper owns its result and checks it before relying on it.

## Choose where work runs

| Place | Fits | Example |
| --- | --- | --- |
| This chat | Direct work, and scoped work Plan can finish while still talking to the owner | Fix a bug with a known cause |
| Subagent | An independent question or bounded build whose result returns to Plan | Trace how the source handles permissions |
| New session | A Full slice that needs its own context, runs long, or that the owner may want to open and steer | Build the export slice from the spec |

Plan starts each new session itself with a complete [assignment prompt](handoff-prompt.md), using the host's session or thread control. A request for Factory to deliver Full work covers starting its Implement and Review sessions. If the host needs the owner to start or approve a session, give them the ready prompt and ask once. If the host has no session control, use a subagent with the same prompt. Record each session's real identifier, branch, and worktree.

## Choose the model

Set the model when starting each helper or session, and follow any choice the owner made. The examples are current in December 2026. Use the nearest equivalent on another host.

| Work | Model | Example |
| --- | --- | --- |
| Lists, searches, summaries, checks a script can confirm | Light | Haiku 5.5 |
| Tracing a source area, the cold check of a plan, building a slice behind fixed tests, ordinary Review | Medium | Sonnet 5.6 |
| Plan, shared design, unclear failures, slices on the risk list | Strong | Opus 5.6 |
| A hard design that a strong model could not settle | Strongest available | Fable 5.2 |

A smaller model with a fresh view and pointed questions often finds what the author missed, so use one for ordinary Review. For a change on the risk list, Plan or another strong model also confirms the verdict. After two failed attempts, move one step up. When the same mistake returns, correct the assignment or the shared rule as well as the code.

## Two writers, continuous merging

1. Settle anything the slices share, such as a schema, an API shape, or a component, and merge it first.
2. Start at most two writers. Each has its own branch, worktree, and set of files. Give overlapping files to one writer and schedule the slices in order.
3. When a slice returns, Plan checks its evidence against the acceptance tests at the exact candidate. Add Review if the slice is on the risk list in the [Factory skill](../SKILL.md).
4. Confirm that the merge is granted and that main has not moved in a way that affects the slice. Merge it. Rerun the acceptance tests and project checks on main.
5. Read that result before doing anything else. Do not put the next merge or the owner update in the same script, because it would run even after a failure. If main fails, stop further merges, then repair or revert that slice before anything else lands.
6. Bring the new main into the other writer's branch, and tell that writer what changed.
7. Send the owner the slice update, record the state, and start the next ready slice.

With one writer, follow the same steps without the second branch. Read-only helpers do not count as writers. Remove a worktree after its work is merged and nothing uncommitted remains in it.

## Steer workers

Ask workers to report early when evidence breaks an assumption, a shared contract must change, the work is blocked, or a clearly better way to meet the intent appears. Plan checks the evidence, then tells the worker to continue, narrow the question, change direction, or stop. Hold the slices that depend on an unsettled contract and keep the others moving. When a worker finishes under old instructions, recheck the parts the new instruction affects.

Hosts differ in whether a running worker can receive messages. Where only the final result returns, give shorter assignments and send corrections with the next one. Confirm that a message arrived before relying on it.

After two failed repair attempts on the same problem, stop repeating. Investigate the cause afresh, use a stronger model, or bring the owner the choice.

## Move from one step to the next

- **Plan to Implement.** The scope is settled, the acceptance tests exist and fail on the base for the right reason, and any pictures are approved.
- **Implement to merge.** Acceptance tests and project checks pass at the exact candidate. Review has passed if the risk list calls for it. A changed candidate needs its affected checks again, and a changed intent goes back to Plan.
- **Merge to done.** The combined result works on main through its real entry point. A merge, a published pull request, and a deployment are different endpoints. Report the one that happened.

## Resume or stop

Keep one run record in the place the project already uses for such records, outside temporary worktrees. It holds the owner's words, route, spec revision, grants, decisions, approved pictures, slice list with status, sessions with their branches, evidence, and next action.

Before starting a session, merging, or any external write, record what is about to happen. Record the result afterward. On resume, compare the record with Git and the actual sessions before repeating anything uncertain, run a quick check that main still works, and take the next unfinished slice. On pause, start nothing new, confirm that writers have stopped, and report where the work stands.
