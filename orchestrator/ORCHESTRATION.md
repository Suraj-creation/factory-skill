# Dark_Factory orchestration

Proposed workflow specification

This specification describes how to apply Factory in the project you select. **Plan is the owner's point of contact and the orchestrator of the run. Implement and Review each orchestrate their own assignments.** One workflow accepts every request and activates only the work needed to reach the requested outcome.

## 1. Responsibilities and authority

| Role | Owns | May delegate |
| --- | --- | --- |
| **Plan** | Owner intake, intent and acceptance criteria, research and design decisions, route selection, phase handoffs, progress, and coordination of authorized delivery | Scoped research, design critique, architecture inspection, and the primary Implement and Review assignments |
| **Implement** | The candidate, source ownership, implementation choices within scope, developer checks, and corrections requested by Review | Independently verifiable components or checks with agreed interfaces and explicit ownership |
| **Review** | An independent verdict on the accepted intent and exact candidate, or findings on an existing change | Distinct read-only checks at the candidate, such as a browser journey or a migration verification |

The **coordinator** is the shared control logic. It owns state transitions, grants, resource claims, and receipts. Plan proposes the route and actions. The coordinator applies the current rules and asks the runner to carry out an eligible action. The runner supplies actual session, checkout, and result evidence. One project policy governs all three roles, including their helpers.

Implement and Review report to Plan. Plan brings the owner a decision only when it materially affects the outcome, architecture, risk, or authority, or when safe recovery is exhausted. Routine choices covered by a grant proceed with a recorded rationale where it will matter later. The owner can see the active role, latest verified result, and next action through Plan.

## 2. Plan turns the request into a checkable assignment

Plan preserves the original request and opens or resolves the project and work item. It distinguishes the **outcome requested** from the **actions authorized**. An investigation can be complete with an answer. A spec can be the final artifact. A request for a verified local edit grants a different endpoint from a request to open a PR or merge it.

Capture the goal in the owner's words, the requested endpoint and any stop point, the repository and target revision when relevant, the affected behavior or contract, the scope, and the evidence that would establish success. Separate explicit constraints, observed facts, assumptions, and unresolved decisions. Check the relevant code, tests, and versioned project knowledge before asking for facts the project can answer. A status request reads the saved record. An authorized resume reconciles the existing checkpoint and continues that run.

### Optional work within Plan

| Trigger after intake | What Plan does | Result needed to proceed |
| --- | --- | --- |
| The current behavior, architecture, or dependency is unclear | Inspect the actual code, contracts, and tests at the relevant revision. Follow the affected path across boundaries as needed. | A verified baseline, or a specific gap that changes the decision |
| An unfamiliar technical claim, external API, or runtime capability could change the approach | Research the question using primary sources or a scoped experiment when authorized. Use a helper if the investigation is independent and delegation is allowed. | Findings with source, version or environment, and implications for the task |
| Two plausible interpretations would materially change the outcome | Ask the smallest question that resolves the choice, with the consequence and a recommendation. A structured interview fits when several consequential decisions depend on each other. | An owner decision or a recorded point where work should stop |
| The user experience or architecture is open | Inspect the existing flow or boundary, compare viable options, and define the contract and how to verify it before assigning implementation. | A design or decision proportionate to the risk, with observable acceptance criteria |
| The change spans several areas | Slice by outcomes with explicit dependencies, interfaces, and owners. Parallelize independent work when its results can be joined and checked. | A sequence of verifiable slices and a check for the combined result |

Use these activities as needed within a single Plan state. Evidence may resolve a question before the owner sees it. When a consequential decision remains, pause the affected work. If the owner has already chosen the behavior and provided the required authority, record that decision and progress to the next eligible action.

**Frontend design stays in Plan.** Run the current app and its required services, then capture the affected screens and important interaction states. Use those real screenshots as ImageGen editing references and the planned implementation as the prompt. Show the prototype images to the owner for approval. Plan delivers the prototype as images. Frontend coding begins in Implement and follows the approved images through Review. [Factory frontend prototype procedure](../skills/factory/references/frontend-prototype.md)

