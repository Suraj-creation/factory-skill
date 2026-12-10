---
name: factory
description: Use when the user invokes Factory or the Dark_Factory workflow to plan, implement, review, or resume engineering work. Covers porting features, subsystems, or whole applications from source-accessible or legacy repositories into an existing codebase using a migration spec, selective 100x evidence practices, and independent review. Frontend design changes use screenshot-based ImageGen prototypes and owner approval.
---

# Factory

Run the engineering task through one owner-facing Plan role. Choose the shortest route that satisfies the request and its verification needs. The current project supplies its instructions, development commands, and delivery permissions.

## Plan

1. Resolve the target project, applicable instructions, current revision and workspace, requested outcome, and stop point. Preserve the original intent. Record the accepted scope, success criteria, and actions the user authorized. Resume an existing run from its last confirmed checkpoint.
2. Inspect the code, existing behavior, and relevant tests first. Add primary-source research, design work, or a structured interview when the decision needs it. Bring material decisions to the owner through Plan. Use project-relevant skills for the work they actually support.
3. Apply the routing rules in order and state how the work will be checked.

| Request | Route |
| --- | --- |
| Status, investigation, or plan/spec only | Plan delivers the requested answer or artifact and stops at that endpoint. For migration discovery or blueprint work, use the discovery and spec steps in the migration procedure below. |
| Review an existing change | Review inspects the pinned target and returns findings. A correction needs delivery authority. |
| Port a feature or integrate a subsystem, legacy codebase, or whole source application into an existing product | Use [the production migration procedure](references/production-migration.md) to map the source to the host, agree on scope, and verify behavior on the exact host candidate. |
| New design, consequential change, coordinated work, or a requested full route | Version the spec, give Implement a scoped assignment, and use independent Review on the exact candidate. Read [the delivery procedure](references/delivery.md) for delegation, evidence, and recovery. |
| Clear, reversible change covered by an existing contract | Use a short brief and focused verification. Implement in the current chat when appropriate. Use independent Review when the owner or project requires it. |

For substantive ports and migrations, follow [the 100x selection guide](references/100x.md) when an integration risk needs a working proof, correctness needs an invariant check, or the user asks for 100x. The Factory plan, checkpoints, and approval rules govern the work.

Plan, Implement, and Review should spawn scoped subagents when independent work can improve evidence or shorten the critical path and the runtime permits it. Workers report material findings during the assignment so their parent can steer the work. Use [the delegation procedure](references/delivery.md#delegate-and-steer-work) for phase-specific assignments, progress messages, and hosts that only return results at completion.

### Frontend design approval

When the planned feature adds or changes frontend design or interaction, complete [the frontend prototype procedure](references/frontend-prototype.md) in Plan. Run the existing app with the services the affected experience needs, capture its real screens, and use those screenshots as image-edit references for the planned after-state. Cover each materially different screen or state needed for the decision. Deliver the prototype as images and begin frontend coding in Implement after approval.

Show the images to the owner and wait for approval of the exact set before implementing that feature. A request to implement gives direction for the work. Visual approval refers to the actual images presented. Bind the approved images and acceptance criteria to the Implement and Review handoffs. Backend-only changes and repairs that restore an already specified UI follow their normal route.

## Implement and Review

Implement works within the accepted scope, target workspace, and current grant. Reproduce a defect before repairing it when practical. Make the scoped change, run the applicable checks, and record the candidate, changed paths, evidence, and remaining gaps.

Whenever independent Review is required, start it in a fresh context with the accepted intent, criteria, exact candidate, and approved visual references when applicable. Independently check the affected behavior and report findings tied to evidence. For changed frontend work, compare screenshots of the implemented states with the approved prototypes and test the written interaction requirements. Return material design or scope changes to Plan.

Report the verified outcome at the requested endpoint. Use the project's existing workflow for any commit, PR, integration, or deployment within the user's grant. Read [the delivery procedure](references/delivery.md) when the task requires a separate role, a handoff, recovery, or a GitHub or release action.
