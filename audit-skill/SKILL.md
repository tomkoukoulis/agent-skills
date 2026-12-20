---
name: audit-skill
description: Audit and improve agent SKILL.md files for trigger clarity, instruction precision, tool integrity, token efficiency, and output determinism. Use when asked to review, audit, lint, or optimize a skill.
---

# Skill Auditor

## Intake
1. Read the target `SKILL.md` file provided or referenced by the user. If no path or content is given, ask which skill to audit.
2. Check any relative file paths referenced inside the skill (such as `scripts/` or `references/`) to verify they exist in the workspace.

## Audit Criteria
Evaluate the skill against these five checks:
1. **Triggering (Frontmatter):** Valid YAML with `name` and `description`. The `description` must state both *what* the skill does and *when* to trigger it—without overly broad phrases that hijack unrelated prompts.
2. **Instruction Precision:** Replace vague directives (e.g., *"be thorough"*, *"use reliable sources"*) with concrete criteria. Flag contradictory rules or missing handling for incomplete user inputs.
3. **Tool & Path Integrity:** Ensure referenced tools/commands are real (not generic placeholders like *"Spreadsheet"*) and local file references actually exist.
4. **Token Efficiency:** Remove duplicate instructions (such as a `## Purpose` section repeating the frontmatter `description`) and filler explanations the model already knows. Flag files over ~300 lines that should split reference material into separate files.
5. **Output & Guardrails:** Verify structured outputs include an explicit template or example, and destructive actions or uncertain data have clear safety rules.

## Output Format
Present the audit in this exact order:

### 1. Audit Summary
- **Status:** `Ready` | `Needs Fixes` | `High Risk of Misfire`
- **Key Findings:** Bullet list grouped by **Critical**, **Improvement**, and **Nit** (omit empty severities).

### 2. Proposed Changes (Diff)
Show a standard unified `diff` block comparing the current `SKILL.md` to the improved version. Keep edits focused—do not rewrite parts that already work well.

### 3. Confirmation Prompt
End your response by asking:
> "Would you like me to apply these changes to `[file-path]`?"

## Rules
- **Never edit or overwrite `SKILL.md` automatically.** Wait for explicit user approval after showing the diff.
- If the user declines or requests adjustments, revise the diff and ask again before writing to disk.
- If the skill already passes all checks cleanly, state `Ready`, skip the diff, and confirm no changes are needed.