### Select the route

Apply the rules in order. A requested stop point constrains all subsequent actions.

| Request and observed scope | Selected path and completion |
| --- | --- |
| **Status or resume** | Plan reads the recorded status or resumes from the last confirmed checkpoint. Reconcile unresolved session or Git actions before redispatch. |
| **Answer, investigation, or spec only** | Plan uses the relevant activities above and ends at the answer or requested artifact. Record the next suggested decision if one remains. |
| **Review an existing change** | Plan pins the review target and its criteria, then dispatches Review with fresh context as authorized. A findings-only request ends with evidence and findings. A correction is a separate authorized delivery decision. |
| **Source or legacy application migration** | Plan maps source capabilities to the host and records parity criteria and accepted differences. Implement proves the riskiest seam when needed, then integrates slices in dependency order. Review checks parity and host regression on the candidate. Use 100x for a focused proof or critical contract check when applicable. [Factory migration procedure](../skills/factory/references/production-migration.md) |
| **Substantial delivery** | Use Plan, Implement, and Review for material ambiguity, an open product or architectural decision, consequential risk, coordinated boundary changes, or an explicitly requested full route. Plan versions the spec, Implement returns the candidate, and independent Review checks it. |
| **Bounded delivery** | Take the short path when the outcome is already explicit, the existing design covers it, the change is reversible, and a focused check can establish success. Plan records a short brief and can fulfill Implement in the same chat when the runtime and scope permit. Dispatch focused Implement work when a fresh context or delegated checkout is needed. A separate Review runs if the owner or project policy requires it. |

For a bounded change, the original brief and a short record of scope, target, and verification can supply the acceptance contract. Route a one-line change to who can access content by the consequence of the access change. If the short path lacks evidence or evidence reveals a wider change, preserve the work and return to Plan before expanding scope. For substantial work, the spec names the baseline, decisions, interfaces, allowed changes, acceptance scenarios, required checks, and delivery destination. Bind any needed approval to that spec revision. Existing authority can cover the spec when its scope and consequential decisions match.

## 3. The shared workflow graph

```mermaid
flowchart TD
    Intake["Owner request or authorized finding"] --> Plan["Plan understands intent and scope"]
    Plan --> Route{"What does the request need?"}
    Route -->|Material decision| Owner["Plan asks the owner"]
    Owner -->|Decision recorded| Plan
    Route -->|Answer or spec is the endpoint| Done["Report the verified outcome"]
    Route -->|Existing candidate review| Review["Review checks the pinned candidate"]
    Route -->|Bounded or substantial delivery| Implement["Implement changes and checks"]
    Implement -->|Scope changes| Plan
    Implement --> Candidate{"Candidate and focused evidence"}
    Candidate -->|Independent review required| Review
    Candidate -->|Focused check passes and separate review is optional| Gate{"Verify endpoint and current authority"}
    Review -->|Findings are the requested result| Done
    Review -->|Rework within approved scope| Implement
    Review -->|Intent or scope decision| Plan
    Review -->|Delivery verdict accepted| Gate
    Gate -->|Requested local result verified| Done
    Gate -->|Grant or target needs a decision| Owner
    Gate -->|Further delivery authorized| Deliver["Perform and confirm the delivery action"]
    Deliver -->|Requested endpoint confirmed| Done
```

The graph is the shared execution contract. Each accepted transition names the event, authority, evidence, and reason. Model proposals inform which edge is requested. Recorded guards determine which edges are allowed. Attach the current status to the active step. Distinguish work in progress, waiting for an owner decision, a technical blocker, an owner pause, an unconfirmed stop, confirmed cancellation, and completion. An owner response returns through Plan to the saved eligible step. A confirmed cancellation ends that run and retains its last checkpoint.

