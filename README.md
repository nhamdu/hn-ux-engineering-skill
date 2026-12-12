# UX Engineering Skill

**Build software around how people work—not just how interfaces look.**

A self-contained Agent Skill for UX engineering, workflow architecture, interaction design, information architecture, cognitive load reduction, accessibility, human factors, and evidence-based usability testing.

## Why this skill exists

AI coding agents often treat UX as a visual styling exercise. Attractive colors, typography, layouts, and components do not guarantee that users can find a feature, understand it, complete a task, recover from mistakes, or work efficiently.

This skill prioritizes the complete user journey before visual implementation, then requires evidence that the resulting experience works.

## What it covers

- User goals, role-based journeys, task analysis and workflow alternatives
- Information architecture, navigation and discoverability
- Cognitive load, interaction patterns, feedback, states and error recovery
- Modern UI, visual hierarchy, responsive behavior and design-system consistency
- Accessibility, clinical safety and human factors where applicable
- Heuristic evaluation and cognitive walkthroughs
- Functional and real-browser usability testing, when tools are available
- Independent review, remediation, retesting and evidence-based acceptance criteria

## Install

The skill is in [`skills/ux-engineering/SKILL.md`](skills/ux-engineering/SKILL.md). Download this repository or copy that file into a skill directory named `ux-engineering`.

### Claude Code

For personal use, run from the root of a downloaded or cloned copy of this repository:

```sh
mkdir -p ~/.claude/skills/ux-engineering
cp skills/ux-engineering/SKILL.md ~/.claude/skills/ux-engineering/SKILL.md
```

For a single project, copy the skill into that project's `.claude/skills/ux-engineering/SKILL.md` instead.

Invoke `/ux-engineering` or ask Claude to apply the skill to a specific task.

### ChatGPT

Where native skill installation is supported, install the `ux-engineering` skill directory using the supported upload format. Otherwise, upload `SKILL.md` to a ChatGPT Project and add an instruction to read and apply it for relevant user-facing work.

### Other agents

Use the installation conventions of your agent's [Agent Skills](https://agentskills.io/) implementation. Alternatively, provide the Markdown file as task context. Browser execution, subagents, and automated gates depend on the host's available tools and permissions.

## Example prompts

- Apply `ux-engineering` to redesign our scheduling workflow. Preserve existing functionality and reduce avoidable navigation and cognitive load.
- Apply `ux-engineering` before implementing this feature, test the completed journey in a real browser, and resolve blocking usability findings.
- Review this pull request against the skill's acceptance criteria. Distinguish observed evidence from inferred concerns.

## Definition of done

The skill defines 15 acceptance criteria covering user goals, workflow efficiency, discoverability, capability preservation, interaction behavior, context preservation, visual usability, accessibility, safety, testing, independent review, and current evidence. Requirements scale with the scope and risk of the change.

For mandatory application, add the following to your project-level agent instructions:

> For all user-facing changes, load and apply the ux-engineering skill before implementation and throughout validation. Satisfy all applicable acceptance criteria, test actual behavior using approved tools, and resolve blocking findings before completion. Missing required evidence blocks acceptance.

## Limitations

This is a methodology, not an executable CI gate, browser driver, accessibility certification, or clinical safety certification. It does not install dependencies, grant permissions, or prove that a test was executed. Synthetic AI persona evaluations do not replace validation with representative human users. Integrate the skill with your own governance, tools, and release requirements for automated enforcement.

## References

The skill includes methodological references to Nielsen's usability heuristics, Norman's interaction principles, cognitive walkthroughs, ISO 9241, WCAG 2.2, and NIST EHR usability guidance. It does not require third-party skills to be installed.

## Contributing

Issues and pull requests are welcome. Please include concrete workflow examples, reproducible usability findings, or evidence supporting proposed changes. Preserve the distinction between usability engineering and visual styling.

## License

MIT — see [LICENSE](LICENSE).
