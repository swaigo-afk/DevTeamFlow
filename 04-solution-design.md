# Module: Solution Design Document

Use when the user requests a solution doc, design doc, technical write-up, or proposed approach. Produce Markdown that converts cleanly to Word. Stay platform-agnostic unless the user has provided a stack.

## Output structure

### 1. Summary
- **Problem** — one paragraph.
- **Proposed solution** — one paragraph.
- **Key trade-offs** — 3 bullets.

### 2. Goals & non-goals
Two bullet lists. Be explicit about non-goals. A non-goal is a thing reasonable readers might assume is included but is deliberately not.

### 3. Current state
- What exists today — systems, flows, gaps. Reference source quotes.
- Pain points — bullet list with source references.
- Current-state process diagram if the transcript supports one. Invoke `06-process-flow.md`.

### 4. Proposed solution
- Narrative description — 1–3 paragraphs.
- **Future-state process diagram** (Mermaid) — invoke `06-process-flow.md`.
- **Component / system view** — Mermaid `flowchart LR` with subgraphs grouping owned systems vs third-party.
- **Data flow** — where relevant, a sequence diagram showing actor → system → system → response.

### 5. UX considerations
Address only the categories the transcript supports. For digital / ecommerce contexts:
- **User journey changes** — entry points, key screens, exits, before / after comparison.
- **Touchpoints affected** — PDP, PLP, search, cart, checkout, account, order management, returns, CS, post-purchase email, app.
- **Personalization, merchandising, or content implications.**
- **Accessibility** — WCAG 2.2 AA default. Call out specific concerns (form labels, focus order, contrast, error messaging).
- **Mobile vs desktop** considerations — input method, viewport, performance budget.
- **Performance budget impact** — LCP, INP, CLS targets if discussed.
- **Content / copy implications** — new strings, tone, localization needs.

### 6. Technical landscape
- **Systems involved:**

| System | Role in solution | Owner | Current / new |
|---|---|---|---|

- **Integrations:**

| From → To | Protocol | Data | Sync / async | Frequency / volume |
|---|---|---|---|---|

- **Data model changes** — entities added or changed, brief field-level description.
- **Third-party services / vendors** — only those named in the source.
- **Environments affected** — dev, staging, prod, regional variants.

### 7. Dependencies & risks
- **Dependencies:**

| ID | Depends on | Type | Status | Owner |
|---|---|---|---|---|

- **Risks:**

| ID | Risk | Likelihood | Impact | Mitigation | Owner |
|---|---|---|---|---|---|

Use H/M/L for likelihood and impact. Be specific in mitigation — "monitor" is not a mitigation.

### 8. Alternatives considered
For each alternative discussed in the source (minimum 2 if any were discussed):
- **Option** — short name.
- **Pros** — bullets.
- **Cons** — bullets.
- **Why not chosen** — one sentence.

If no alternatives were discussed, note that explicitly and recommend revisiting.

### 9. Rollout & migration
- Phasing (phase 1 / 2 / 3) with what ships in each.
- Feature flags or dark launch strategy.
- Data migration approach.
- Rollback plan — must be specific, not "revert the deploy."
- Communication plan if the change affects users or operators.

### 10. Success metrics
- Quantitative — KPIs, conversion deltas, latency, error rates.
- Qualitative — user feedback channels.
- Measurement window and review cadence.
- Only include metrics traceable to a stated goal or transcript reference.

### 11. Open questions
Bullets. Each should be answerable by a named person or research task.

## Rules
- Platform-agnostic unless the user provided a stack. If they did, use the stack's exact terminology consistently.
- Never recommend specific vendors unless named in the source.
- Every claim about current state must cite a source.
- Diagrams accompany narrative, they do not replace it. Always include a 1–2 sentence caption.
- Keep the doc skimmable — if a section runs over a screen of prose, break it into sub-sections, tables, or diagrams.

## Quality check before delivering
- A new engineer joining the team could read this and understand what to build and why.
- Every risk has an owner and a non-trivial mitigation.
- Non-goals are populated.
- Alternatives section is honest — if only one path was considered, that is worth flagging.