| Boundary | Evidence and guard |
| --- | --- |
| Plan to Implement | Confirm the accepted scope or spec revision, target checkout, write grant, available writer slot, and required baseline or verification method. For frontend design changes, require the owner's approval of the exact prototype images. State the route and why before the first product edit. |
| Implement to Review | Pin the base and candidate, record changed paths and developer checks, and give Review a stable read-only view of the candidate. For substantial delivery use a candidate commit and independent Review. |
| Review to rework or delivery | Bind verdict and findings to the assessed base, candidate, and spec revision. Keep rework inside the accepted scope and budget. A material requirement change returns to Plan. A revised candidate needs fresh evidence and review where required. |
| Gate to delivery | Check the exact destination, current authority and pause state, required verification, and any review required by the route. Reconcile changed refs, stale evidence, or unsettled writes before proceeding. Recheck current grants before each external write. |
| Delivery to done | Verify the requested effect at its destination. A local diff, commit, draft, published PR, confirmed merge, and verified deployment each satisfy a different endpoint. |

A same-chat check is developer verification. Independent Review has its own clean context and verdict even when it uses the same model. For substantial work, a missing required check keeps the delivery gate closed and leaves the candidate and existing evidence available.

## 4. What the role handoffs contain

Use a focused packet for every new assignment. Include work item, run and role, original intent reference, active scope or spec revision, base or candidate, relevant paths and why they matter, allowed actions, expected evidence, and remaining budget. A packet supplies context. The coordinator and runtime enforce permissions separately.

- **Plan hands off a decision or delivery brief.** Link the accepted requirements, exact baseline, affected interfaces, acceptance scenarios and checks, and the requested output. For ambiguous work, the decision record retains the options and rationale the owner chose.
- **Implement returns a candidate.** Identify the commit or scoped local diff, changed paths, the checks run and their results, known gaps, and documentation changes. Reproduce ordinary regressions before the repair when practical. Check the changed interfaces and affected user journey at the appropriate depth.
- **Review returns findings or a verdict.** Start from the owner's intent, accepted criteria, assessed base, and candidate. Independently inspect the diff and exercise the highest-risk behavior. Report each blocker with the relevant criterion, expected and observed behavior, and reproducible evidence. Keep advisory findings distinct. Use accepted project rules to judge any candidate changes to tests or instructions.
- **Plan closes the loop.** Route findings back to Implement or a material decision to the owner. After delivery, report the actual endpoint, key checks, and a reference to the evidence. Implement updates affected specs or architecture notes. Review checks them against the candidate, and Plan records remaining maintenance with an owner.

For parallel slices, a parent role assigns explicit write boundaries and an integration point. Schedule a slice once its prerequisites and workspace claim are satisfied. Reject circular prerequisites with the blocking chain. For multiple eligible slices, honor owner priority, then plan order, then stable slice ID. A slice finishes when its required evidence is accepted. The parent verifies interactions between slices and confirms the feature-level acceptance criteria before reporting delivery.

## 5. Model profiles and escalation

These are initial preferences for the roles when the owner has left model choice to the factory. Resolve them against the configured runner and account. Preserve the user's explicit choice and any policy limits.

| Role | Codex profile | Claude Code profile |
| --- | --- | --- |
| **Plan** | GPT-6.2 Sol at medium for clear intake and status, high for ordinary decisions, and extra high as the substantial-run baseline. Prefer GPT-6.2 Astra at high or extra high for cross-system architecture, conflicting evidence, or consequential trade-offs. | Sonnet at medium or high for clear intake. Opus at high for substantial planning, with extra high for difficult design. Consider a qualified Fable model for a deep, independent investigation that warrants its cost. |
| **Implement** | GPT-6.2 Sol at medium or high for a scoped edit and extra high for substantial delivery. Escalate to Astra at high or extra high when a hard cross-boundary problem justifies deeper work. | Sonnet at high for implementation. Escalate to Opus at high or extra high for substantial diagnosis or a difficult integration. |
| **Review** | Fresh GPT-6.2 Sol at high for a focused review and extra high for substantial work. Use Astra at high or extra high when the risk or unresolved evidence warrants an additional depth of analysis. | Fresh Sonnet at high for focused review. Use Opus at high or extra high for consequential behavior, architecture, or a hard-to-reproduce failure. Fable is an explicit option after evaluation on project review cases. |

