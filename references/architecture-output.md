# Architecture output: learn from the Paseo example

Use [Paseo architecture, illustrated](paseo-architecture-illustrated.md) as the
concrete example for architecture presentation. Read its relevant architecture
sections before outlining, using the selection below rather than inheriting the
whole document's curriculum. Reuse material already read in the current context;
short follow-up questions do not require another full guide.

The supplied document describes a particular Paseo snapshot. It is a writing and
layout example, not verified evidence about the project being studied, an official
contract, or a promise that its own facts are still current. Even when studying
Paseo, inspect the target revision rather than treating the example as current truth.

The skill covers purpose, differentiation, usage and architecture only. Do not copy
the example's standalone execution walkthrough, package/repository maps, build/test
chapters or next-reading curriculum. Do not add design reviews, practice exercises
or understanding checks. Brief component interactions and source citations support
architecture; they do not create extra stages.

## What to learn from the example

| Example section | Teaching technique | How to adapt it |
| --- | --- | --- |
| [Preface and contents](paseo-architecture-illustrated.md#contents) | Establish audience, scope, revision, evidence conventions and document navigation. | Identify the actual target and inspected revision; make long architecture explanations navigable. |
| [The short version](paseo-architecture-illustrated.md#1-the-short-version) and [Words you will meet](paseo-architecture-illustrated.md#2-words-you-will-meet) | Establish the user problem and vocabulary before internal names. | Use the target's realistic usage context and define only relevant terms; an analogy must map to real components. |
| [System context](paseo-architecture-illustrated.md#3-paseo-and-the-world-around-it), [layers](paseo-architecture-illustrated.md#4-inside-the-system-the-layers) and [process model](paseo-architecture-illustrated.md#6-inside-the-daemon-process-model-and-responsibilities) | Separate external boundaries, logical organization and independently running parts. | Explain responsibilities and arrow meanings; do not turn an import graph into a deployment diagram. |
| [Lifecycle](paseo-architecture-illustrated.md#8-the-life-of-an-agent) and [subsystem explanations](paseo-architecture-illustrated.md#9-providers-talking-to-coding-agents) | Explain component roles, interfaces, state ownership and relationships with focused visuals. | Use the target's actual components; do not invent a daemon, provider registry, relay or plugin system. |
| [Where data lives](paseo-architecture-illustrated.md#20-where-data-lives) and [When things go wrong](paseo-architecture-illustrated.md#23-when-things-go-wrong) | Make relevant persistence, ownership and failure boundaries visible. | Explain these as architectural properties, without a separate code inventory or ordered function trace. |

## Shape the architecture explanation

Within architecture, use an outside-in order suited to the target:

- A brief scope statement, inspected revision and necessary vocabulary.
- System context: users, external dependencies and the project boundary.
- Internal responsibilities, interfaces and actual runtime/process boundaries.
- Component relationships and relevant state ownership, configuration, authority,
  failure boundaries or operating modes.

These organize the architecture area, not additional learning stages. The complete
walkthrough still covers only purpose, differentiation, usage and architecture.
For a small library, several concepts may fit in one section; a complex system may
need multiple architectural subsections. Finish with a concise recap and evidence
limits, not another curriculum. Do not copy the example's 25-chapter count, length
or diagram count.

## The pattern inside a substantial chapter

Follow the example's teaching rhythm without repeating boilerplate mechanically:

- **In simple words.** Explain the part's job, why it matters and its place in the
  system before naming unfamiliar types or acronyms.
- **A focused picture, when useful.** Answer one architectural question. State what
  nodes, boundaries and arrows mean and what the reader should take away.
- **Responsibilities and relationships.** Explain what the part provides and
  consumes, which neighbors it communicates with, and what state or boundary it owns.
- **Source evidence.** Cite inspected paths and symbols beside architectural claims,
  without turning them into a separate file index or learning route.

Not every subsection needs a diagram or all these labels. A glossary or compact
component-responsibility table may help; neither should replace the explanation.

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
| How do components exchange data or messages? | A focused component-interaction or data-flow view, without a separate function-by-function trace. |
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
- Markdown tables use pure Markdown only—never `<br>`, `<br/>`, or raw HTML in
  table cells or headers. Pair each table locally as an English table above its
  matching Simplified Chinese table, separated by a blank line. Keep every row on
  one physical source line with intact delimiter rows, matching column counts, and
  escaped literal pipes (`\|`). Never insert literal newlines inside a row, add
  alternating translation rows inside one table, or create language columns. Use
  `English / 中文` in the same cell only if a single table is explicitly requested.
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

- Can a newcomer explain the user problem, realistic usage and how the main parts fit?
- Are context, logical organization and runtime/process boundaries distinguished?
- Do the important component explanations cover responsibilities and relationships?
- Do diagrams and prose describe the same inspected system with consistent names?
- Does the output end within the four-area scope, with citations rather than added
  inventories, exercises or quizzes?
- Are depth and chapter count appropriate to the target, with no imported Paseo facts?
- Are bilingual pairs, table structure, navigation and unverified checks handled
  according to the main skill rather than copied blindly from the example?

Use [the architecture-output acceptance scenarios](../tests/architecture-output.md)
when evaluating changes to this guidance. A mechanically well-formed document is
not proof that its explanation is correct or that a reader has mastered the project.
