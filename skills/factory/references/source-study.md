# Study the source, then advance it

Use this with [production migration](production-migration.md) when the request covers more than one small feature: a subsystem, a whole application, several sources, or a source too large to read in one sitting. For a single large feature, limit steps 2 and 7 to what that feature touches.

The goal is the strongest version of each core capability inside the host. The source shows what is possible. Ours combines the best of every source, what the host already does well, and better methods where they exist.

## Understand

1. **Choose the version.** Compare the latest release with the newest commit through the log and the diff. Look first at safety, permissions, storage, and public interfaces, because main branches lose features and gain unfinished ones. Record the choice and what differs.
2. **List everything by script.** Take top-level folders, packages, routes, commands, jobs, tools, screens, plugins, and side folders such as `contrib` and `examples` from the code, then add what the README names. Keep the list for step 7.
3. **Trace what really works.** Follow each core journey from entry point to effect. Find the callers: code that nothing calls or feeds is an idea, not a feature. Check every documented claim about safety, privacy, approval, learning, and limits in the chosen version. Look for where it breaks: restart, two users at once, wrong role, hostile input, realistic size, a failing outside service. Mark each statement confirmed, inferred, or gap.

Give independent areas of a large source to read-only helpers, and ask for capability, entry point, path and symbol, callers, weaknesses, dependencies, and what they did not open. Check in the code every claim that decides something. A code map finds code faster, but it does not replace reading it. [Skill routing](skill-routing.md) names the tools.

## Advance

4. **Find everything the capability needs.** Copying only the visible part is why ports disappoint. For each capability that lands, list its needs and mark each one *host has it*, *extend*, or *build*, with the host path:

   | Needs | Look for |
   | --- | --- |
   | Data | Fields, tables, history, indexes, files |
   | Running parts | Scheduler, worker, queue, live connection, separate program, device access |
   | Intelligence | Models, prompts, callable tools, memory, evaluation cases |
   | Outside services | Accounts, keys, callbacks, cost, rate limits |
   | Control | Permission, approval, stop, undo, activity record |
   | People | Screen, notification, setup, empty and error states |
   | Operation | Logs, limits, update, removal |

   A need shared by several capabilities becomes an early slice.
5. **Prove each gap in the host.** Search by behavior, since the host may have the same thing under another name. Then ask whether that part is strong enough for its new job. A permission check, approval, or queue that was safe before can be unsafe behind a more powerful feature.
6. **Design the better version.** Write three lines for each core capability:
   - **Source today:** what it does and where it breaks.
   - **Ours:** the design, naming what comes from each source, the host, or a better method. Search for a newer technique or maintained library when the source's method is the weak point.
   - **Proof:** a check the source would fail and ours must pass, or a number to beat.

   Where sources overlap, choose one design, say why, and add the best ideas of the others. The host ends with one engine, one store, and one control for each job. If ours only matches the source, say so.

## Close the plan

7. **Check coverage.** Core capabilities come in unless the host already does them better or they work against its vision. Difficulty is a reason to slice, not to drop. Compare the list from step 2 with the decision table by script: each item has a decision or a note that it only supports another. Name every deferred or skipped core capability to the owner, so they can overrule it.
8. **Let a fresh reader try to break the plan** before the owner sees it. Start one read-only helper with only the plan and the repositories, and ask:
   - Starting the first slice tomorrow, what would you have to ask? Do the named files, functions, and fields exist and behave as described?
   - Which capabilities have no decision, or a wrong one? Which statements are wrong?
   - How could each permission or safety rule be broken as designed? Try other entry points, other roles, and automation acting on its own output.
   - Which state has no way out, such as rejected, failed, or unknown? Which part of the plan is too long or hard to follow?

   Confirm each finding in the code and correct the plan. If a correction changes permissions, approval, money, or stored data, have that part read once more. Record in the plan and tell the owner in one line what the check changed, or that it is still open because no helper was available.
