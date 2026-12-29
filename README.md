# Factory

Factory packages the Dark_Factory engineering workflow as an Agent Skill. One Plan agent talks to you in plain language, picks the lightest route for the task, and writes acceptance tests from your intent before the code. Separate Implement and Review sessions start only when the work needs them.

For a new screen or a redesign, Plan shows you pictures of the proposed design based on the running application. Without an image tool it makes mock pictures instead. Implementation starts after you approve them.

## What Factory coordinates

- **Migrations.** Give it one or more source repositories. Factory [studies how each one really works](skills/factory/references/source-study.md), finds every subsystem its core capabilities need, decides what to adopt, merge, or skip for your product, and sets a checkable target that beats the source.
- **Tested plans.** Before a large build starts, a fresh reader tries to break the plan, and Factory corrects what it finds.
- **Parallel work.** At most two writers work at once, on separate branches, and each finished slice is merged and checked before the next.
- **Review by risk.** Low-risk changes merge when their acceptance tests pass. Changes to permissions, secrets, money movement, stored data, or public contracts get an independent review.
- **Skills on demand.** The [routing guide](skills/factory/references/skill-routing.md) names one skill for each gap, so a run loads only what a step needs.

## Install

### Any supported agent

This installs Factory for your user account. Name the agents you use.

```text
npx skills add Suraj-creation/factory-skill -g --agent claude-code codex cursor github-copilot
```

The [skills CLI](https://github.com/vercel-labs/skills) puts the folder in `~/.agents/skills/`, which Codex, Cursor, and GitHub Copilot read directly, and links it for Claude Code. It installs the latest version on the main branch.

### Codex

Paste this into a Codex chat.

```text
$skill-installer Install https://github.com/Suraj-creation/factory-skill/tree/v1.3.0/skills/factory
```

If Factory is missing from the skill picker after installation, restart Codex. [Codex skill installation and discovery](https://learn.chatgpt.com/docs/build-skills)

### Manual download

1. Download and extract the [v1.3.0 ZIP](https://github.com/Suraj-creation/factory-skill/archive/refs/tags/v1.3.0.zip).
2. Copy the complete `skills/factory` directory into your personal skill directory. Claude Code reads `~/.claude/skills/`. Codex discovers user-wide skills in `~/.agents/skills/` and project-specific skills in `.agents/skills/` at the repository root. Other Agent Skills-compatible tools can import the same folder through their own skill installation mechanism.
3. Open your target project and invoke Factory.

## Use

```text
$factory Add thread history to the existing chat screen. Keep delivery local.
```

You can also ask for a plan, a review of an existing change, or a focused bug fix. Screenshots and reference-based image generation require the corresponding tools in your environment. Factory uses your project's normal development commands and granted permissions.

Invoke `$factory` in Codex or `/factory` in Claude Code with your task to use the bundled workflow. Factory selects the relevant procedures and uses available tools and helpers within your permissions. Owner approvals still apply. The [orchestration workflow](orchestrator/ORCHESTRATION.md) documents the same process. The [migration procedure](skills/factory/references/production-migration.md) and [delegation procedure](skills/factory/references/delivery.md#steer-workers) are bundled with [SKILL.md](skills/factory/SKILL.md).
