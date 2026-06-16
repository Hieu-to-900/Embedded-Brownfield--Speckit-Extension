# Brownfield Analysis: [FEATURE NAME]

**Feature Directory**: `[specs/NNN-feature-name/]`

**Created**: [DATE]

**Status**: Draft — AS-IS baseline prior to specification

**Input**: Ticket — see **Original Ticket** below.

---

## Ticket Summary

<!--
  1-3 sentence restatement of what the ticket asks for.
  Plain language. No solution, no design.
-->

[Restate the ticket in 1–3 sentences.]

---

## Business Context

<!--
  Why this ticket exists. Customer impact, regression, certification, roadmap commitment, etc.
  If the ticket does not state this, write "Not stated in ticket" and add an entry to Unknowns.
-->

[Why this matters. Where the pressure is coming from.]

---

## Acceptance Criteria

<!--
  Verbatim or near-verbatim list from the ticket.
  Do NOT invent acceptance criteria. If the ticket has none, write "None provided" and add to Unknowns.
-->

- [AC-1]
- [AC-2]
- [AC-3]

---

## Original Ticket

<!--
  The raw ticket body, or the URL plus a retrieval note.
  Reproduce verbatim — do not paraphrase here.
-->

```text
[Paste the raw ticket text here, or the URL + retrieval status.]
```

---

## Current Behavior

<!--
  How the relevant subsystem behaves TODAY, grounded in code you have actually read.
  Every named function, struct, or constant must have a backing entry in Code References.
  Describe behavior, not intent. Cite specific paths.
-->

[Describe the current behavior of the subsystems the ticket touches. Reference Code References by number, e.g. (see Code Ref [1]).]

---

## Affected Modules

<!--
  Logical modules likely to be touched by this change.
  Per module: name, brief role, embedded layer classification, confidence note.
  Layer must be one of: HAL | Driver | RTOS | Application | unclear.
  If layer is unclear, add the question to Unknowns.
-->

| Module | Role | Layer | Notes |
|--------|------|-------|-------|
| [module-name] | [one-line role] | [HAL/Driver/RTOS/Application/unclear] | [confidence note] |

---

## Relevant Files

<!--
  Files a reviewer or implementer will need to read.
  One file per line. Each line: `path — one-line reason this file is relevant`.
  Use paths relative to repository root.
-->

- `[path/to/file.c]` — [why it matters]
- `[path/to/file.h]` — [why it matters]

---

## Dependency Observations

<!--
  What this subsystem depends on and what depends on it.
  For each dependency, note execution context: ISR / Task / Both / Unclear.
  This is a prompt-level concern, not validated automation — flag uncertainty rather than guessing.
-->

**Upstream (this subsystem depends on)**:

- [dependency] — context: [ISR/Task/Both/Unclear] — [note]

**Downstream (depends on this subsystem)**:

- [consumer] — context: [ISR/Task/Both/Unclear] — [note]

**Build variants observed**:

- [build flag or variant macro, e.g. `CONFIG_UART_DMA`, `STM32F4xx`] — [where it gates behavior]

---

## Assumptions

<!--
  Things you concluded but could not verify directly from code.
  One assumption per line. Be specific.
-->

- [Assumption 1]
- [Assumption 2]

---

## Unknowns

<!--
  Questions a human reviewer must answer before specification proceeds.
  One question per line. Prefer "unknown" over confident-but-wrong.
-->

- [Question 1?]
- [Question 2?]

---

## Code References

<!--
  Numbered list. Every named function/struct/constant cited above must appear here.
  Format: `[N] path:line — short note`
  Line numbers required when the reference points to a specific function or symbol.
-->

1. `[path/to/file.c:LINE]` — [what is at this location]
2. `[path/to/file.h:LINE]` — [what is at this location]
