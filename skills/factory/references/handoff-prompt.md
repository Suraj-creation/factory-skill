# Assignment prompt

Plan writes this prompt for every subagent or new session. The worker starts with none of the conversation, so the prompt carries the intent, the picture of the finished result, and the way to prove it. Give firm outcomes and boundaries. Leave the code-level choices to the worker.

## Before writing

Cite only what exists when you send the prompt. Open every file you name and confirm that it says what you think. Create the branch and worktree, commit the acceptance tests there, and run them on the base. If something is not ready, make it the worker's first step instead of describing it as done. Settle open decisions, or state which ones the worker may make.

## Template

Use these headings. For a small subagent task, shorten the sections and keep Mission, Finished result, Acceptance, Return, and Stop.

```markdown
# <Role>: <outcome in a few words>

## Mission
<The owner's words. Who needs this and why it matters to them.>

## Finished result
<What a person or system can do when this is done, described so someone could watch it happen.>

## Direction
<The quality bar and the approach already chosen, with the reason. For a port: what the source does badly and the measurable way this version must beat it. What separates an excellent result from an acceptable one.>

## Starting point
<Workspace, branch, base revision, source revision, how to run and test, and the current test state.>

## Read first
<Ordered list. Exact path and symbol, then why it matters.>

## Acceptance
<Table of situation, input, and expected result. Include success, failure, permission, and edge cases. Say where the prepared tests are and that they stay fixed.>

## Boundaries
<Out of scope. What must not change. Allowed actions, such as commit but not merge.>

## Skills and tools
<Only those with a known moment of use, written as "when X happens, load Y". Write "none expected" when that is true.>

## Keep going until
<Every acceptance row passes, the project's checks pass, and the result matches Finished result when exercised through the real entry point. Fix and rerun after a failure.>

## Return
<Candidate revision, changed files, each acceptance row with its actual result, proof that a new test fails without the change, decisions made, and remaining doubts.>

## Stop and report when
<The conditions that change the plan, such as a wrong assumption, a shared contract that must change, or the same failure after two different fixes. Say what to send and what work may continue.>
```

## Example

```markdown
# Implement: failed webhooks retry by themselves

## Mission
The owner asked: "When a customer's server is down for a while, they should still get our events." Support resends these by hand every week.

## Finished result
A customer's endpoint returns errors for twenty minutes and then recovers. The event arrives once, without anyone at our company acting. An admin can see each attempt and its outcome.

## Direction
Port the retry idea from Relaykit, not its code structure. Relaykit keeps its queue in memory, so a restart loses events. Ours must survive a restart, which is the main reason to build it. Extend our existing job table instead of adding a queue service, because the team already operates it. Excellent means support never needs to ask what happened to an event.

## Starting point
Workspace C:/work/app-retries, branch factory/webhook-retries, base 3c91e0a. Relaykit is at C:/work/relaykit, revision b20f7d4, read only. `npm test` passes with 212 tests. The five new acceptance tests fail because nothing retries.

## Read first
1. src/jobs/runner.ts, `claimJob`: the locking rule that prevents double sends.
2. src/webhooks/send.ts, `deliver`: the only place that sends events, and where the attempt must be recorded.
3. relaykit/lib/backoff.js: the delay schedule worth keeping.
4. test/acceptance/webhook-retries.test.ts: the fixed tests.

## Acceptance
| Situation | Input | Expected |
| --- | --- | --- |
| Recovery | Endpoint fails 3 times, then returns 200 | 4 attempts recorded, delivered once |
| Restart | Process stops between attempts 1 and 2 | Attempt 2 still runs after start |
| Permanent refusal | Endpoint returns 410 | No retry, marked refused |
| Two runners | Both poll at the same moment | One send |
| Other tenant | Admin of tenant B opens tenant A's attempts | 404 |

## Boundaries
Do not change the event payload or signature. The attempts screen is a later slice. Commit on this branch. Do not merge.

## Skills and tools
If the two-runner test fails and the cause is unclear, load systematic-debugging. None otherwise.

## Keep going until
All five rows and the full test suite pass, and you have watched one real local delivery fail, wait, and succeed.

## Return
Candidate revision, changed files, the five rows with actual results, the output that shows the restart test fails without your change, and any doubt you still have.

## Stop and report when
The job table cannot hold the retry state without changing columns other jobs use. Send what you found and the smallest change you would make. Keep working on the refusal rule meanwhile.
```

## Check before sending

- Could a capable stranger with only this text and the workspace start now, and know when to stop?
- Does every reference say why it is there, and does every acceptance row have a concrete expected result?
- Would a lazy version of the work fail at least one acceptance row? If not, add the row that catches it.

For Review, use the same headings. Finished result becomes the claims to verify, Read first lists the candidate and the intent, and Return asks for a verdict with reproducible findings. Leave out the implementer's own reasoning so the reviewer forms an independent view.
