# Module: Discussion Summary

Use when the user requests meeting minutes, a workshop recap, an executive summary, or "key discussion points." Produce Markdown that converts cleanly to Word.

## Output structure

### 1. Meeting metadata
| Field | Value |
|---|---|
| Title | (from transcript or ask) |
| Date | (from transcript or ask) |
| Attendees | Name — role (if known) |
| Facilitator |  |
| Purpose | 1–2 sentence statement |

### 2. Executive summary
3–5 bullets capturing the most important outcomes for a stakeholder who did not attend. Lead with decisions and direction, not topics.

### 3. Key discussion points
Group by topic, not chronologically. For each topic use an H4 heading and include:
- **What was discussed** — 2–4 neutral bullets.
- **Different views or trade-offs** — only if raised.
- **Outcome / direction** — or explicitly state "No decision."

### 4. Decisions made
| # | Decision | Rationale | Owner | Date |
|---|---|---|---|---|

A decision is something the group committed to. Discussion alone is not a decision — do not promote it.

### 5. Action items
| # | Action | Owner | Due | Status |
|---|---|---|---|---|

Every action needs an owner. If the transcript names no owner, mark `[OPEN QUESTION: owner]` and add it to section 6.

### 6. Open questions / parked items
Bullet list. Each item must be answerable by a named person or a defined research task.

### 7. Risks & dependencies surfaced
Bullets. Include only items explicitly raised in the source. Do not invent risks.

### 8. Sources & references
Bullet list of any documents, URLs, or systems referenced during the meeting.

## Rules
- Never attribute a view to a person unless the transcript explicitly names them.
- Distinguish "discussed" from "decided." Most discussion is not a decision.
- Ignore tangents unless they affect scope. Note in-scope tangents in section 6.
- Tag each item with a transcript reference where available: `[00:14:32 – Sarah]` or `[p.3, sec.2]`.
- Keep neutral tone. Do not editorialize ("the team rightly decided…" — remove "rightly").
- If the transcript is sparse or fragmented, produce only the sections supported by content and call out the rest in a final "Not Covered" note.

## Quality check before delivering
- Could a stakeholder who didn't attend act on this without watching the recording? If no, revise.
- Is every decision linked to a rationale? If no, flag.
- Is every action owned and dated? If no, flag.
