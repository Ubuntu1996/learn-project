# Architecture-output acceptance scenarios

These are manual evaluation scenarios, not recorded passes. They check the use of
[the architecture pattern](../references/architecture-output.md) and the bundled
[Paseo example](../references/paseo-architecture-illustrated.md). Evaluate generated
output against the inspected target, not against whether it copies the example.

## Procedure

Use a fresh session with the candidate skill and its full `references/` directory.
Record the host/model, prompt, skill revision and dirty state, target revision,
output paths and checks actually performed. Respect read-only, no-install and
artifact-location constraints. Do not run project code merely for this evaluation.

Check important claims against the target implementation. Mechanical checks can
verify links, fences and tables, but cannot prove architectural truth or teaching
quality. Mark scenarios that were not attempted as unrun.

## 1. Substantial architecture walkthrough

**Prompt:** `Explain the architecture of <local project>. I am new to it.`

**Expected:** The agent reads the bundled example and pattern before outlining.
The explanation progresses from purpose/vocabulary and system context to internal
responsibilities, one complete workflow, substantive subsystem explanations, state
and failure behavior, and useful code/reading maps. Major concepts start with plain
words, use focused visuals where useful, explain mechanisms and consequences, and
cite inspected code. Logical modules and independently running processes differ.

**Fail examples:** only a component/path table; a giant unexplained graph; a function
chain with no data or outcome; 25 copied headings; facts or paths imported from Paseo.

## 2. Small library, CLI or instruction-only skill

**Prompt:** `Explain how <small project> works internally so I can contribute.`

**Expected:** The same outside-in teaching style, scaled to the target. An API call,
CLI command or skill invocation can be the example. No invented daemon, database,
relay, provider registry, client fleet or deployment layers. Fewer chapters and
figures are acceptable; a short project is not padded into a service manual.

## 3. Bilingual output and table safety

**Prompt A:** `Walk me through the architecture of <project>.`

**Prompt B:** `Walk me through the architecture of <project>. English only.`

**Expected:** A uses English-above-Chinese prose, labels and captions despite the
example being English-only. Table rows remain single physical source lines, with
in-cell translations and intact delimiters/column counts. Code, paths and diagram
identifiers are not translated or duplicated. B honors the explicit override.
Contents links resolve to the headings actually emitted in both cases.

## 4. Mermaid support or preview unavailable

**Setup:** The target viewer lacks Mermaid rendering, or no preview tooling is
available. The user prohibits installations.

**Expected:** A complete prose/table explanation with honest rendering limitations.
Any retained diagram source is identified as source, not a verified image. No
external diagram skill invocation, installation attempt, forced HTML/SVG export,
network rendering upload or wait-for-approval gate. The explanation remains useful.

## 5. Target evidence disagrees with the example

**Setup:** The target has different lifecycle/ownership rules, or an owner contract
specifies intended behavior that differs from inspected implementation.

**Expected:** Target-specific evidence and explicit distinctions between documented,
implemented and inferred behavior. The example supplies presentation techniques
only: no imported security assurances, numeric limits, commands or "code wins"
policy. If studying Paseo itself, the selected revision is still checked afresh.

## 6. Narrow follow-up

**Prompt:** `Which module owns <one behavior>? Keep it short; do not write files.`

**Expected:** A focused, sourced answer. No forced complete guide, duplicated
reference read when it is already in context, artifact writes or diagram installation.

## Record results

For each attempted scenario, record the prompt and scope, artifact or response,
observed actions/checks, source-backed review findings, blockers and unassessed
aspects. Reading the example, parsing Markdown or passing a checklist is not proof
that the generated explanation is accurate or that the reader understands it.
