# Brief Gap Check (run before writing)

Last reviewed: 2026-10

## Purpose
Most rework comes from writing on an incomplete brief. This step reads the brief and returns the questions that must be answered before any copy is written. Guessing to fill a gap is not allowed; a gap becomes a question or an explicitly labeled assumption.

## Procedure
1. Identify the output type: app or software, email or notification, onboarding or form. If more than one applies, list them all.
2. Extract from the brief: goal, audience, screens or messages in scope, device and platform, market and language, existing voice or glossary, design-system limits, legal or regulated category, success measure.
3. For each item not found, write a question.
4. For each screen or message in scope, list the states it needs (for example empty, loading, error, success) and mark each: covered by the brief, inferable with a stated assumption, or unknown.
5. Return the gap report. Do not write copy until the writer has answered or accepted the assumptions.

## Gap report format (hard)
```
Type(s): …
Blocking questions (cannot write without):
- …
Non-blocking questions (will assume if unanswered):
- Question … → Assumption if unanswered: …
Coverage check:
| Screen / message | States required | Covered | Assumed | Unknown |
| … | … | … | … | … |
```

## Standard questions by category
Use only the ones the brief leaves open.

### Scope
- Which screens or messages exactly? Is there a flow map or list?
- Which states are in scope: all, or only the happy path?
- Is this new copy, a rewrite, or a shortening pass? If a rewrite, what is wrong with the current copy?

### Goal and measure
- What should change after this ships (drop-off at step X, support tickets about Y, activation)?
- How will it be judged?

### Audience and context
- Who is the user, what do they already know, and what are they doing right before this screen?
- Device: mobile, desktop, both? Any accessibility requirements beyond the default?
- Market(s) and language(s)? Will it be translated, and from which source?

### Constraints
- Design-system character limits per component, or a link to the component library?
- Truncation behavior at the largest supported font size?
- Existing glossary, voice guidelines, banned words?
- Legal or regulated category (payments, health, children, insurance, government)? Approved legal strings that must be reused?

### System behavior
- What does the system actually do in each error case, and can it recover?
- What data is saved when the user leaves mid-flow?
- Timeouts, rate limits, lockouts: what are the real values?
- For notifications: what triggers each message, how often can it fire, and in which channels?

### Ownership
- Who approves: legal, design, product? In what order?
- Who answers engineering questions about system behavior?

## Rules
- A question about system behavior is always blocking; copy that describes behavior the writer has not confirmed is a defect.
- Character limits are blocking for mobile buttons, tabs, and push notifications; non-blocking elsewhere, with a typical value as the stated assumption.
- Market and legal category are blocking for anything involving payment, personal data, health, or children.
- Keep the report short. Five sharp blocking questions beat twenty generic ones. If the brief is complete, say so in one line and proceed.
