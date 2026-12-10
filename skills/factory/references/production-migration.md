# Production migration

Use this procedure when an accessible source repository or a legacy implementation supplies behavior to an existing host. It covers a feature, a subsystem, and a whole application. Plan is the owner's point of contact. Use the same Factory route, delivery permissions, and checkpoint record throughout. For read-only assessment or a spec-only request, stop after delivering the requested findings or spec.

## Plan the migration

1. **Identify the two implementations.** Record the source URL or authorized path, exact revision, host checkout and base revision, intended capabilities, and requested endpoint. Inspect the host's instructions, uncommitted changes, contracts, build and test commands, and existing failures. For a migration within one repository, use the legacy implementation and the current host as the two baselines.
2. **Establish what can be reused.** Inspect source licenses, provenance, and any separately licensed dependencies, assets, models, or data before copying or distributing them. Record any required notices and the proposed reuse method. When terms or access are unresolved, isolate the affected work and surface the decision. Read source repositories as evidence. Review setup scripts and hooks before execution. Run any needed source probes in an authorized disposable environment with test data and scoped credentials.
3. **Trace actual entry points on both sides.** Follow user flows, APIs, CLI commands, and worker or event registrations through rules, dependencies, authorization, persistence, side effects, and failure behavior. Read manifests, configuration, tests, and schemas. Check dynamic registrations, generated code, and runtime integrations where they affect coverage. Cite paths or symbols at the pinned revision and label assumptions, unobserved behavior, and discovery gaps.
4. **Account for the requested capabilities.** Use a short mapping for a feature. For a whole application, reconcile visible journeys with routes, exports, jobs, admin flows, integrations, and tests. Give every discovered capability an explicit disposition and rationale. Bind intentional differences, exclusions, and deferrals to the accepted scope, and ask the owner about consequential scope changes. Trace business behavior exposed by a donor screen even when the host will present it differently.
5. **Choose host-owned boundaries.** Check for an existing host equivalent before adding a dependency or component. Choose among extending the host, depending on a maintained library, vendoring a bounded module, adapting through a host interface, calling an isolated service, or porting the behavior natively. Compare relevant runtime and dependency conflicts, data ownership, maintainability, latency, failure recovery, and rollback. Preserve agreed host contracts for identity, authorization, tenancy, APIs, schema, design, and operations.
6. **Write one migration spec.** Reuse the host's spec and status format. Record the capability map, source evidence, baseline, target interfaces, accepted differences, allowed actions, verification method, dependency order, rollout and rollback where applicable, and unresolved decisions. Establish compatibility for data formats and old readers or writers. Use additive schema changes and a staged cutover when systems need to coexist. Validate any backfill on disposable data before proposing a live change. Existing authority covers settled reversible work within scope.

Keep the discovery and migration spec proportional. A bounded port can use one short brief with a few mapping rows. For an application-wide migration, keep the map searchable and update it at each checkpoint.

