# Factory

Factory packages the Dark_Factory engineering workflow as an Agent Skill. It chooses a route based on the task, from a focused local fix through Plan, Implement, and independent Review.

For a frontend design change, Plan captures the running application and uses those screenshots to generate images of the proposed design. Implementation starts after the owner approves the relevant images. The same references guide review.

## Install

### Codex

Paste this into a Codex chat.

```text
$skill-installer Install https://github.com/Suraj-creation/factory-skill/tree/v1.0.0/skills/factory
```

If Factory is missing from the skill picker after installation, restart Codex. [Codex skill installation and discovery](https://learn.chatgpt.com/docs/build-skills)

### Manual download

1. Download and extract the [v1.0.0 ZIP](https://github.com/Suraj-creation/factory-skill/archive/refs/tags/v1.0.0.zip).
2. Copy the complete `skills/factory` directory into your personal skill directory. Codex discovers user-wide skills in `~/.agents/skills/` and project-specific skills in `.agents/skills/` at the repository root. Other Agent Skills-compatible tools can import the same folder through their own skill installation mechanism.
3. Open your target project and invoke Factory.

## Use

```text
$factory Add thread history to the existing chat screen. Keep delivery local.
```

You can also ask for a plan, a review of an existing change, or a focused bug fix. Screenshots and reference-based image generation require the corresponding tools in your environment. Factory uses your project's normal development commands and granted permissions.

The [orchestration workflow](orchestrator/ORCHESTRATION.md) describes the full flow. To use it directly, download it, open your target project, and ask your agent to follow the file. The [skill entry point](skills/factory/SKILL.md) and its bundled references provide the callable version.
