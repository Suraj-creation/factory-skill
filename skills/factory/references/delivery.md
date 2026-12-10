# Delivery, handoffs, and recovery

Use the project's existing records and tools. The roles are responsibilities that can run in one harness or in separate sessions. The known project, accepted intent, and the actual tools available govern the route.

## Role boundaries

| Role | Assignment and return |
| --- | --- |
| Plan | Own the owner conversation, route, material decisions, and state. Pin the scope or spec, baseline, acceptance criteria, requested endpoint, and approved prototypes where applicable. Coordinate authorized handoffs and delivery. |
| Implement | Own the writable candidate within the assigned scope. Return the exact revision or local diff, changed paths, check results, and open issues. Update the applicable product or architecture docs when behavior changes. |
| Review | Use a fresh context for independent review. Take the approved scope, base, exact candidate, applicable project instructions, and required checks. Return a verdict and substantive findings with expected and observed behavior and reproduction evidence. |

Give fresh workers a focused handoff with the run and role, intent reference, spec or brief revision, exact base or candidate, relevant paths and why they matter, expected result, applicable image references, and allowed tools and actions. Treat a worker's report as input to verification. Plan remains the point of contact.

## Delegate and steer work

Each phase can dispatch helpers within its authority and the host's available tools. Spawn them when their questions or outputs are genuinely independent. Keep dependent work in order and stay useful on the parent task while helpers run.

| Parent | Good parallel assignments | Parent's decision |
| --- | --- | --- |
| Plan | Trace donor features and dependencies, map existing host interfaces, or investigate a feasibility or parity question. | Reconcile what changes in the frontend, API, jobs, and database. Set shared contracts and resolve scope before dependent work starts. |
| Implement | Build independent slices against an agreed contract or dispatch read-only probes for compatibility, regressions, or alternatives. | Own integration and verify the complete path from UI actions or API calls through services, jobs, and persistence where relevant. Revisit the plan when a finding changes a shared assumption. |
| Review | Independently check source parity, host regression, authorization, or user journeys on the pinned candidate. | Combine evidence into one verdict. Review helpers report findings and leave fixes to Implement. |

Include the worker's identity, owned question or paths, pinned contract and revision, permitted effects, dependencies, and the evidence that completes the assignment. Enforce the current worker budget and checkout claims. Use one writer per checkout, distinct branches or worktrees for independent concurrent writers, and one owner for overlapping contracts or schema changes.

### Report what changes the next decision

Workers send an interim message when evidence invalidates an assumption, exposes a cross-layer dependency, blocks work, reveals a serious regression, or suggests a materially better way to meet the accepted intent. Include the run and assignment, spec or candidate revision, reproducible evidence, affected capability or layer, and the decision or next probe needed. Bundle related observations and send routine findings in the final handoff. Identify the instruction or checkpoint the worker actually used. A worker awaiting a decision can continue independent work within its assignment.

The parent checks the evidence and acknowledges impact. Give the worker an explicit direction to continue, investigate a narrower question, revise its assignment, or stop the affected work. Pause dependent slices while their shared contract is unsettled and keep unrelated slices moving. Route changes to approved scope or design through Plan. Record the revised instruction and evidence at the checkpoint. When a message is queued, confirm it landed before accepting work that depends on it. Reassign or rerun affected checks when the worker finished under an older instruction. Keep material findings on older candidates as leads tied to their original revision and reproduce them on the current candidate before they affect its verdict.

For example, a scheduler helper that finds a different tenant context on retry reports the observed contract, affected job and API behavior, and a suggested host-side probe. Its parent can hold the dependent scheduler and UI changes while independent exports continue.

### Use the host's actual session controls

Check spawn, worker-to-parent updates, parent-to-worker steering, and stop separately. Prefer native scoped subagents on the authorized runner. Where only final results are supported, give workers shorter checkpoints and ask them to return early with decision-changing findings. Resume or dispatch the next slice with updated instructions. If a phase runs at a depth that lacks delegation, the authorized parent can dispatch the scoped assignment on its behalf and relay the result and provenance to that phase. The phase can also do the work itself.

Codex supports subagent follow-ups. Claude Code surfaces differ between ordinary subagents, agent teams, and cross-session messaging. Hermes background delegation can support steering, while inline and one-shot execution return results through the call. Use the capability your current session exposes and distinguish queued guidance from guidance the worker received. [Codex subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [Claude Code agent teams](https://code.claude.com/docs/en/agent-teams) · [Hermes delegation](https://hermesagent.com/docs/user-guide/features/delegation)

Choose models and skills from the runner's available, authorized profiles. Use deeper reasoning for difficult architecture or a consequential review and a qualified focused model for bounded work. Select relevant skills by the decision or evidence needed. Honor their invocation constraints, including explicit owner invocation for an interview skill when the installed definition requires it.

If the owner explicitly requests separate named Plan, Implement, and Review chats, use the host's authorized operations. Record the real chat identifiers and verified checkout bindings. A fresh Review sees the spec and candidate before the implementer's conversation. An unavailable independent reviewer or requested host operation is a specific blocker for that step.

## Accepted transitions

- **Plan → Implement.** Bind the work to an accepted scope, verification method, target, and write permission. For frontend design work, record approval of the selected prototype images before starting the affected feature. An ordinary local repair can use the clear original request and existing behavioral contract as its brief.
- **Implement → Review.** Hand off the pinned candidate and evidence, with a stable read-only view for review. Separate review findings from developer checks. Fix scoped blockers within the run's rework budget and obtain fresh review on the revised candidate. Return material scope or visual changes to Plan.
- **Review → delivery.** Check that any required approval, review, and verification cover the actual candidate and destination. Reassess when the spec, candidate, or integration target changes. Use the project's supported operation and confirm the outcome at the requested endpoint. A checked local diff, a PR draft, a published PR, a merge, and a deployed revision each need their own evidence.

## Resume or stop

Keep enough durable state for another session to recover the intent, current role, scope revision, repository and candidate, approved visual references, accepted evidence, operation receipts, and next action. Use the existing run record if the project has one. Scope a status request to that record.

Before an external write or session launch, record the stable request identity, exact target, current permission, and expected state. After the call, record the confirmed result or the uncertainty. On restart, reconcile with the runner or target before retrying. Require current evidence to advance or verify the run. Keep material findings from obsolete attempts or revisions as leads for rechecking. On pause, stop new dispatch and retain a writer's claim until its stop is confirmed or its write access is verifiably revoked. Report where work stopped if recovery is exhausted.
