# Module: User Stories (Excel-ready)

Use when the user requests user stories, a backlog, or stories synthesised from a workshop. Output is a single Markdown table that pastes directly into Excel or Google Sheets with no reformatting.

## Output: one Markdown table

### Columns — exact order, exact headers

| ID | Epic | Persona | Story | Acceptance Criteria | Priority (MoSCoW) | Story Points (T-shirt) | Dependencies | Assumptions | Source |
|---|---|---|---|---|---|---|---|---|---|

## Field rules

**ID** — `US-###`, zero-padded, sequential. Never reuse.

**Epic** — short capability name (e.g., "Checkout", "Account", "Search", "Returns"). Group related stories under the same epic name. Keep epic names consistent across the backlog.

**Persona** — a named user type drawn from the transcript (e.g., "Returning customer", "Merchandiser", "CS agent", "Guest shopper"). If only "user" appears in the source, ask before defaulting.

**Story** — exactly one sentence in the form:
`As a [persona], I want [capability], so that [outcome].`
- The **outcome** is mandatory. If the source does not state one, infer the most likely outcome and append `[INFERRED]`.
- Capability must be user-facing behavior, not a technical task.
- Bad: "As a developer, I want to refactor the cart service so that code is cleaner." (not user-facing)
- Good: "As a returning customer, I want my cart to persist across devices so that I can complete checkout on mobile."

**Acceptance Criteria** — Gherkin / BDD. One or more scenarios per story, separated by a blank line within the cell:
```
Scenario: Happy path name
  Given [context]
  When [user action]
  Then [observable outcome]
  And [additional outcome]

Scenario: Edge / negative case
  Given ...
  When ...
  Then ...
```
- Cover happy path + at least one edge or negative case.
- **No implementation detail** — write "selects checkout," not "clicks the green Checkout button on the top right."
- Every `Then` must be verifiable by observing the system.
- If you find yourself writing more than three scenarios, consider splitting the story.

**Priority (MoSCoW)** — Must / Should / Could / Won't. Must align with the source's stated priorities or be explicitly inferred and flagged.

**Story Points (T-shirt)** — XS / S / M / L / XL. Only populate if the transcript discusses complexity, effort, or sizing. Otherwise leave blank and add a line to Assumptions: `Sizing not estimated in source.`

**Dependencies** — comma-separated story IDs (`US-004, US-009`), requirement IDs (`FR-012`), or named systems / teams (`OMS team`, `payment gateway upgrade`).

**Assumptions** — free text. Flag inferences explicitly with `[INFERRED]`.

**Source** — transcript reference: timestamp, speaker name, or document section. Every story must have one.

## Splitting and slicing rules
- **One outcome per story.** If the story has two distinct outcomes, split it.
- **Vertical slices over horizontal layers.** Each story should deliver standalone user value, not "build the API for X."
- **INVEST check** — Independent, Negotiable, Valuable, Estimable, Small, Testable. If a story fails INVEST, refactor.
- **Do not generate stories the transcript does not support.** An empty backlog beats a fabricated one.

## After the table

### Stories not generated
Bullet list of topics discussed in the transcript that did not produce a story, with a one-line reason:
- *Loyalty programme tier rules* — discussed but no decision; not actionable yet.
- *Subscription billing logic* — out of scope per facilitator.
- *Mobile app push notifications* — parked for next phase.

### Coverage summary
Brief table:
| Epic | # Stories | Must | Should | Could | Won't |
|---|---|---|---|---|---|

## Quality check before delivering
- Every story has a persona, capability, outcome, ≥1 BDD scenario, MoSCoW, source.
- No story contains implementation detail in the AC.
- "Stories not generated" section is populated (it almost always should be).
- IDs are sequential with no gaps.
