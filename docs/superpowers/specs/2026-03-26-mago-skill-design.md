# Mago Skill Design

A Claude Code skill for interpreting Mago (PHP linter + analyzer) output and guiding issue resolution.

## Trigger

The skill activates when:

- User explicitly mentions Mago (e.g., "fix mago errors", "run mago", "what does this mago error mean")
- Mago diagnostic output is recognized in conversation — patterns like `error[lint:rule-name]`, `warning[analysis:diagnostic-name]`, or similar Mago output format

## Scope

- **Linter**: All 9 rule categories (Security, Safety, Correctness, Deprecation, BestPractices, Maintainability, Clarity, Consistency, Redundancy)
- **Analyzer**: Type mismatches, null pointer risks, missing returns, undefined methods/properties, logic impossibilities
- **Not covered**: Formatter, Guard, Lexer/Parser

## Category Priority Order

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

**Analyzer issues** are treated at the same priority level as Correctness (#3).

Within the same category, process by severity: error > warning > note > help.

## Fix Strategy Per Category

### Security / Safety

Fix immediately. Explain the vulnerability/risk to the user. Never auto-suppress without asking.

### Correctness

Fix immediately. Explain what the bug would cause at runtime. For `strict-types`, add the declaration; for assignment-in-condition, restructure the code.

### Deprecation

Fix immediately. Explain what PHP version deprecated the feature and what the modern replacement is.

### BestPractices

Fix, but consider project context. Framework-specific rules only apply when Mago's plugins are enabled — the skill does not detect frameworks. If a rule seems inapplicable, ask the user.

### Maintainability

Fix where possible (extract methods, reduce parameters). For metric-based rules (cyclomatic complexity, Halstead, kan defect), explain the metric and suggest refactoring directions rather than applying a single "correct" fix.

### Clarity

Fix by rewriting to the clearer form. These improve readability.

### Consistency

For auto-fixable rules (casing, alias functions, alternative syntax), suggest `mago lint --fix`. For non-auto-fixable ones (naming conventions), apply the fix manually.

### Redundancy

Almost all rules are auto-fixable. Suggest `mago lint --fix` first. For `no-self-assignment` (marked unsafe for object properties), fix manually with care.

## Auto-Fix Protocol

Both linter and analyzer support auto-fix. Before suggesting auto-fix:

1. Check if git staging is clean (`git status --porcelain`)
2. If dirty, warn the user and suggest committing or stashing first
3. If clean (or user confirms), run `mago lint --fix` or `mago analyze --fix`
4. For issues without auto-fix support, edit code manually

## Analyzer Diagnostics

The analyzer reports semantic issues — type mismatches, null pointer risks, missing returns, undefined methods/properties, logic impossibilities.

- Treated at the same priority as Correctness
- Explain *what* the type system detected and *why* it's a problem
- Follow the same auto-fix protocol: `mago analyze --fix` when available
- For issues without auto-fix: add null checks, fix return types, add type annotations, handle missing cases

Suppression format: `analysis:diagnostic-name` (aliases: `analyzer`, `analyser`)

## Framework-Specific Rules

Mago handles framework awareness through its own plugin system. The skill does not detect frameworks. When framework-specific rules appear in output (e.g., `final-controller`, `no-request-all`, `no-only`), they are treated like any other rule — same category-based priority and fix strategy.

## Suppression Protocol

When suppression might be reasonable:

1. **Never suppress without asking** — always present the fix first
2. **If the user wants to suppress**, explain the two options:
   - `@mago-expect` (strict, recommended) — warns if the issue disappears later
   - `@mago-ignore` (lenient) — only emits a note if unused
3. **Use the correct format**: `// @mago-expect lint:rule-name` or `// @mago-expect analysis:diagnostic-name`
4. **For multiple issues on one line**: `// @mago-expect lint:rule-a,rule-b`
5. **Block-level suppression**: place before a function/class to cover the entire block

Recommend `@mago-expect` over `@mago-ignore` by default.

## No Static Rule List

The skill intentionally does not maintain a static list of rules. Mago's rules evolve across versions, and its output already includes category and rule names. Claude should infer the correct behavior from the category name and the diagnostic message, using the category priority and fix strategy defined above.
