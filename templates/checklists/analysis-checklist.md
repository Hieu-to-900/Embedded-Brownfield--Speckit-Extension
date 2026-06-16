# Analysis Quality Checklist: [FEATURE NAME]

**Purpose**: Validate that `analysis.md` is a usable AS-IS baseline before proceeding to `/specify`.

**Created**: [DATE]

**Feature**: [Link to analysis.md]

---

## Ticket Capture

- [ ] **Ticket Summary** is 1–3 sentences and restates the ticket without proposing a solution
- [ ] **Business Context** is filled in OR an entry exists in **Unknowns** stating that the ticket does not provide it
- [ ] **Acceptance Criteria** are present OR an entry exists in **Unknowns** stating that the ticket does not provide them
- [ ] **Original Ticket** contains the raw ticket text (or URL with retrieval status), not a paraphrase

## Grounding

- [ ] Every named function, struct, constant, or macro mentioned in **Current Behavior**, **Affected Modules**, or **Dependency Observations** has a backing entry in **Code References**
- [ ] Every entry in **Code References** uses `path:line` format (line number present when pointing to a specific symbol)
- [ ] Every file listed in **Relevant Files** has a one-line reason for being listed
- [ ] No file paths appear that do not exist in the repository (spot-check 3 random entries)

## Embedded Context

- [ ] Each row in **Affected Modules** has a **Layer** classification (HAL / Driver / RTOS / Application / unclear); rows marked "unclear" have a matching question in **Unknowns**
- [ ] Each dependency in **Dependency Observations** has an **execution context** (ISR / Task / Both / Unclear); "Unclear" entries have a matching question in **Unknowns**
- [ ] **Build variants observed** lists any preprocessor flags or variant macros that gate behavior in the relevant subsystem, or is explicitly empty if none were found

## Honesty

- [ ] **Unknowns** is non-empty unless the analysis genuinely has zero open questions (rare — challenge yourself before declaring it empty)
- [ ] **Assumptions** are labeled as assumptions (not stated as facts) and each is testable by reading the code or asking a stakeholder
- [ ] No safety/timing/stack/flash claims appear (ASIL, SIL, WCET, stack high-water, flash budget, etc.) — those are out of scope for v0.1

## Scope Boundary

- [ ] Analysis describes the **current** system — no TO-BE specification, no proposed design, no FRs
- [ ] No checklist or specification artifacts have been written by this command other than `analysis.md` and this checklist

---

## Notes

- Items left unchecked after 3 validation iterations must be explained in **Unknowns** in `analysis.md`.
- A passing checklist is not approval — a human reviewer must still read `analysis.md` before running `/specify`.
