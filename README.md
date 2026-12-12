# UX Engineering Skill

**Build software around how people work—not just how interfaces look.**

[![License: MIT](https://img.shields.io/badge/license-MIT-16a34a)](LICENSE)
[![GitHub Release](https://img.shields.io/github/v/release/nhamdu/hn-ux-engineering-skill)](https://github.com/nhamdu/hn-ux-engineering-skill/releases)
[![GitHub Stars](https://img.shields.io/github/stars/nhamdu/hn-ux-engineering-skill?style=flat&logo=github)](https://github.com/nhamdu/hn-ux-engineering-skill/stargazers)
[![Agent Skills](https://img.shields.io/badge/standard-Agent%20Skills-475569)](https://agentskills.io/)
[![Install with npx](https://img.shields.io/badge/install-npx%20skills-0f766e)](#quick-start)
[![Claude Code](https://img.shields.io/badge/agent-Claude%20Code-d97757)](#claude-code)
[![Codex](https://img.shields.io/badge/agent-Codex-334155)](#codex-and-cursor)
[![ChatGPT](https://img.shields.io/badge/agent-ChatGPT-0f766e)](#chatgpt)

A self-contained, workflow-first Agent Skill for UX engineering, usability, interaction design, information architecture, cognitive load reduction, modern UI, accessibility, human factors, and evidence-based usability testing.

[Quick Start](#quick-start) · [How It Works](#how-it-works) · [Capabilities](#core-capabilities) · [Examples](#example-prompts) · [Definition of Done](#definition-of-done) · [Read the Skill](skills/ux-engineering/SKILL.md)

## Quick Start

With Node.js and npm available, install using the open-source [Skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add nhamdu/hn-ux-engineering-skill
```

Choose your supported agent and installation scope when prompted. No custom runtime or build process is required by the skill itself.

Then ask your agent:

> Apply the ux-engineering skill to this feature. Analyze the user journey, design the interactions, implement the experience, test it in a real browser when available, and resolve blocking usability findings before completion.

## Why this skill exists

AI coding agents often treat UX as a visual styling exercise. Attractive colors, typography, layouts, and components do not guarantee that users can discover a feature, understand it, complete a task, recover from mistakes, or work efficiently.

UX Engineering starts with the user's objective, not the screen. It prioritizes the complete journey before visual implementation and requires evidence that the resulting experience works.

| Aesthetics-first approach | UX Engineering approach |
| --- | --- |
| Start with layout, colors, and components | Start with users, goals, tasks, and context |
| Design individual screens | Architect complete journeys across screens and roles |
| Make an interface look cleaner | Reduce unnecessary effort without losing capabilities |
| Check whether controls function | Evaluate discoverability, efficiency, recovery, and accessibility |
| Treat a screenshot or passing build as completion | Require applicable tests, evidence, review, and remediation |

Modern UI remains important—but it must serve usability, not substitute for it.

## How it works

The skill guides the agent from a feature request through workflow analysis, interaction design, implementation, and evidence-based acceptance. The depth of each stage scales with the scope and risk of the change.

```mermaid
flowchart TD
    A([Feature request or existing UI]) --> B

    subgraph P1["01 · Understand & architect"]
        B["Identify users, goals and context"] --> C["Analyze journeys and optimize workflows"]
        C --> D["Define information architecture and reduce cognitive load"]
    end

    subgraph P2["02 · Design the experience"]
        E["Define interactions, states and recovery"] --> F["Assess accessibility and human factors"]
        F --> G{"Pre-implementation review"}
    end

    subgraph P3["03 · Build & validate"]
        H["Implement with the design system"] --> I["Engineering self-testing"]
        I --> J["Real-browser, goal-only journey testing"]
        J --> K["Independent usability review"]
    end

    subgraph P4["04 · Accept or remediate"]
        L{"Applicable UX criteria satisfied?"}
        M["Fix findings and update tests"]
        N(["UX accepted"])
        O(["Escalate · acceptance remains blocked"])
    end

    D --> E
    G -->|Ready| H
    G -->|Revise| C
    K --> L
    L -->|Yes| N
    L -->|No| M
    M -->|Retest| H
    M -->|No progress within budget| O

    classDef entry fill:#334155,stroke:#64748b,color:#ffffff
    classDef analysis fill:#dbeafe,stroke:#3b82f6,color:#1e3a8a
    classDef design fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    classDef build fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef decision fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef success fill:#166534,stroke:#15803d,color:#ffffff
    classDef blocked fill:#fee2e2,stroke:#dc2626,color:#991b1b

    class A entry
    class B,C,D analysis
    class E,F design
    class H,I,J,K build
    class G,L decision
    class N success
    class M,O blocked
```

When browser tools or independent reviewers are unavailable, the agent must report the validation gap rather than claim acceptance based on unexecuted tests. The skill defines a process; the host environment determines what can actually be executed and enforced.

## Core capabilities

| Discipline | What the skill evaluates |
| --- | --- |
| Workflow architecture | User goals, task flows, alternatives, role handoffs, entry and exit points |
| Information architecture | Navigation, labeling, hierarchy, findability, discoverability |
| Cognitive load | Unnecessary decisions, memory burden, repetition, context switching |
| Interaction design | Actions, states, feedback, defaults, error prevention and recovery |
| Modern UI | Visual hierarchy, density, responsive behavior, design-system consistency |
| Accessibility | Keyboard operation, focus, screen readers, applicable WCAG requirements |
| Human factors | Error prevention, interruption recovery, context preservation, clinical safety where relevant |
| Usability evaluation | Heuristic evaluation, cognitive walkthroughs, independent review |
| Browser testing | Goal-only journeys, synthetic personas, observed behavior and reproducible evidence |
| UX acceptance | Capability preservation, findings, remediation, retesting, current evidence |

## Installation options

### Claude Code

Install into the current project:

```bash
npx skills add nhamdu/hn-ux-engineering-skill -a claude-code
```

Or install globally for all projects:

```bash
npx skills add nhamdu/hn-ux-engineering-skill -a claude-code -g
```

Invoke `/ux-engineering` or ask Claude to apply the skill to a specific task.

### Codex and Cursor

```bash
# Codex
npx skills add nhamdu/hn-ux-engineering-skill -a codex

# Cursor
npx skills add nhamdu/hn-ux-engineering-skill -a cursor
```

### ChatGPT

Where native skill installation is supported, upload the `ux-engineering` skill directory in the supported format. Otherwise, upload [SKILL.md](skills/ux-engineering/SKILL.md) to a ChatGPT Project and instruct ChatGPT to read and apply the file for relevant user-facing work. Availability and execution capabilities depend on the account and workspace.

### Other agents

Use the installation conventions of your agent's [Agent Skills](https://agentskills.io/) implementation, or provide `SKILL.md` as task context. The Skills CLI can also prompt you to select a supported agent.

<details>
<summary>Manual installation for Claude Code (without the Skills CLI)</summary>

Clone the repository, then copy the skill to your personal skill directory:

```bash
git clone https://github.com/nhamdu/hn-ux-engineering-skill.git
cd hn-ux-engineering-skill
mkdir -p ~/.claude/skills/ux-engineering
cp skills/ux-engineering/SKILL.md ~/.claude/skills/ux-engineering/SKILL.md
```

For a single project, copy the file into that project's `.claude/skills/ux-engineering/SKILL.md` instead.

</details>

### Update or remove

For installations managed by the Skills CLI:

```bash
npx skills update ux-engineering
npx skills remove ux-engineering
```

Use `-g` for the corresponding global scope when needed. See the [Skills CLI documentation](https://github.com/vercel-labs/skills) for available commands and options.

## Example prompts

Use the skill at any point in the development lifecycle.

**Design or redesign a workflow**

> Apply `ux-engineering` to redesign our scheduling workflow. Analyze the current and proposed journeys, compare alternatives, preserve existing functionality, and reduce avoidable navigation and cognitive load.

**Implement a frontend feature**

> Apply `ux-engineering` before implementing this feature. Define interaction states and error recovery, build within our design system, test the completed journey in a real browser, and resolve blocking usability findings.

**Audit an existing application**

> Apply `ux-engineering` to audit our application. Use goal-only tasks for representative user roles. Identify friction, discoverability issues, accessibility failures, unnecessary context switches, and opportunities to improve the experience. Separate observations from inferred concerns.

**Review a pull request**

> Review this pull request against the skill's acceptance criteria. Verify capability preservation, usability, accessibility, workflow efficiency, and current test evidence. Distinguish observed evidence from inferred concerns and identify blocking findings.

## Definition of done

The skill defines 15 acceptance criteria covering user goals, workflow efficiency, discoverability, capability preservation, interaction behavior, context preservation, visual usability, accessibility, safety, testing, independent review, and current evidence. Requirements scale with scope and risk.

At a glance, acceptance requires:

- [ ] The experience supports the actual user objective and relevant roles.
- [ ] The workflow is discoverable, efficient, and preserves legitimate capabilities.
- [ ] Interaction states, feedback, error recovery, and context preservation are addressed.
- [ ] Modern UI and applicable accessibility and human-factors requirements are satisfied.
- [ ] Applicable functional and browser-based usability tests have actually been executed.
- [ ] Required independent reviews are complete, and blocking findings have been fixed and retested.
- [ ] Evidence is current and any unverified requirements are explicitly reported.

The checklist summarizes the full acceptance contract in [SKILL.md](skills/ux-engineering/SKILL.md); it does not replace it.

### Make UX mandatory in your project

Add the following to `AGENTS.md`, `CLAUDE.md`, or your existing engineering governance:

> For all user-facing changes, load and apply the ux-engineering skill before implementation and throughout validation. Satisfy all applicable acceptance criteria, test actual behavior using approved tools, and resolve blocking findings before completion. Missing required evidence blocks acceptance.

For programmatic PR or CI enforcement, integrate this policy with your repository's required checks, review process, and test evidence.

## Repository structure

```text
hn-ux-engineering-skill/
├── README.md
├── LICENSE
└── skills/
    └── ux-engineering/
        └── SKILL.md
```

The complete methodology is contained in one skill file. No third-party skills are required.

## Limitations

This is a methodology, not an executable CI gate, browser driver, accessibility certification, or clinical safety certification. It does not install browser dependencies, grant permissions, or prove that a test was executed.

Browser execution, subagents, and automated gates depend on the host's available tools and permissions. Synthetic AI persona evaluations do not replace validation with representative human users. Integrate the skill with your own governance, tools, and release requirements for automated enforcement.

## References

The skill draws on established usability and human-factors methodologies, including:

- [Nielsen's 10 usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- Don Norman, *The Design of Everyday Things*
- [Cognitive walkthroughs](https://www.nngroup.com/articles/cognitive-walkthroughs/)
- ISO 9241, ergonomics of human-system interaction
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [NISTIR 7741](https://doi.org/10.6028/NIST.IR.7741) and [NISTIR 7804](https://doi.org/10.6028/NIST.IR.7804), for EHR usability and human factors where applicable
- [Agent Skills specification](https://agentskills.io/specification)

## Contributing

Issues and pull requests are welcome. Please include concrete workflow examples, reproducible usability findings, or evidence supporting proposed changes. Preserve the distinction between usability engineering and visual styling, and avoid introducing unnecessary dependencies.

- [Report an issue or suggest an improvement](https://github.com/nhamdu/hn-ux-engineering-skill/issues)
- [Submit a pull request](https://github.com/nhamdu/hn-ux-engineering-skill/pulls)
- [View releases](https://github.com/nhamdu/hn-ux-engineering-skill/releases)

If this skill is useful in your projects, consider starring the repository to help other developers discover it.

## License

MIT — see [LICENSE](LICENSE).
