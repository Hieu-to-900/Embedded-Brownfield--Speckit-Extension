# Embedded Brownfield SDLC Copilot — v0.1 (Analysis only)

A Spec Kit extension that adds a **brownfield analysis phase** before specification. It produces an `analysis.md` artifact capturing the AS-IS context of an existing embedded codebase against a ticket, so the downstream `/specify` step is grounded in real files rather than a blank page.

> **Status: v0.1 — Analysis only.** This release ships one command: `/embedded.analyze`. Impact analysis, presets, and hook auto-wiring will follow only after Analysis has been validated on real tickets.

---

## Workflow

```
Ticket → /embedded.analyze → analysis.md → (human review)
       → /specify         → spec.md     → (human review)
       → /embedded.impact → impact.md   → (future)
       → /plan, /tasks, /implement
```

In v0.1 you run `/embedded.analyze` **manually** before `/specify`. There is no `before_specify` hook yet — that is deliberate. We want manual invocation so we can measure whether `analysis.md` pulls its weight.

---

## What `/embedded.analyze` does

1. Resolves a feature directory under `specs/NNN-<short-name>/` (same algorithm as `/specify`, so the two commands target the same directory).
2. Writes `.specify/feature.json` so `/specify` reuses the same feature directory.
3. Reads relevant files from your repo to ground the analysis in code that actually exists.
4. Writes `specs/NNN-<short-name>/analysis.md` with 11 sections:
   - Ticket Summary
   - Business Context
   - Acceptance Criteria
   - Original Ticket
   - Current Behavior
   - Affected Modules (with embedded layer classification)
   - Relevant Files
   - Dependency Observations (with execution context)
   - Assumptions
   - Unknowns
   - Code References (every claim cites `path:line`)
5. Writes a binary, verifiable analysis quality checklist at `specs/NNN-<short-name>/checklists/analysis.md`.

It does **not** propose a design, write a spec, or estimate ASIL/SIL/timing/stack/flash budgets.

---

## Enable in your project

1. Copy or symlink this extension into your project's extensions directory.
2. Add the registration to `.specify/extensions.yml`:

   ```yaml
   extensions:
     - id: embedded-brownfield
   ```

3. Run `/embedded.analyze <your ticket>` from a Spec Kit-aware client.

The argument can be:
- Raw ticket text
- A path to a file containing the ticket
- A URL to a JIRA/GitHub issue (best-effort fetch; falls back to URL + retrieval note)
- A short verbal description

---

## How to evaluate v0.1

After running `/embedded.analyze` on a real ticket against a real repo, ask:

1. **Did `analysis.md` capture the right system context?** Reading it should make a new engineer faster, not slower.
2. **Did the citations match reality?** Spot-check 3 random `path:line` references. Hallucinated paths are a v0.1 risk and the checklist tries to catch them.
3. **Which sections did you skim or skip?** Those are candidates for removal.
4. **Which fields were missing?** Those are candidates for addition.
5. **Is the Unknowns list useful?** It is the artifact's honesty signal — if it is empty or full of trivia, the analysis is probably overconfident.

Send notes back to the extension authors. v0.2 (Impact phase) will not ship until v0.1 has been tested this way.

---

## Out of scope for v0.1

- `/embedded.impact` and `impact.md`
- `before_specify` / `before_plan` hook auto-wiring
- The `embedded-brownfield` preset (overriding `speckit.specify` to enforce traceability)
- Sample repositories and demo materials
- Safety/timing/stack/flash analysis (ASIL, SIL, WCET, etc.)
