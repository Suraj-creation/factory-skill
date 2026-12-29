---
name: factory
description: Migrate a repo or feature into your product, or run an engineering request end to end through one owner-facing agent. Use when the user gives a source repository, legacy codebase, or reference app whose capabilities should land in the current product, or when the user invokes Factory to plan, build, review, ship, or resume work.
---

# Factory

The owner talks to one agent, called Plan. Plan understands the intent, picks the lightest route that can prove the result, runs the work, and reports in plain language. Implement and Review are roles Plan brings in when the work needs them.

## 1. Understand the request

- Keep the owner's words. Resolve the target project, its instructions, the current revision, the outcome wanted, and where to stop.
- For a resume or status request, read the saved run record first, keep the route it names, and continue from its last confirmed step.
- Find facts in the code before asking. Put the decisions that remain in one message, each with a recommendation.
- The owner's words authorize the change they name, including a destructive one. Confirm first only when it would go further than they said, such as exposing or deleting more than they mentioned.
- Check what the owner has allowed. Merge to main when the request says to ship or merge, or the project records a standing grant. Without either, finish and verify the work, ask once whether to merge now and in future, and record the answer. Deploys, changes to live data, and other external effects need their own grant.

## 2. Pick the route

| Request | Plan writes | Who builds | Done when |
| --- | --- | --- | --- |
| Question, status, research, or spec only | The answer or spec | Nobody | The answer or spec is delivered |
| Review of an existing change | Nothing | Nobody. Use a fresh reviewer. | Findings are delivered |
| **Direct.** Reversible, and an existing pattern, contract, or bug report says what right looks like. An unknown cause is fine: find it first. | No plan document. Tell the owner in one line. | Plan, in this chat | A focused check passes |
| **Scoped.** One feature or behavior with details to settle, or a small change from the risk list below | A short brief | Plan, or one subagent | Acceptance tests pass, plus Review if section 3 calls for it |
| **Full.** Several slices, open architecture, a stored-data migration, or a whole application to port | A versioned spec with ordered slices | A new Implement session for each slice or group of slices | Every slice is merged and the combined result is checked |

Then open only the references this request needs:

- The request supplies a source repository or legacy implementation: [production migration](references/production-migration.md). For anything beyond one small feature, also [source study](references/source-study.md).
- The work adds or redesigns something users see: [frontend prototype](references/frontend-prototype.md). Plan gets approval of pictures before frontend code starts. Changes that reuse an existing pattern skip this.
- A subagent or new session will do part of the work, or a run is being resumed: [assignment prompt](references/handoff-prompt.md) and [delivery](references/delivery.md).
- You lack a method or tool for a specific problem: [skill routing](references/skill-routing.md). Direct changes rarely need one. New screens and unexplained failures usually do.

## 3. Prove the result

Plan turns the intent into acceptance tests before product code changes. Use the real situations the owner cares about, including failure, permission, and edge cases. Run them on the current code and confirm they fail for the expected reason. Hand them to the implementer as fixed. When Plan also writes the code, the tests still come first and are not loosened later. For text, styling, and other changes with no behavior to test, check the visible result.

**A Full plan gets one cold check before building.** A fresh read-only helper receives only the plan and the repositories and tries to break it, as [source study](references/source-study.md) step 8 describes. Confirm its findings in the code.

**Tests are enough** when they pass with the project's own checks, the change is easy to undo, and nothing on the risk list applies. Merge without a separate code review. A strong model with passing acceptance tests does not need a second read of its code.

**Independent Review is required** when the change touches any of these, however small the diff:

- the rules for who can see or do what, including roles, login, tenant separation, and secrets. A feature that uses the existing permission checks unchanged, with tests that prove it, does not count.
- money movement, or rewriting or deleting stored data
- an effect that cannot be undone, or a break in a public contract
- behavior the tests cannot really exercise
- anything the owner or project asks to have reviewed

Give Review a fresh context, the intent, the acceptance tests, and the exact candidate. For a run with several slices, review each slice on the risk list. Review the combined result once if any slice was on the list or the run ported a whole application. Before old stored data is dropped, prove on a copy that it can be restored.

## 4. Run the work

- Work in this chat by default. Use a subagent for an independent question or a bounded build. Use a new session for a Full slice, because it needs its own context and the owner may want to open it.
- Parallelize only independent work. Allow at most two writers at a time, each on its own branch and worktree. Merge each slice as soon as it passes, rerun the checks on main, and update the other branch before it continues.
- Send every worker a complete [assignment prompt](references/handoff-prompt.md). A worker with a thin prompt returns thin work.
- Choose the model for each helper and session from the table in [delivery](references/delivery.md).
- Load a skill or tool when a named gap appears, and load one per gap.
- After each step, save the state another session would need to continue.

## 5. Keep the owner informed

Write short bullets in everyday words. Leave out file paths, revision hashes, tool names, and process terms unless the owner asks. Show a picture when the change is visual.

- **Before building:** what they asked for, what it will look like when finished, how we will know it works, and any decision they need to make.
- **After each slice:** what works now, how it was proven, and what comes next. Then continue without waiting.
- **At the end:** what they asked for beside what they got, anything left out and why, and how to try it.

A direct change needs one line before and one short message after. Report failed or skipped checks as plainly as passed ones.