Use [phase delegation](delivery.md#delegate-and-steer-work) for independent source and host investigations, implementation slices, and parity checks. Ask workers to surface dependency discoveries during the run, especially where a donor capability changes host UI, API, worker, or data contracts. Plan or the current phase parent resolves the shared contract before dependent work advances.

| Capability | Source and evidence | Host mapping and decision | Verification and status |
| --- | --- | --- | --- |
| Report export | Source revision, export handler, renderer, and reference fixtures | Adapt renderer behind host export service. Keep host authorization and storage. Allow generated job IDs to differ. | Compare report contents on matched inputs. Check forbidden access and retry behavior at the host entry point. Record candidate, result, and any blocker. |

For each row record a stable ID, dependencies, source evidence, the destination path or owner, the reuse method, intended behavior and allowed differences, checks, and result. Use separate statuses for planned, verified, implemented without verification, blocked, excluded, and deferred. If a full inventory is incomplete, report the gap and verified count against the known in-scope total.

### Select tools by the gap

| When | Use | Evidence to return |
| --- | --- | --- |
| Normal source and host discovery | Git, repository search, language tooling, manifests, and existing tests | Traces and contracts tied to both revisions |
| Fan-out is hard to trace with direct inspection | One already configured local code graph, such as Codebase Memory MCP, when authorized for both workspaces | Separate source and host indexes, coverage limits, and graph findings confirmed in source |
| The host already uses a spec tool | Its existing proposal and task format | One migration spec and checkpoint record for all roles |
| A repeated, well-understood syntax transformation is needed | One project-compatible codemod or structural search tool when available | Reviewed transformation, resulting diff, and real behavior checks |
| A complex port has an unresolved integration risk or a critical contract | [100x proof and verification practices](100x.md) with the host's test runner | One representative end-to-end slice and executable evidence for the behavior that must hold |

Factory can run this procedure with native tools. A missing optional tool calls for the native path. When a tool supplies essential evidence and no authorized substitute is available, record the specific blocker.

## Implement in dependency order

- **Prove a representative slice when risk warrants it.** Name the riskiest assumption and the operation a user must be able to complete. Exercise one vertical slice through the actual host API, UI, CLI, or worker. Run a source fixture or characterize the existing behavior and capture the host baseline. Use equivalent inputs and compare outputs, errors, and relevant side effects. Document differences in IDs, timing, order, or representation before comparison. Exercise a known-wrong fixture or an expected failure to show the check detects a meaningful difference.
- **Use the approved workspace and spec.** Keep source material isolated and writes in the host workspace selected by Factory. For frontend changes, apply Factory's screenshot-based prototype and approval procedure before editing the affected feature. For unexpected drift, use systematic debugging. Use test-driven development for regressions or new contracts that warrant a focused test, and a Git worktree when checkout isolation is needed. Each of these serves a different decision.
- **Integrate through real behavior.** Reuse coherent modules with proven terms, map errors and data deliberately, and wire each slice to the host entry point with permission checks and relevant retries. Pin reused source and dependencies. Record source revision and original paths, adaptations, notices, host paths, tests, and update ownership. Verify each slice before dependent work and update the checkpoint so another session can resume.

When the source cannot run, characterize behavior from its tests, fixtures, and code. Label the resulting evidence as characterization and identify which required runtime comparisons remain open. Keep independent safe work moving inside scope.

## Review and deliver

Independent Review checks the pinned host candidate against the agreed capability map and checks. Compare source and host behavior for every applicable capability. Exercise host regressions and relevant error paths, permission and tenant separation, state and persistence, jobs and retries, performance limits, and end-to-end user journeys. Run applicable focused checks, CI, and installation or deployment rehearsals in an authorized test environment. Separate inherited baseline failures from new failures.

Before reporting the integration complete, reconcile each in-scope capability with its acceptance evidence. Record any owner-approved scope change or exception with its effect on the verification claim. Report which checks ran, which revision they cover, and the verified count and denominator. Keep the requested delivery endpoint distinct from a production rollout. Use authorized release controls and confirm actual delivery when release is in scope.

### Research behind the choices

The [Anthropic migration kit](https://github.com/anthropics/code-migration-kit-with-claude-code) and the [Codex modernization guide](https://developers.openai.com/cookbook/examples/codex/code_modernization) support a representative pilot and observable parity checks. [Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html) and [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html) describe incremental replacement and compatibility during cutover.

[Reversa](https://github.com/sandeco/reversa) focuses on discovery and executable specifications. [Assimilate](https://github.com/Kian-hdr/assimilate) covers selected source reuse and target verification. Factory includes its own inventory and mapping, so these workflows are research references. [Codebase Memory MCP](https://github.com/DeusData/codebase-memory-mcp) is a conditional option for structural evidence. [OpenSpec](https://github.com/Fission-AI/OpenSpec) and [Spec Kit](https://github.com/github/spec-kit) are examples of spec formats a host may already use. [ast-grep](https://ast-grep.github.io/guide/introduction.html) is an example of a structural search and rewrite tool. Consult the actual source terms, such as the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), when deciding what can be reused.
