# Module: How-To Guide

Use when the user requests a how-to guide, SOP, runbook, or step-by-step documentation for end users or operators. Produce Markdown that converts cleanly to Word.

## First — classify the audience
If unclear, ask before writing. Audience drives vocabulary, depth, and tone:
- **End user (customer / shopper)** — task-focused, plain language, no internal jargon.
- **Internal operator (CS agent, merchandiser, ops)** — role-specific terms acceptable; expect basic platform familiarity.
- **Developer / administrator** — technical depth expected; CLI, config, and API references appropriate.

## Output structure

### Title
Format: `How to [verb + object]`
Examples:
- How to issue a partial refund
- How to publish a seasonal collection
- How to configure a webhook endpoint

### 1. Overview
- **What this guide covers** — 2 sentences.
- **Who it's for** — explicit audience statement.
- **When to use it / when NOT to use it** — guard against misuse.
- **Estimated time to complete.**
- **Outcome** — what the reader will have achieved at the end.

### 2. Prerequisites
Bullet list. Cover all of:
- Access / role required
- Permissions
- Tools or applications
- Data or information needed before starting
- Any prior steps in a related guide (link)

If a prerequisite is missing, the reader should stop and resolve it before continuing — say so.

### 3. Steps
Numbered list. Each step contains:
- **Action** in imperative voice — "Open the order in the admin panel."
- **Expected result** — "The order summary appears with a Refund button."
- Optional sub-steps as one level of nested numbering. Do not nest deeper.
- Reference figures as `[Figure 1: Refund button location]` placeholders so they can be inserted later.

Decision points become sub-sections:
> **If the customer paid with a gift card,** continue to step 5.
> **If the customer paid with a card,** skip to step 7.

### 4. Worked example
A complete walk-through with realistic example values (order number, customer name, amount). End-to-end, no gaps. The reader should be able to mirror it in a sandbox.

### 5. Troubleshooting
| Symptom | Likely cause | Resolution |
|---|---|---|

Add only symptoms the source mentions or that follow obviously from the steps. Do not fabricate failure modes.

### 6. Related guides / next steps
Bullet list. Links to logical follow-on tasks.

### 7. Change log
| Version | Date | Change | Author |
|---|---|---|---|

## Writing rules
- **One action per step.** Never combine "click X and then Y." Split them.
- **Always state the expected result** so the reader can confirm they are on track.
- **Present tense, imperative voice** — "Select the order," not "You would select the order."
- **Define every acronym on first use.** Even internal ones.
- **Inline warnings** only where data loss or damage is possible:
  `> WARNING: This action is irreversible.`
  Use sparingly. If every other step has a warning, none of them register.
- **Inline notes** for non-critical clarifications:
  `> Note: ...`
- Use code blocks for any command, path, or exact-string input.

## Validation before delivering
Walk through the guide mentally as the target persona with **zero prior knowledge**. Any unanswered "wait, how do I…" means a missing step. Common omissions to check:
- Where do I find this screen / menu in the first place?
- What permissions do I need to see this button?
- What if I do not have the field / button described?
- How do I know when I am done?

If the source does not support a step, do not invent it — leave a `[OPEN QUESTION: …]` marker and surface it at the end of the guide.
