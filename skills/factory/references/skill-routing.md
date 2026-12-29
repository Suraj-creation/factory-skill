# Skill and tool routing

Load a skill when the work reaches a gap you can name and the skill closes it. Each load costs context and adds rules that can conflict with the project or with each other.

1. Name the gap in one sentence. If the project's code or docs already answer it, load nothing.
2. Pick one skill from the row that matches. Load it in the role and at the moment the gap appears.
3. If the skill is not installed, use an installed equivalent or do the method yourself. A missing skill does not block the run.
4. In an assignment prompt, name a skill together with the event that should trigger it.

## Engineering

| Gap | Load | Role | Leave it out when |
| --- | --- | --- | --- |
| A source repository is too large to follow with search | `graphify` | Plan or a helper | Its core paths can be read directly |
| Something fails and the cause is unknown | `systematic-debugging` | Implement | Reading the code already shows the cause |
| New behavior needs a test and the approach to testing is unclear | `test-driven-development` | Implement | Plan already supplied the acceptance tests |
| Several designs are viable and the choice has lasting cost | `brainstorming` | Plan | The owner or the codebase has already chosen |
| A module boundary or interface has to be designed | `codebase-design` | Plan | The change stays behind an existing interface |
| Terms or rules of the business conflict | `domain-modeling` | Plan | The glossary or code is consistent |
| An external API or claim could change the plan, or the source's method is weak and a better one may exist | `research` | Plan | One official page answers it. Read that page directly. |
| Many dependent steps cross several sessions | `writing-plans` | Plan | The spec's slice list already gives the order |
| The owner asks to be interviewed in depth | `grilling` | Plan | One or two direct questions are enough |
| A diff needs independent review | `code-review` | Review | No Review is required |
| The reviewed change affects access or secrets | `security-review` | Review | The change has no security effect |
| Review findings need judgment before fixing | `receiving-code-review` | Implement | The finding is reproducible and clearly right |
| A second writer needs its own checkout | The host's worktree control, or `using-git-worktrees` | Plan | There is one writer |
| An integration is risky, or a rule must never break | Read [100x practices](100x.md), which says when the `100x` skill itself is worth loading | Implement | Ordinary tests cover the risk |

Factory already handles orchestration, verification, and merging. Leave out skills that bring their own version of those, such as `subagent-driven-development`, `dispatching-parallel-agents`, `executing-plans`, and `finishing-a-development-branch`.

## Frontend

The product's design system sets how things look, and it wins over any skill. A small change that follows an existing pattern needs no design skill. A new screen, panel, or flow does: load `shape` in Plan to settle its purpose, content, and states, then at most one build skill in Implement. A design system does not answer those questions by itself.

| Stage and gap | Load |
| --- | --- |
| Plan: any new screen, panel, or flow, or a redesign of how people move through one | `shape` |
| Plan: the product has no comparable pattern and references could change the design | `design-research`, with a design reference connector if one is available |
| Implement: building a new or redesigned product screen such as a dashboard, form, or settings page | `impeccable` |
| Plan or Implement: a new landing or marketing page | `design-taste-frontend` in place of `impeccable` |
| Plan or Implement: a native mobile app | `mobile-app-design` |
| Implement: scroll-linked motion where GSAP is in use or approved | `gsap-scrolltrigger` |
| Implement: other GSAP work | `gsap-react` in React, otherwise `gsap-core` |
| Implement: motion without GSAP that a simple transition cannot cover | `animate` |
| Implement: 3D scenes | The one `threejs-*` skill that matches the problem |
| Implement: a measured React performance problem | `vercel-react-best-practices` |
| Review: the owner asks for an interface audit, or accessibility is a stated requirement. Otherwise compare the result with the approved pictures. | `web-design-guidelines` |

Skills that set overall taste compete with each other. Use only one of `impeccable`, `design-taste-frontend`, `hallmark`, `high-end-visual-design`, and `ui-ux-pro-max` in a run, unless the owner names another. Single-aspect skills such as `typeset`, `layout`, `colorize`, `polish`, and `delight` are for a request about that aspect.

## Tools and connectors

| Tool | Use it when | Leave it out when |
| --- | --- | --- |
| Browser | A visible change needs capturing or checking, or a user journey needs testing | The work has no user interface |
| Image generation | Plan needs prototype pictures | An existing pattern settles the look |
| Design reference connector | Plan lacks a suitable pattern in the product | A design system answers the question |
| Library documentation connector | The installed version's behavior is uncertain | The repository already shows the usage |
| Database connector | The task concerns the schema or real data shape. Use a branch or test copy. | Code and migrations answer the question |
| Code map, one per run | A large repository has to be searched. `graphify update <folder>` builds one locally without a model. Run it on a disposable copy, because it writes there. Then use `graphify explain` and `graphify path`, and confirm in the code. | The files are few enough to read |
| Language server or Serena | Every caller and dependency of one entry point is needed | Imports and text search show them |
| `ast-grep` | Every place with the same code shape is needed, such as all route registrations | Text search finds them |
| Issue tracker or chat connector | The request points to a ticket or thread | The request is self-contained |

Tools act within the owner's grant. Finding a connector does not authorize writes through it.
