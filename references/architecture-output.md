# Architecture output: learn from the Paseo example

Use [Paseo architecture, illustrated](paseo-architecture-illustrated.md) as the
concrete example for architecture presentation. Read the full example before
outlining a full architecture walkthrough, not only its contents or opening diagram.
If it has already been read in the current context, reuse that reading; short
follow-up questions do not require another full guide or another complete read.

The supplied document describes a particular Paseo snapshot. It is a writing and
layout example, not verified evidence about the project being studied, an official
contract, or a promise that its own facts are still current. Even when studying
Paseo, inspect the target revision rather than treating the example as current truth.

## What to learn from the example

| Example section | Teaching technique | How to adapt it |
| --- | --- | --- |
| [Preface and contents](paseo-architecture-illustrated.md#contents) | Explain the audience, scope, revision, evidence conventions and reading route before the detail. | Identify the actual target and inspected revision; give long architecture output working navigation. |
| [The short version](paseo-architecture-illustrated.md#1-the-short-version) and [Words you will meet](paseo-architecture-illustrated.md#2-words-you-will-meet) | Establish the user problem and vocabulary before internal names. | Use the target's concrete input/result and define only terms the reader will need. An analogy is optional and must map to real components. |
| [System context](paseo-architecture-illustrated.md#3-paseo-and-the-world-around-it), [layers](paseo-architecture-illustrated.md#4-inside-the-system-the-layers) and [process model](paseo-architecture-illustrated.md#6-inside-the-daemon-process-model-and-responsibilities) | Separate external boundaries, logical organization and things that run independently. | Explain each view and its arrow meanings; do not turn an import graph into a deployment diagram. |
| [One end-to-end run](paseo-architecture-illustrated.md#7-one-agent-run-from-prompt-to-streamed-timeline) | Tell one story twice: a plain-language flow, then an ordered interaction trace. | Trace one real target example through input, decisions, transformations, result and remaining cleanup, with nearby code evidence. |
| [Lifecycle](paseo-architecture-illustrated.md#8-the-life-of-an-agent) and [subsystem explanations](paseo-architecture-illustrated.md#9-providers-talking-to-coding-agents) | Give each important concept its own explanation, focused visual, mechanisms and invariants. | Use the target's subsystem names and actual responsibilities; do not manufacture a daemon, provider registry, relay or plugin system. |
| [Where data lives](paseo-architecture-illustrated.md#20-where-data-lives) and [When things go wrong](paseo-architecture-illustrated.md#23-when-things-go-wrong) | Make persistence, ownership, failure and recovery understandable, not incidental footnotes. | Explain relevant state and one consequential failure; omit genuinely inapplicable machinery. |
| [Package map](paseo-architecture-illustrated.md#21-the-package-map) and [repository tour](paseo-architecture-illustrated.md#22-a-tour-of-the-repository) | Put reference maps after the reader understands the roles. | Group real paths by responsibility and explain when to read them; do not dump every file. |
| [Build, test and ship](paseo-architecture-illustrated.md#24-build-test-and-ship) and [Where to go next](paseo-architecture-illustrated.md#25-where-to-go-next) | Finish with a practical route from understanding to safe development. | Use target-backed commands and goal-to-code/docs links. Commands remain instructions unless execution is authorized and observed. |

## Shape the architecture explanation

Use an outside-in reading order, adapting the depth and chapter count:

1. A short purpose statement, audience/scope, revision and vocabulary.
2. System context: users, external dependencies and the project boundary.
3. Internal responsibilities, entry points and actual runtime/process boundaries.
4. One complete workflow, first in plain words and then in a code-backed trace.
5. Focused chapters for important subsystems, explaining mechanisms rather than
   just naming components. Connect each chapter to the same overall mental model.
6. Relevant state, lifecycle, configuration, authority, failures and operating modes.
7. Code/package maps, development instructions and a goal-oriented reading route.

These are organizing principles, not mandatory headings or a second coverage
checklist. Retain the main skill's requested learning scope, comparisons, design
trade-offs, practice and self-check. For a small library, several topics may fit in
one section. Do not reduce a complex service to one overview picture and two bullets
per subsystem: give its distinct concepts substantive explanations. Do not copy the
example's 25-chapter count, length or diagram count.

## The pattern inside a substantial chapter

Follow the example's teaching rhythm without repeating boilerplate mechanically:

- **In simple words.** Explain the part's job, why it matters and how it relates to
  the running example before naming unfamiliar types or acronyms.
- **A focused picture, when useful.** Answer one architectural question. State what
  nodes, boundaries and arrows mean and what the reader should take away.
- **Mechanism and consequences.** Explain inputs, decisions, transformations,
  outputs, state ownership and interactions. Include the invariants or trade-offs
  that change behavior and what happens when an important assumption fails.
- **Where in the code.** Give inspected paths and symbols beside the explanation.
  A path list or component/role table is a reference aid, not the explanation itself.

Not every chapter needs a diagram or all these labels. A glossary, code map or
next-reading table can stay compact. The goal is that the reader can explain the
system without opening every source link.

## Diagrams belong beside the explanation

For Markdown architecture output, prefer fenced `mermaid` diagrams when supported
by the target viewer, as in the example. Write the diagram source directly; this is
a format preference, not a requirement to load another skill, install a renderer,
export HTML/SVG pairs, or upload source to a rendering service. Honor an explicit
format preference and the main skill's safety and artifact-location rules.

Choose the diagram type for the question:

| Question | Appropriate view |
| --- | --- |
| Who uses the system and what is external? | Context flowchart with explicit boundaries. |
| What are the internal responsibilities or dependencies? | A focused component/layer view with meaningful arrows. |
| What happens to this input, in what order? | A workflow overview and, where useful, a separate sequence diagram. |
| How does an entity change state? | A state diagram with real transitions and guards. |
| What data is stored and how is it related? | A data-flow or entity/relationship diagram backed by inspected storage code. |

Do not reuse one large graph for every question or invent boxes/arrows to imitate
the example. Distinguish logical dependencies from runtime calls and deployment
units. Keep diagrams small enough to read, introduce them in the prose, and keep
names consistent across views.

If viewer support or a rendered preview is unavailable, state that limitation and
retain a complete prose/table explanation. Diagram source is not proof of successful
rendering. Do not install tools automatically or block the walkthrough on a diagram.

## Keep the existing output and evidence rules

- The example is English-only; generated output still uses English above matching
  Simplified Chinese unless explicitly overridden. Translate human-readable labels
  and captions, not identifiers, code, paths or executable commands. Do not generate
  separate English and Chinese copies of the entire guide or diagram source.
- Markdown table rows stay on one physical source line. Pair languages within a
  cell as `English<br>中文`, or `English / 中文` if line-break markup is unsupported.
  Do not add a separate translation row, break a cell across source lines, translate
  delimiter rows or change column counts. Escape literal pipes when needed.
- Adapt all facts, file paths, numbers, commands, state machines, protocol names and
  security claims to the inspected target. Do not execute the example's commands or
  inspect an unrelated Paseo checkout merely because it appears in the example.
- The example's "code wins" wording does not override repository instructions or
  owner contracts. Distinguish observed implementation, documented intent and
  inference; explain disagreements rather than silently resolving them.
- Keep source links near their claims and make saved-document links resolve from
  the output directory. Verify contents anchors against the actual headings.
- Do not claim to have generated, rendered, tested or verified anything that was not
  observed. The example's apparent confidence is not a substitute for evidence.

## Review before delivery

Check the actual output, not merely its outline:

- Can a newcomer retell the user problem and one complete workflow?
- Are context, logical organization and runtime behavior distinguished?
- Do the important subsystem chapters teach mechanisms, ownership and consequences?
- Do diagrams and prose explain the same inspected system with consistent names?
- Are package/code maps useful after the explanation rather than replacing it?
- Are depth and chapter count appropriate to the target, with no imported Paseo facts?
- Are bilingual pairs, table structure, navigation and unverified checks handled
  according to the main skill rather than copied blindly from the example?

Use [the architecture-output acceptance scenarios](../tests/architecture-output.md)
when evaluating changes to this guidance. A mechanically well-formed document is
not proof that its explanation is correct or that a reader has mastered the project.
