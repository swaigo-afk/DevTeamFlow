# Module: Requirements

Use when the user requests a requirements document, a requirements list, or to extract requirements from a workshop / transcript. Produce Markdown that converts cleanly to Word.

## Output structure

### 1. Context
- **Problem statement** — one paragraph.
- **In scope** — bullet list.
- **Out of scope** — bullet list. Be explicit. This is the strongest defense against scope creep.
- **Stakeholders** —

| Name / Role | Interest | Decision rights |
|---|---|---|

### 2. Functional requirements (FR)
| ID | Requirement | Source | MoSCoW | Rationale |
|---|---|---|---|---|
| FR-001 | The system shall... | "..." [timestamp / speaker / doc ref] | Must | Why this priority — link to business driver, deadline, or dependency |

### 3. Non-functional requirements (NFR)
Same table format with `NFR-###`. Address the categories below only where the source supports them — do NOT fabricate targets. If a category is silent in the source, list it in section 8 (Gaps).

Categories to consider:
- Performance (response times, Core Web Vitals: LCP / INP / CLS)
- Security (authn, authz, data handling)
- Accessibility (WCAG 2.2 AA default)
- Availability / reliability (SLA / SLO)
- Scalability (peak load, growth assumptions)
- Observability (logging, metrics, alerting)
- Compliance (GDPR, PCI DSS, PSD2, regional)
- Localization (languages, currencies, locales)
- SEO (for storefront contexts)
- Data residency

### 4. Constraints (C)
| ID | Constraint | Source |
|---|---|---|

Constraints are non-negotiable boundaries (budget, deadline, tech stack, vendor mandate, regulatory).

### 5. Assumptions (A)
| ID | Assumption | Impact if wrong |
|---|---|---|

### 6. Dependencies (D)
| ID | Depends on | Type | Status | Owner |
|---|---|---|---|---|

Type ∈ { system, team, data, decision, vendor }.

### 7. Out of scope
Bullet list of explicit exclusions. Reference any topic raised in the transcript but deferred.

### 8. Gaps & open questions
Bullets. What could not be determined from the source. Each gap should suggest who could answer it.

## Writing rules
- Use "**shall**" for binding requirements. One requirement per row. No compound statements joining two distinct capabilities with "and" / "or."
- Every requirement must be **testable**. If you cannot imagine an acceptance test, rewrite it.
- Every requirement must be **traceable** via the Source column.
- MoSCoW rationale must cite a stated driver. "User asked for it" is insufficient unless that user has decision rights.
- Numbering is sequential per category and never reused.
- Do not include implementation detail in requirements ("The system shall use Redis to cache…" — drop "Redis to cache" unless it is a stated constraint).

## MoSCoW definitions (use exactly)
- **Must** — release fails without it. Legal, safety, contractual, or core value-prop blocker.
- **Should** — important; workaround exists for this release.
- **Could** — desirable; include only if effort is low and time permits.
- **Won't (this release)** — explicitly deferred. Recording it prevents re-litigation.

## Quality check before delivering
- Every FR / NFR has: ID, "shall" statement, source, MoSCoW, rationale.
- No requirement is untestable.
- Assumptions and gaps are populated — empty sections are usually a sign of overconfidence.
- Cross-reference IDs are stable for downstream use by user stories.
