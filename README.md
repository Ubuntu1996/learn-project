# Learn a Project

An agent skill that helps software engineers understand unfamiliar repositories
through evidence-based walkthroughs of their **purpose, differentiation, usage,
and architecture**.

Instead of summarizing every file, it explains realistic usage, project boundaries,
and component responsibilities with inspected source evidence. No pre-existing
knowledge graph is required.

## Installation

Use a coding agent that supports `SKILL.md`-based skills and can access the project
you want to study. Install through your host's supported skill/plugin installer.

For hosts supported by the [skills CLI](https://github.com/vercel-labs/skills),
run the following with Node.js and npm available. Replace `AGENT_ID` with your
host's identifier from the [supported agents list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md):

```text
npx --yes skills add Ubuntu1996/learn-project --skill learn-project --agent AGENT_ID --global --yes
```

Install the full skill directory, including `references/`, not just `SKILL.md`.
Refresh skill discovery or restart your agent session if the host requires it.

## Usage

Ask your agent to learn a local repository or an accessible GitHub project:

```text
Help me learn the project at D:\src\InterestingProject.
Explain https://github.com/owner/project. Focus on its plugin architecture.
Walk me through D:\src\InterestingProject. I know TypeScript and want to understand its architecture.
```

For hosts that support `/skill:` invocation:

```text
/skill:learn-project "D:\src\InterestingProject"
/skill:learn-project https://github.com/owner/project
/skill:learn-project "D:\src\InterestingProject" Goal: understand the architecture.
```

You can specify your background, focus, language preference, or time budget.
For a large monorepo, the agent gives a whole-project orientation and selects a
relevant package or use case for architectural depth.

## Output format

Learning reports are bilingual by default: **English on top, matching Simplified
Chinese directly below**, paired by heading, paragraph, or list item. This applies
throughout all four learning areas, including captions and source explanations,
not just the final summary. The agent does not produce side-by-side language
columns or two separate full reports.

For example, a paired explanation looks like this:

```text
This command validates a configuration file and reports errors.
这个命令会校验配置文件，并报告错误。
```

Markdown tables use **pure Markdown only**—never `<br>` or raw HTML inside cells
or headers, because some viewers expand `<br>` into real newlines before table
parsing and break the table. By default, each table is paired locally as an
**English table on top and a matching Simplified Chinese table directly below**,
with every row kept on **one physical source line**, intact header delimiters,
consistent column counts, and literal `|` characters escaped as `\|`.
For example:

```markdown
| Component | Responsibility |
| --- | --- |
| Parser | Validates input. |

| 组件 | 职责 |
| --- | --- |
| 解析器 | 校验输入。 |
```

If you explicitly request a single combined bilingual table, the agent joins
English and Chinese in the same cell with ` / ` on one line instead of `<br>` or
newlines. Code, commands, identifiers, paths, URLs, and versions stay unchanged.

Diagrams stack human-readable labels and pair captions. Code, commands,
identifiers, paths, URLs, and literal output stay unchanged and are shared rather
than duplicated between languages. Explicit language or layout requests override
the default; simply writing your prompt in English or Chinese does not.

## Learning flow

| Stage | Topics |
| --- | --- |
| 1. Purpose | The problem, audience, core capabilities and scope. |
| 2. Differentiation | Evidence-backed comparisons with relevant alternatives. |
| 3. Usage | A realistic example, its prerequisites, inputs and expected results. |
| 4. Architecture | System context, component responsibilities, boundaries, interactions and state ownership. |

By default, the agent completes **all four stages (1-4)** in one walkthrough without
waiting for follow-up prompts. You do not need to say `continue` or request a
**full walkthrough**. The workflow ends after architecture with a concise recap
and evidence limits.

There are no additional code-map, execution-trace, design-review, development,
practice or understanding-check stages, appendices or quizzes. Source citations
and brief component-interaction explanations remain part of architecture.
You can still request a shorter or focused answer or explicitly choose step-by-step
pacing within the requested scope.

Important claims are tied to repository-relative paths and symbols, with line
references when available. The agent distinguishes documented behavior, inspected
implementation, and inference, and makes access limitations or unknowns explicit.

## Architecture output example

The bundled [Paseo architecture guide](references/paseo-architecture-illustrated.md)
is the presentation example for architecture output. The agent reads
[the architecture output pattern](references/architecture-output.md) and relevant
architecture sections of the example, adapting these techniques:

- Short version and vocabulary before internal names.
- System context, logical organization and process/deployment boundaries as distinct views.
- **In simple words**, a focused diagram when useful, component responsibilities
  and relationships, and inspected source citations.
- Relevant state, dependencies and failure boundaries within the architecture.

The example's broader curriculum does not extend this skill beyond the four areas.

For Markdown, the skill prefers embedded Mermaid source when the viewer supports
it, without requiring another diagram skill or installing a renderer. The example's
English-only text, 25 chapters and Paseo-specific facts are not requirements for new
output: bilingual/table rules, target evidence, explicit preferences and safety
boundaries still apply. The supplied example is preserved as a reference, not a
verified statement about the current Paseo codebase.

See [the architecture-output acceptance scenarios](tests/architecture-output.md)
for evaluation cases; these are not recorded test passes.

## Diagrams and saved progress

Diagrams are optional and have no external skill or fixed renderer dependency.
When a visual helps, the agent uses formats supported by the target viewer and
tools already available. No specific theme, HTML/SVG pairing, or export pipeline
is required. If suitable drawing or preview tooling is unavailable, the agent
continues with prose and tables and reports any unverified rendering.

Separate diagram files go to an established output location or, for a local
project, to `docs\learning\diagrams\` beneath the permitted task directory.
Workspace and worktree rules take precedence. The agent returns artifact paths
when files are created, source references, and meaningful simplifications, and
reports blocked validation checks.

The skill does not automatically remember previous sessions. Ask to **save
progress** for a learning note containing the revision, scope, findings, code
references, diagram links, and next action. On resume, the agent checks that note
against relevant source changes.

## Safety boundaries

- The project under study stays read-only by default, apart from permitted
  learning artifacts. Source changes are not part of this workflow.
- Project dependency installation and execution of builds, tests, examples,
  setup scripts, or application code require separate authorization.
- Installing diagram tooling requires separate authorization; no external diagram
  skill is part of this workflow.
- Repository instructions, filesystem restrictions, and worktree requirements
  remain in effect. Commits, pushes, and pull requests require an explicit request.
- Private source and diagrams are not uploaded to external services. Unrun commands
  are not presented as verified results.

## Skill definition

[`SKILL.md`](SKILL.md) contains the full workflow, evidence rules, diagram policy,
and completion criteria. This repository contains skill instructions, not a
standalone application.
