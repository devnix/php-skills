# php-skills

A collection of agent skills for PHP development. Each skill provides specialized knowledge that activates automatically when relevant.

## Available Skills

### `mago` — PHP Linter & Analyzer

Interprets [Mago](https://mago.carthage.software/) diagnostic output and fixes issues by category priority. Mago is a high-performance PHP toolchain written in Rust.

**Activates when:**
- Mago diagnostic output appears in the conversation (`error[lint:...]`, `warning[analysis:...]`)
- You ask to fix Mago errors or run Mago on your code
- You mention Mago explicitly

**Covers:** category-ordered fix strategy (Security → Safety → Correctness → ... → Redundancy), auto-fix protocol, suppression with `@mago-expect` / `@mago-ignore`.

---

### `php-opcache` — OPcache Configuration & Tuning

Guides OPcache sizing, revalidation strategy, JIT, preloading, and production troubleshooting.

**Activates when:**
- You're trying to optimize PHP application performance
- You ask about OPcache configuration or `php.ini` settings
- You're diagnosing cache saturation, stale code in production, or unexpected behavior
- You're setting up preloading or enabling JIT

**Covers:** production starting-point config, memory sizing, `validate_timestamps`, JIT tracing mode, preloading, cache saturation diagnosis, common misconfiguration pitfalls.
