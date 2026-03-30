# Mago Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create a Claude Code skill that interprets Mago (PHP linter + analyzer) output and guides issue resolution by category priority.

**Architecture:** Single skill file (`SKILL.md`) with YAML frontmatter for trigger/description and markdown content covering: trigger detection, category priority, fix strategy per category, auto-fix protocol, analyzer handling, suppression protocol. No static rule lists — behavior is inferred from Mago's category names in output.

**Tech Stack:** Claude Code skill format (YAML frontmatter + Markdown)

---

### Task 1: Create Skill Directory and SKILL.md

**Files:**
- Create: `skills/mago/SKILL.md`

- [ ] **Step 1: Create the skill directory**

```bash
mkdir -p skills/mago
```

- [ ] **Step 2: Write the SKILL.md file**

Create `skills/mago/SKILL.md` with the following content:

~~~markdown
---
name: mago
description: Use when the user mentions Mago, asks to fix Mago errors, or when Mago diagnostic output (patterns like error[lint:...] or warning[analysis:...]) appears in conversation. Guides interpreting PHP linter and analyzer issues and fixing them by category priority.
---

# Mago PHP Linter & Analyzer

Interpret Mago output and fix issues based on category priority. Mago is a high-performance PHP toolchain (linter + analyzer) written in Rust.

**Scope:** Linter (9 rule categories) and Analyzer (type/semantic checks). Does not cover Formatter, Guard, or Lexer/Parser.

## Category Priority

When multiple issues are reported, process them in this danger order:

1. **Security** — XSS, tainted data, insecure comparisons, literal passwords
2. **Safety** — eval, FFI, error suppression, shell execution, unsafe finally
3. **Correctness** — assignment in conditions, missing strict_types, switch/continue bugs
4. **Deprecation** — deprecated casts, implicit nullable, deprecated syntax
5. **BestPractices** — loop issues, controller patterns, framework idioms
6. **Maintainability** — complexity, nesting depth, parameter count, metrics
7. **Clarity** — empty(), isset(), nested ternary, variable variables
8. **Consistency** — naming conventions, keyword casing, alternative syntax
9. **Redundancy** — unused code, self-assignment, redundant modifiers

**Analyzer issues** (type mismatches, null pointer risks, missing returns, undefined methods/properties) are treated at the same priority level as Correctness (#3).

Within the same category, process by severity: error > warning > note > help.

## Fix Strategy

### Security / Safety
Fix immediately. Explain the vulnerability or risk to the user. Never auto-suppress without asking.

### Correctness / Analyzer
Fix immediately. Explain what the bug would cause at runtime. For analyzer issues, explain what the type system detected and why it's a problem.

### Deprecation
Fix immediately. Explain what PHP version deprecated the feature and what the modern replacement is.

### BestPractices
Fix, but consider project context. Framework-specific rules only apply when Mago's plugins are enabled — do not detect frameworks yourself. If a rule seems inapplicable, ask the user.

### Maintainability
Fix where possible (extract methods, reduce parameters). For metric-based rules (cyclomatic complexity, Halstead, kan defect), explain the metric and suggest refactoring directions rather than applying a single "correct" fix.

### Clarity
Fix by rewriting to the clearer form. These improve readability.

### Consistency
For auto-fixable rules, suggest `mago lint --fix`. For non-auto-fixable ones (e.g., naming conventions), apply the fix manually.

### Redundancy
Almost all rules are auto-fixable. Suggest `mago lint --fix` first.

## Auto-Fix Protocol

Both linter and analyzer support `--fix`. Before suggesting auto-fix:

1. **Check git staging**: run `git status --porcelain`
2. **If dirty**: warn the user and suggest committing or stashing first to avoid losing changes
3. **If clean** (or user confirms): run `mago lint --fix` or `mago analyze --fix`
4. **For issues without auto-fix**: edit code manually

## Suppression Protocol

When an issue might be intentional or the user disagrees with a rule:

1. **Never suppress without asking** — always present the fix first
2. **If the user wants to suppress**, explain both options:
   - `@mago-expect` (strict, recommended) — warns if the issue disappears later, keeping suppressions honest
   - `@mago-ignore` (lenient) — only emits a note if the suppression becomes unused
3. **Format**: `// @mago-expect lint:rule-name` or `// @mago-expect analysis:diagnostic-name`
4. **Multiple issues**: `// @mago-expect lint:rule-a,rule-b`
5. **Block-level**: place before a function/class to cover the entire block
6. **Category aliases**: `lint` (alias: `linter`), `analysis` (alias: `analyzer`, `analyser`)

Recommend `@mago-expect` over `@mago-ignore` by default.

## Reference

- Documentation: https://mago.carthage.software/
- Linter rules and categories: https://mago.carthage.software/tools/linter/rules-and-categories
- Analyzer overview: https://mago.carthage.software/tools/analyzer/overview
- Suppressing issues: https://mago.carthage.software/fundamentals/suppressing-issues
- Configuration: https://mago.carthage.software/guide/configuration
~~~

- [ ] **Step 3: Verify the file exists and has valid frontmatter**

```bash
head -5 skills/mago/SKILL.md
```

Expected output:
```
---
name: mago
description: Use when the user mentions Mago, asks to fix Mago errors, or when Mago diagnostic output (patterns like error[lint:...] or warning[analysis:...]) appears in conversation. Guides interpreting PHP linter and analyzer issues and fixing them by category priority.
---
```

- [ ] **Step 4: Commit**

```bash
git add skills/mago/SKILL.md
git commit -m "feat: add Mago PHP linter/analyzer skill"
```

### Task 2: Add README for Skill Installation

**Files:**
- Create: `README.md`

- [ ] **Step 1: Write the README**

Create `README.md` with installation instructions explaining how to add this skill to a Claude Code project (adding the skill path to settings or CLAUDE.md).

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "docs: add README with installation instructions"
```