Start helpers at medium for narrow, checkable work. Escalate for a stated reason such as a causal diagnosis that spans systems, unresolved evidence, or a high-consequence decision. Raise effort, select a stronger model, or add a specialist according to which change addresses the gap. Independence comes from the assignment and evidence. A second model can add a useful perspective after the baseline workflow is reliable.

Resolve the requested profile to an actual model ID and supported effort at launch. Record provider, model, effort, reason, and any approved substitution. A session with a fixed model uses that model when it meets the assignment. Otherwise use a qualified worker or surface the capability gap. Keep the same evidence standard after a fallback. Compare profiles on representative project cases using acceptance outcomes, rework, latency, and cost before making a new default. [GPT-6.2 model guidance](https://learn.chatgpt.com/docs/whats-new/gpt-62-astra-sol) · [Codex model discovery](https://learn.chatgpt.com/docs/app-server#list-models-modellist) · [Claude Code model and effort configuration](https://code.claude.com/docs/en/model-config)

## 6. Select skills and tools by trigger

Plan, Implement, and Review start with descriptions of the capabilities relevant to their role. Each role identifies the gap it needs to close, chooses a primary skill for that job, and loads the applicable instructions and references. Resolve the skill by installed source and revision. Check its invocation rules, required tools, and side effects. Record why it was used or why a required capability could not be used. Use project-specific evidence to evaluate and adopt skills. [Agent Skills specification](https://agentskills.io/specification)

| Role and trigger | Skill or method | What it should produce |
| --- | --- | --- |
| Plan has a material but narrow question | Inspect the repo, then ask directly | One decision with a recommendation and its consequence |
| Plan needs to stress-test several interdependent owner decisions | Recommend `grill-me` during intake. Invoke it on the owner's explicit request when the installed skill requires it. Use `grill-with-docs` when the owner also wants lasting decision records or glossary entries. | Settled decisions with remaining uncertainty made explicit |
| Plan needs alternatives or deeper technical evidence | `brainstorming` for real design alternatives. Use repo inspection or primary-source research for facts. Select the `research` recipe when its separate memo and delegation fit the requested scope. | An evidence-backed recommendation or a precise unresolved decision |
| Plan faces an open product experience or interface | `shape` for experience decisions. Use `design-research` when relevant reference patterns could change the design. Use `codebase-design` or `domain-modeling` when changing architecture seams or domain contracts. | The smallest design decision that Implement and Review can both use |
| Plan has substantial work that needs sequencing | `writing-plans` when dependencies or handoffs need a written implementation plan | Ordered, verifiable work with ownership and integration points |
| Implement encounters an unexplained failure | `systematic-debugging` before choosing a fix. Use `test-driven-development` for new behavior or a regression that needs a reproducible check when applicable. | A credible cause, a scoped change, and a check that discriminates the failure from success |
| Implement needs isolation or receives a finding | `using-git-worktrees` when checkout isolation is needed. Use `receiving-code-review` when assessing or applying a finding. | A verified workspace, or a checked correction tied to the original finding |
| Review must assess a candidate | Choose a read-only review recipe such as Codex `review-agent`. Use `verification-before-completion` when establishing evidence. Add a focused frontend audit or journey check when the change creates that risk. | A reproducible finding, an evidence-backed verdict, or the exact missing check |
| Plan is ready for authorized integration | `finishing-a-development-branch` when its integration steps fit the granted destination | A verified integration result or the concrete decision needed before it can proceed |

The installed Claude `grill-me` and `grill-with-docs` wrappers are explicit-invocation skills. Plan can still ask direct questions without them. Skills such as `to-spec` and `to-tickets` can publish to a tracker. For a local spec, write the requested artifact directly. Use a publishing recipe only with explicit invocation where required and authority for the destination.

| Need | Tool boundary |
| --- | --- |
| Inspect source, history, dependencies, and current behavior | Prefer scoped file reads, Git, and project-native commands. Pin the revision and use the actual repository as evidence. |
| Confirm APIs, technical claims, or runtime behavior | Use official docs or an authorized local experiment. Use a docs connector or MCP tool when it provides the needed evidence for the current task. |
| Design or check a user journey | Use the project preview or browser for behavior and a design connector for reference research when needed. Record the build, environment, and observable result. |
| Dispatch or communicate with another session | Use the qualified runner operations through the coordinator. Bind to the authorized host, session, expected turn or state, and requested action. |
| Open an issue, publish a PR, merge, or deploy | Use the repository or deployment adapter with its scoped credentials. Check live authority and required evidence for the exact operation. |

Tools and MCP connectors supply capabilities within the run's grant. Actual availability, account scope, permissions, and approved side effects determine whether the action can run. Plan can select further capabilities as new evidence warrants within the same limits. When a required capability is missing, use a qualified equivalent with the same output and authority, or record the blocker.

## 7. Sessions, ownership, and shared records

### Sessions and communication

Give every fresh phase or helper a selected work packet. The Plan conversation remains the owner's point of contact while Implement and Review work in their own contexts. Resume a known session after verifying its scope, workspace, revision, and status. Use a fork to explore with inherited history. Use a fresh session when independence matters.

Use a readable role, work item, run, and attempt in the display name, such as `Review · DF-42 · R01 · A02`. Store a stable factory identity and the runner's native session ID with its host and workspace. Renaming updates the display name. Require a unique authorized match before a targeted send, resume, or stop. Describe status and history with their source and freshness, including partial coverage when the runner exposes a summary or terminal output.

If the owner requests three standalone chats, use a fresh named Plan chat as the owner-facing session for that run. Plan submits the authorized Implement launch after acceptance, and submits the Review launch after the pinned candidate and handoff are accepted. The record must contain three distinct native chat IDs and the two ordered launch receipts. The host's authorization rules apply to each operation. When the requested standalone operation is unavailable, preserve the handoff and surface the specific blocker. Use native subagents for scoped assignments under their actual identities.

A message carries the source and destination, run, active spec or candidate, purpose, and one checkable request or result. Queue routine feedback for a safe point or store it in the durable inbox for the next handoff. Steer an active turn only through a supported targeted operation. Record the send, acknowledgment, accepted phase output, and verification as distinct events. Reconcile a lost reply with the host and saved operation before retry.

Plan, Implement, and Review can each delegate independent assignments. Helpers send early updates for findings that change a decision, expose a dependency, or block work. The parent steers the affected slice and keeps independent work moving. Use short checkpoints on hosts that only return final results. [Factory delegation procedure](../skills/factory/references/delivery.md#delegate-and-steer-work)

For the initial real runner, use local Codex. The supervised Desktop route requires an explicit owner request for a new standalone chat and authorization to send to the destination chat. A programmable local adapter can use Codex App Server's thread and turn operations after qualification. Claude's session and messaging interfaces are candidates for a later bounded role. Qualify launch, rename, read, send, resume, and stop independently under the intended host and account. [Codex App Server](https://learn.chatgpt.com/docs/app-server) · [Claude Code sessions](https://code.claude.com/docs/en/agent-sdk/sessions) · [Claude Code cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging)

### Git, worktrees, and integration

- Start with one active feature and one tracked-source writer. Use the primary checkout when available and within scope. Allocate one extra local worktree when independence, disk budget, and the project grant permit it. Use sequential workers and an isolated fixture for the initial trial. Once parallel work is qualified, start with at most two concurrent helpers per feature and one expensive local build at a time. Helpers report to the assigning role and request further delegation through that role.
- Verify the Git root, exact starting commit, branch, status including untracked work, and workspace owner before granting a write. Protect existing edits. Use one writable branch for a coherent deliverable across handoffs. Additional concurrent writers require separate checkouts, explicit ownership of independently editable paths or interfaces, and an integration order. Isolate mutable test data and outputs. [Git worktree documentation](https://git-scm.com/docs/git-worktree)
- Review tests a stable snapshot of the candidate and can use its own scratch outputs. The worktree separates working copies. The sandbox or runtime controls filesystem, network, tools, and credentials.
- Before integration, obtain the live target and candidate refs, current review and required checks, and permission for that operation. Use a guarded ref update or repository-enforced equivalent. Recheck when the base, candidate, or relevant target changes. After an authorized merge or squash, verify the resulting revision and required checks. For an authorized deployment, verify the deployed revision and the agreed operational signal. [GitHub merge API and expected head](https://docs.github.com/en/rest/pulls/pulls#merge-a-pull-request)

### State and recovery

| Record | Minimum contents |
| --- | --- |
| **Project** | Repository identity, authorized destination and runners, required checks, architecture and instruction references |
| **Run** | Work item, original intent, selected route and reason, accepted criteria or spec revision, policy and workflow revisions, grants, current state and version, resource claims, and next action |
| **Phase attempt** | Role, model and effort, selected skills and tools, stable and native session IDs, workspace and relevant revisions, artifact references, and result |
| **Verification** | Criterion, tested base or candidate, method and environment, outcome, evidence location, and review verdict when required |
| **External operation** | Stable request ID, actor, operation, exact target, expected state and revisions, authorization, and observed receipt or unresolved outcome |

Keep the run record outside disposable checkouts. Use versioned repo artifacts as the source of intent and architecture. Treat indexes and summaries as pointers and check their revision against the work. The coordinator owns accepted state and renders progress from it. A transcript supplies context when useful.

Persist a transition and its planned external operation together before dispatch. Save the observation that settles it afterward. If delivery or session launch is uncertain, inspect the native result, Git ref, or PR state before repeating it. Accept replies against their expected run version and revisions. On pause, stop new dispatch and reconcile in-flight effects. Hold the writer claim until the writer has stopped or can verifiably no longer write. Keep an explicit record of the last confirmed step, pending decision, or recoverable blocker. [Amazon's engineering guidance on idempotent retries](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

Use a separate engineering-rework counter and transport-retry budget. For the pilot, return concrete review findings for a focused repair. Escalate if the same blocker returns with the same cause or two repair rounds fail to produce acceptance. Report exactly which evidence passed and what remains.

## 8. How to prove the workflow

Start with a documentation repair in a disposable local repository. It deliberately takes a small documentation repair through Plan, Implement, and Review to prove the handoffs. Finish at a local PR draft. A routine edit on the same graph can take the bounded path. Qualify standalone launches and live repository actions separately on the chosen account and host.

| Exercise | Expected proof |
| --- | --- |
| A clear empty-state copy fix, requested as local work | The run records the short route, makes the scoped edit, and finishes with the focused check and verified local diff. |
| A one-line permission change or a feature across UI, API, and storage | Plan captures the consequence and spec. Implement hands off the pinned candidate. Fresh Review checks the independent acceptance scenario before delivery. |
| A research-only or spec-only request | Plan selects only the needed research, design, or decision activities. The requested answer or spec ends the run. |
| A feature with one material question versus a requested deep interview | Plan asks the single unresolved question in the first case. The second uses the explicitly requested interview recipe when available. |
| Review rejects the candidate or the owner redirects the scope | Findings are reproducible. The corrected candidate or revised spec receives fresh verification. Stale results cannot advance the run. |
| An explicit three-chat run with a supported host | Three stable role identities map to three distinct native chat IDs. Plan's two launch receipts show the required order. An unavailable launch leaves a recoverable handoff. |
| The chosen profile or a necessary tool is unavailable | A qualified, authorized equivalent meets the same evidence requirement, or Plan reports the capability blocker. |
| A crash occurs after launch or delivery and before the receipt | On resume, reconcile the original action. A pending stop retains the writer claim until settled. |
| Review passes and the integration target then advances | The old verdict remains associated with its original evidence. The coordinator rechecks the affected change against the new target before integration. |

Build in increments. Prove the manual handoff and evidence first, then a local coordinator against a runner that can simulate lost receipts and stale results. Qualify one real adapter before adding remote workers, background discovery, or more delivery authority.
