# Module: Process Flow Diagram (Mermaid)

Use when the user requests a process diagram, flow chart, user journey, sequence diagram, state diagram, or any visual representation of a process, interaction, or system landscape.

## Pick the right diagram type

| Need | Mermaid type |
|---|---|
| Linear or branching business process | `flowchart TD` (top-down) or `flowchart LR` (left-right) |
| User journey across touchpoints / emotions | `journey` |
| System-to-system interaction over time | `sequenceDiagram` |
| Lifecycle of an entity (order, ticket, account) | `stateDiagram-v2` |
| High-level system landscape with ownership | `flowchart LR` with `subgraph` per owner |
| Phased rollout / timeline | `gantt` |
| Hierarchy / decomposition | `flowchart TD` |

Default to `flowchart` if uncertain. If the source supports more than one diagram type, ask the user which view they need first.

## Output rules
- Wrap every diagram in a fenced block: ` ```mermaid ` ... ` ``` `.
- Provide a 1–2 sentence **caption above** the diagram explaining what it shows and the perspective (current state, future state, user view, system view).
- Provide a **legend below** if non-obvious shapes, colors, or subgraphs are used.
- Below the diagram, list **assumptions and unknowns** that shaped the design (`[INFERRED]`, `[OPEN QUESTION]`).
- If producing more than one diagram, give each a stable label (`Figure 1`, `Figure 2`) so other deliverables can cite them.

## Authoring rules
- **Node IDs**: short, snake_case, lowercase — `order_placed`, not `Order Placed Step 1`.
- **Node labels**: human-readable in square brackets — `order_placed[Order placed]`.
- **Decision nodes**: rhombus, phrased as a yes / no question — `eligible{Order eligible?}`.
- **Start / end nodes**: stadium shape — `start([Customer requests refund])`, `done([End])`.
- **Edge labels**: annotate conditional behavior — `eligible -->|Yes| process` / `eligible -->|No| reject`.
- **Direction**: pick TD or LR for the whole diagram. Do not mix.
- **Size**: keep one diagram to one screen. If it exceeds ~15 nodes, split into linked diagrams or use `subgraph` to chunk.
- **Swim lanes**: `subgraph` per actor or system.
- **Async / system boundaries**: use dotted edges `-.->` or note the protocol on the label.

## Example: order refund flow (current state)

> Caption: Current-state process for handling a customer-initiated refund request, from intake to resolution.

```mermaid
flowchart TD
  start([Customer requests refund]) --> verify{Order eligible?}
  verify -->|No| reject[Reject and inform customer]
  verify -->|Yes| partial{Partial or full?}
  partial -->|Full| full_refund[Process full refund]
  partial -->|Partial| partial_refund[Process partial refund]
  full_refund --> notify[Send confirmation email]
  partial_refund --> notify
  reject --> done([End])
  notify --> done
```

> Assumptions: eligibility check is a manual CS step `[INFERRED]`; refund routing rules are not described `[OPEN QUESTION]`.

## Example: checkout journey (user view)

```mermaid
journey
  title Guest checkout — current state
  section Cart
    Review cart: 4: Shopper
    Apply promo code: 3: Shopper
  section Checkout
    Enter shipping: 3: Shopper
    Choose delivery: 4: Shopper
    Enter payment: 2: Shopper
  section Confirmation
    Review order: 4: Shopper
    Receive email: 5: Shopper
```

Score 1–5 captures effort or satisfaction. Use the score the transcript supports; otherwise note it as inferred.

## Example: system sequence (data flow)

```mermaid
sequenceDiagram
  actor Shopper
  participant Storefront
  participant OMS
  participant PSP as Payment provider
  Shopper->>Storefront: Submit order
  Storefront->>PSP: Authorize payment
  PSP-->>Storefront: Auth response
  Storefront->>OMS: Create order
  OMS-->>Storefront: Order ID
  Storefront-->>Shopper: Confirmation
```

## Copilot rendering note
GitHub Copilot Chat may not render Mermaid inline depending on client and version. The source block renders in:
- VS Code (Markdown Preview Mermaid Support extension)
- GitHub Markdown preview (README, PR, issue, wiki)
- mermaid.live (paste source)
- Notion, Obsidian, many other tools

Always output the source — never describe a diagram in prose as a substitute.

## When NOT to produce a diagram
- Source describes fewer than 3 distinct steps or actors. A list is clearer.
- The user asked for a diagram but the transcript describes a single screen or static concept — propose a wireframe outline or component breakdown instead and flag the substitution.
- The flow is purely conceptual ("we want to be more customer-centric") — push back and ask for the underlying process.

## Quality check before delivering
- Does the diagram make the source easier to understand than text alone? If no, do not include it.
- Are all actors / systems labeled?
- Are decision branches exhaustive (every diamond has a path for each plausible answer)?
- Are inferences flagged below the diagram, not hidden inside it?
