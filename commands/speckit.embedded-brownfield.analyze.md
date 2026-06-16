---
description: Analyze the existing codebase against a ticket and produce analysis.md — the brownfield AS-IS baseline that precedes specification.
handoffs:
  - label: Write Specification
    agent: speckit.specify
    prompt: Write a specification grounded in analysis.md
    send: true
---

## User Input

```text
$ARGUMENTS
```

The user input is the ticket. It may be:

- A raw ticket body (title + description + acceptance criteria)
- A path or URL pointing to a ticket (JIRA, GitHub issue)
- A short verbal description ("the UART driver drops bytes under high CAN load")

You **MUST** consider the user input before proceeding. If empty, ERROR: "No ticket provided. Pass the ticket body, a path to a ticket file, or a short description as the argument."

## Pre-Execution Checks

**Check for extension hooks (before analysis)**:

- Check if `.specify/extensions.yml` exists in the project root.
- If it exists, read it and look for entries under the `hooks.before_embedded_analyze` key.
- If the YAML cannot be parsed or is invalid, skip hook checking silently and continue normally.
- Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
- For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
  - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
  - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation
- For each executable hook, output the following based on its `optional` flag:
  - **Optional hook** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Pre-Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```
  - **Mandatory hook** (`optional: false`):
    ```
    ## Extension Hooks

    **Automatic Pre-Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}

    Wait for the result of the hook command before proceeding to the Outline.
    ```
- If no hooks are registered, skip silently.

## Outline

The text after the command invocation **is** the ticket. Assume it is available even if `{ARGS}` appears literally below.

1. **Generate a short feature name** (2-4 words) from the ticket:
   - Action-noun where possible (e.g., `uart-overrun-fix`, `add-can-diag`)
   - Preserve technical acronyms (UART, CAN, I2C, RTOS, ISR)
   - Examples:
     - "UART driver drops bytes under high CAN load" → `uart-overrun-fix`
     - "Add diagnostic frame to CAN stack per ISO 15765-2" → `can-diag-frame`

2. **Resolve the feature directory** (mirrors `__SPECKIT_COMMAND_SPECIFY__` resolution so a later `/specify` lands in the same directory):

   **Resolution order**:
   1. If `SPECIFY_FEATURE_DIRECTORY` is explicitly provided, use it as-is.
   2. Otherwise, check `.specify/feature.json` — if it exists and points to a directory containing no `analysis.md` yet, reuse it (the user may have run `/specify` first; we still want analysis.md alongside).
   3. Otherwise, auto-generate under `specs/`:
      - Read `.specify/init-options.json` for `feature_numbering` (preferred) or `branch_numbering` (deprecated)
      - If `"timestamp"`: prefix is `YYYYMMDD-HHMMSS`
      - If `"sequential"` or absent: prefix is `NNN` (next available 3-digit number after scanning `specs/`)
      - Directory name: `<prefix>-<short-name>`
      - Set `SPECIFY_FEATURE_DIRECTORY` to `specs/<directory-name>`

3. **Create the feature directory and write `feature.json`**:
   - `mkdir -p SPECIFY_FEATURE_DIRECTORY`
   - Persist the resolved path to `.specify/feature.json`:
     ```json
     {
       "feature_directory": "<resolved feature dir>"
     }
     ```
     This is idempotent — if the file already contains the same path, do not rewrite. If it contains a different path, ERROR: "feature.json points to a different feature directory. Resolve manually before re-running."

4. **Resolve and load the active `analysis-template`**:
   - Look up the active analysis template through the same preset/template resolution stack used for other Spec Kit templates.
   - Default location: this extension's `templates/analysis-template.md`.
   - Copy the template to `SPECIFY_FEATURE_DIRECTORY/analysis.md` as a starting point.
   - Set `ANALYSIS_FILE` to `SPECIFY_FEATURE_DIRECTORY/analysis.md`.

5. **Resolve the ticket**:
   - If `$ARGUMENTS` is a file path that exists, read the file as the ticket body.
   - If it is a URL, attempt to fetch it; if fetch fails, proceed with the URL as the Original Ticket text and note in **Unknowns** that the body could not be retrieved.
   - Otherwise, treat `$ARGUMENTS` as the raw ticket body.

6. **Read the codebase to ground analysis in real files**:
   - **Do not invent module names or file paths.** Every claim about the system must be backed by a file you have read or a path you have verified.
   - Survey the repository structure at the top level. Identify the build system (Makefile, CMakeLists.txt, platformio.ini, west.yml, etc.) and the entry points.
   - From the ticket, extract candidate keywords (peripheral names, function names, file fragments, layer hints like `hal_`, `drv_`, `isr_`). Search for these across the repo.
   - Read enough of the matched files to understand the actual behavior. Do not stop at the first match.
   - For each file you cite, capture the **exact path** and, where a specific function or line is referenced, the **line number**.

7. **Fill the `analysis-template`** with concrete content derived from the ticket and the codebase. Replace every placeholder. Each section's requirements:

   - **Ticket Summary**: 1–3 sentence restatement of what the ticket asks for.
   - **Business Context**: Why this ticket exists — customer impact, regression, certification driver, etc. If the ticket does not state this, mark in **Unknowns**.
   - **Acceptance Criteria**: Verbatim or near-verbatim list from the ticket. If none provided, mark in **Unknowns**; do not invent them.
   - **Original Ticket**: The raw ticket text (or URL + retrieval note).
   - **Current Behavior**: How the relevant subsystem behaves *today*, grounded in code you have read. Cite files.
   - **Affected Modules**: Logical modules likely touched (e.g., `uart_driver`, `can_stack`, `hal_gpio`). For each, classify the embedded layer (HAL / Driver / RTOS / Application) — this is a prompt-level concern, not validated automation. If layer is unclear, write `Layer: unclear` and add to Unknowns.
   - **Relevant Files**: A list of file paths, one per line, with a one-line note explaining why each is relevant.
   - **Dependency Observations**: What this subsystem depends on (HAL APIs, RTOS primitives, shared buffers, ISRs) and what depends on *it*. Note execution context per dependency (ISR / Task / Both / Unclear).
   - **Assumptions**: Things you concluded but could not verify directly. Each assumption is one line.
   - **Unknowns**: Questions a human reviewer must answer before specification. Each unknown is a single question.
   - **Code References**: Numbered list. Each entry is `path:line — short note`. Every claim made in **Current Behavior**, **Affected Modules**, and **Dependency Observations** that names a function, struct, or constant must be backed by at least one entry here.

8. Write the populated analysis to `ANALYSIS_FILE`, preserving section order and headings.

9. **Analysis Quality Validation**:

   a. **Create the Analysis Quality Checklist** at `SPECIFY_FEATURE_DIRECTORY/checklists/analysis.md` using the resolved `analysis-checklist-template`. The checklist items are binary and verifiable; the model must self-check each item against the written analysis.md.

   b. **Run the checklist** against the written analysis. For each item, determine pass or fail. If an item fails:
      1. Quote the failing section.
      2. Update analysis.md to address it.
      3. Re-run validation (max 3 iterations).
      4. If still failing after 3 iterations, leave the item unchecked and add a note to **Unknowns** describing the unresolved issue.

   c. **Update the checklist file** with current pass/fail status after each iteration.

## Mandatory Post-Execution Hooks

**You MUST complete this section before reporting completion to the user.**

Check if `.specify/extensions.yml` exists in the project root.
- If it does not exist, or no hooks are registered under `hooks.after_embedded_analyze`, skip to the Completion Report.
- If it exists, read it and look for entries under the `hooks.after_embedded_analyze` key.
- If the YAML cannot be parsed or is invalid, skip hook checking silently and continue to the Completion Report.
- Filter out hooks where `enabled` is explicitly `false`. Treat hooks without an `enabled` field as enabled by default.
- For each remaining hook, do **not** attempt to interpret or evaluate hook `condition` expressions:
  - If the hook has no `condition` field, or it is null/empty, treat the hook as executable
  - If the hook defines a non-empty `condition`, skip the hook and leave condition evaluation to the HookExecutor implementation
- For each executable hook, output the following based on its `optional` flag:
  - **Mandatory hook** (`optional: false`) — **You MUST emit `EXECUTE_COMMAND:` for each mandatory hook**:
    ```
    ## Extension Hooks

    **Automatic Hook**: {extension}
    Executing: `/{command}`
    EXECUTE_COMMAND: {command}
    ```
  - **Optional hook** (`optional: true`):
    ```
    ## Extension Hooks

    **Optional Hook**: {extension}
    Command: `/{command}`
    Description: {description}

    Prompt: {prompt}
    To execute: `/{command}`
    ```

## Completion Report

Report completion to the user with:

- `SPECIFY_FEATURE_DIRECTORY` — the feature directory path
- `ANALYSIS_FILE` — the analysis.md path
- Checklist results summary (pass count / total, list any items left unchecked)
- A count of how many entries are in **Unknowns**
- The Embedded Brownfield workflow position:
  ```
  Workflow: [✓ Analysis] → [ ] Specification → [ ] Impact → [ ] Plan → [ ] Tasks → [ ] Implementation
  Next: /specify  (run after reviewing analysis.md)
  ```

## Quick Guidelines

- **Ground every claim.** No invented filenames, no invented function names. If you cannot find it in the repo, it belongs in **Unknowns**, not in **Current Behavior** or **Affected Modules**.
- **Do not infer ASIL, SIL, timing budgets, stack usage, or flash budgets.** Those are out of scope for v0.1.
- **Prefer "unknown" over confident-but-wrong.** A reviewer can answer an Unknown; they cannot easily catch a confident hallucination.
- **Do not write a specification.** This command produces the AS-IS baseline. The TO-BE specification is `/specify`.

## Done When

- [ ] `analysis.md` written to `ANALYSIS_FILE` with all 11 sections present
- [ ] `feature.json` written and points to `SPECIFY_FEATURE_DIRECTORY`
- [ ] Analysis quality checklist created at `SPECIFY_FEATURE_DIRECTORY/checklists/analysis.md`
- [ ] Every named function, struct, or constant in the analysis has a backing entry in **Code References**
- [ ] Extension hooks dispatched or skipped per Mandatory Post-Execution Hooks
- [ ] Completion reported to the user with paths, checklist summary, and next-step pointer to `/specify`
