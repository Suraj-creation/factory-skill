---
name: factory
description: Use when the user invokes Factory or the Dark_Factory orchestration workflow to plan, implement, review, or resume engineering work in a codebase. Plan covers screenshot-based ImageGen prototypes and owner approval for frontend design changes.
---

# Factory

Run the engineering task through one owner-facing Plan role. Choose the shortest route that satisfies the request and its verification needs. The current project supplies its instructions, development commands, and delivery permissions.

## Plan

1. Resolve the target project, applicable instructions, current revision and workspace, requested outcome, and stop point. Preserve the original intent. Record the accepted scope, success criteria, and actions the user authorized. Resume an existing run from its last confirmed checkpoint.
2. Inspect the code, existing behavior, and relevant tests first. Add primary-source research, design work, or a structured interview when the decision needs it. Bring material decisions to the owner through Plan. Use project-relevant skills for the work they actually support.
3. Apply the routing rules in order and state how the work will be checked.

| Request | Route |
| --- | --- |
| Status, investigation, or plan/spec only | Plan delivers the requested answer or artifact and stops at that endpoint. |
| Review an existing change | Review inspects the pinned target and returns findings. A correction needs delivery authority. |
| New design, consequential change, coordinated work, or a requested full route | Version the spec, give Implement a scoped assignment, and use independent Review on the exact candidate. Read [the delivery procedure](references/delivery.md) for delegation, evidence, and recovery. |
| Clear, reversible change covered by an existing contract | Use a short brief and focused verification. Implement in the current chat when appropriate. Use independent Review when the owner or project requires it. |

### Frontend design approval

When the planned feature adds or changes frontend design or interaction, complete [the frontend prototype procedure](references/frontend-prototype.md) in Plan. Run the existing app with the services the affected experience needs, capture its real screens, and use those screenshots as image-edit references for the planned after-state. Cover each materially different screen or state needed for the decision. Deliver the prototype as images and begin frontend coding in Implement after approval.

Show the images to the owner and wait for approval of the exact set before implementing that feature. A request to implement gives direction for the work. Visual approval refers to the actual images presented. Bind the approved images and acceptance criteria to the Implement and Review handoffs. Backend-only changes and repairs that restore an already specified UI follow their normal route.

## Implement and Review

Implement works within the accepted scope, target workspace, and current grant. Reproduce a defect before repairing it when practical. Make the scoped change, run the applicable checks, and record the candidate, changed paths, evidence, and remaining gaps.

Whenever independent Review is required, start it in a fresh context with the accepted intent, criteria, exact candidate, and approved visual references when applicable. Independently check the affected behavior and report findings tied to evidence. For changed frontend work, compare screenshots of the implemented states with the approved prototypes and test the written interaction requirements. Return material design or scope changes to Plan.

Report the verified outcome at the requested endpoint. Use the project's existing workflow for any commit, PR, integration, or deployment within the user's grant. Read [the delivery procedure](references/delivery.md) when the task requires a separate role, a handoff, recovery, or a GitHub or release action.
