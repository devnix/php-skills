# OPcache Directive Reference

Complete reference for all `opcache.*` ini settings. Source: [php.net/manual/en/opcache.configuration.php](https://www.php.net/manual/en/opcache.configuration.php)

**Changeable scope:** `INI_SYSTEM` = only in `php.ini` or pool config before FPM starts. `INI_ALL` = can also be set per-request with `ini_set()`.

---

## Core Enable/Disable

| Directive | Type | Default | Changeable |
|-----------|------|---------|------------|
| `opcache.enable` | bool | `1` | INI_ALL |
| `opcache.enable_cli` | bool | `0` | INI_SYSTEM |

- `enable` cannot be turned on at runtime via `ini_set()`, only turned off.
- `enable_cli` enables OPcache for the CLI SAPI (useful for scripts that benefit from caching).

---

## Memory

| Directive | Type | Default | Changeable |
|-----------|------|---------|------------|
| `opcache.memory_consumption` | int (MB) | `128` | INI_SYSTEM |
| `opcache.interned_strings_buffer` | int (MB) | `8` | INI_SYSTEM |

- **`memory_consumption`** — Total shared memory for OPcache. Minimum: 8 MB. The `interned_strings_buffer` is carved out from this total.
- **`interned_strings_buffer`** — Stores deduplicated strings (class names, function names, constants, string literals). Max: 32767 MB on 64-bit (PHP < 8.4: 4095 MB).

---

## File Cache Limits

| Directive | Type | Default | Changeable |
|-----------|------|---------|------------|
| `opcache.max_accelerated_files` | int | `10000` | INI_SYSTEM |
| `opcache.max_file_size` | int (bytes) | `0` | INI_SYSTEM |
| `opcache.max_wasted_percentage` | int (%) | `5` | INI_SYSTEM |

- **`max_accelerated_files`** — Slots in the OPcache hash table. Valid range: 200–1,000,000. The actual value used is the first prime ≥ configured value from: `{223, 463, 983, 1979, 3907, 7963, 16229, 32531, 65407, 130987, 262237, 524521, 1048793}`.
- **`max_file_size`** — Files larger than this (bytes) are not cached. `0` = no limit.
- **`max_wasted_percentage`** — When wasted memory exceeds this threshold, a cache restart is scheduled. Max allowed: 50.

---

## Timestamp Validation

| Directive | Type | Default | Changeable |
|-----------|------|---------|------------|
| `opcache.validate_timestamps` | bool | `1` | INI_ALL |
| `opcache.revalidate_freq` | int (seconds) | `2` | INI_ALL |
| `opcache.revalidate_path` | bool | `0` | INI_ALL |
| `opcache.use_cwd` | bool | `1` | INI_SYSTEM |
| `opcache.file_update_protection` | int (seconds) | `2` | INI_ALL |

- **`validate_timestamps`** — Enables periodic stat calls to detect changed files. Disable in production; invalidate manually on deploy.
- **`revalidate_freq`** — How often (seconds) to stat-check files. `0` = every request. Ignored when `validate_timestamps=0`.
- **`revalidate_path`** — When off, files included via `include_path` reuse cached entries regardless of path. Enabling fixes subtle bugs but reduces performance.
- **`use_cwd`** — Appends CWD to cache key, preventing collisions between same-named files in different directories. Disabling improves performance but can cause relative include collisions.
- **`file_update_protection`** — Files written less than N seconds ago are not cached (prevents caching partially-written files). Set to `0` if all writes are atomic.

---

## Security

| Directive | Type | Default | Changeable | Since |
|-----------|------|---------|------------|-------|
| `opcache.validate_permission` | bool | `0` | INI_SYSTEM | PHP 7.0.14 |
| `opcache.validate_root` | bool | `0` | INI_SYSTEM | PHP 7.0.14 |
| `opcache.restrict_api` | string | `""` | INI_SYSTEM | — |

- **`validate_permission`** — Validates cached file access against the current user's permissions.
- **`validate_root`** — Prevents path collisions in chroot environments. Enable in all chroot setups.
- **`restrict_api`** — Restricts `opcache_reset()` / `opcache_invalidate()` calls to scripts under this path prefix.

---

## Code & Annotations

| Directive | Type | Default | Changeable |
|-----------|------|---------|------------|
| `opcache.save_comments` | bool | `1` | INI_SYSTEM |

- **`save_comments`** — If disabled, PHPDoc comments are stripped from cached opcodes. **Must stay enabled** for annotation-based frameworks: Doctrine, Symfony, Zend Framework 2, PHPUnit, any `#[Attribute]` reader that also reads `/** */`.

---

## Optimization Level

| Directive | Type | Default | Changeable |
|-----------|------|---------|------------|
| `opcache.optimization_level` | int (bitmask) | `0x7FFEBFFF` | INI_SYSTEM |

Bitmask of optimization passes. The default enables all safe passes. Notable bits:

| Bit | Pass | Default | Notes |
|-----|------|---------|-------|
| 0–13, 15 | Standard passes | **On** | Peephole, jump, CFG, SSA, dead code, inlining |
| 14 | Constant substitution at compile time | **Off** | Unsafe: ignores runtime declaration order |
| 16 | Ignore operator overloading | **Off** | Unsafe: breaks GMP, BCMath |

Leave at default unless debugging a specific optimization issue.

---

## Blacklist

| Directive | Type | Default | Changeable |
|-----------|------|---------|------------|
| `opcache.blacklist_filename` | string | `""` | INI_SYSTEM |
| `opcache.dups_fix` | bool | `0` | INI_ALL |

- **`blacklist_filename`** — Path to a text file listing scripts to exclude from caching. One entry per line; supports prefix and wildcard patterns:
  ```
  ; Exact file
  /var/www/broken.php
  ; Prefix (all files starting with /var/www/x)
  /var/www/x
  ; Wildcard
  /var/www/*-broken.php
  ```
- **`dups_fix`** — Workaround for "Cannot redeclare class" errors. Only enable if you actually see this error.

---

## Logging

| Directive | Type | Default | Changeable |
|-----------|------|---------|------------|
| `opcache.error_log` | string | `""` | INI_SYSTEM |
| `opcache.log_verbosity_level` | int | `1` | INI_SYSTEM |
| `opcache.record_warnings` | bool | `0` | INI_SYSTEM |

- **`error_log`** — Path for OPcache error output. Empty = stderr.
- **`log_verbosity_level`** — `0` fatal only, `1` errors (default), `2` warnings, `3` info, `4` debug.
- **`record_warnings`** — Captures compile-time warnings and replays them on subsequent cache hits. Available PHP 8.0+.

---

## System

| Directive | Type | Default | Changeable | Notes |
|-----------|------|---------|------------|-------|
| `opcache.preferred_memory_model` | string | `""` | INI_SYSTEM | `mmap`, `shm`, `posix`, `win32` |
| `opcache.huge_code_pages` | bool | `0` | INI_SYSTEM | Linux 7.0+, FreeBSD 7.4+ |
| `opcache.force_restart_timeout` | int (seconds) | `180` | INI_SYSTEM | Not on Windows |
| `opcache.lockfile_path` | string | `/tmp` | INI_SYSTEM | *nix only |
| `opcache.protect_memory` | bool | `0` | INI_SYSTEM | Internal debugging only |
| `opcache.enable_file_override` | bool | `0` | INI_SYSTEM | — |

- **`huge_code_pages`** — Copies PHP text segment to huge pages (2 MB instead of 4 KB), reducing TLB pressure. Requires OS configuration (`vm.nr_hugepages`).
- **`enable_file_override`** — Makes `file_exists()`, `is_file()`, `is_readable()` consult the opcode cache instead of the filesystem. Faster, but risks stale results when `validate_timestamps=0`.

---

## File Cache (Secondary / Disk Cache)

| Directive | Type | Default | Changeable |
|-----------|------|---------|------------|
| `opcache.file_cache` | string | `null` | INI_SYSTEM |
| `opcache.file_cache_only` | bool | `0` | INI_SYSTEM |
| `opcache.file_cache_consistency_checks` | bool | `1` | INI_SYSTEM |
| `opcache.file_cache_fallback` | bool | `1` | INI_SYSTEM (Windows only) |

- **`file_cache`** — Directory for secondary disk-based opcode cache. Useful for: surviving FPM restarts without re-parsing, container cold starts (read-only with `file_cache_read_only=1` in PHP 8.5+).
- **`file_cache_only`** — Disables shared memory; uses only disk cache. Useful in environments without shared memory.
- **`file_cache_consistency_checks`** — Validates checksums when loading from disk cache. Disable for performance if the cache directory is trusted.

---

## Preloading

| Directive | Type | Default | Changeable | Since |
|-----------|------|---------|------------|-------|
| `opcache.preload` | string | `""` | INI_SYSTEM | PHP 7.4 |
| `opcache.preload_user` | string | `""` | INI_SYSTEM | PHP 7.4 |

- **`opcache.preload`** — Path to a PHP script executed once at server startup. Use `include` or `opcache_compile_file()` inside it. Not supported on Windows.
- **`opcache.preload_user`** — System user to run the preload script as. Required when FPM starts as root then drops privileges. As of PHP 8.3, not required for CLI/phpdbg.

> See [preloading.md](preloading.md) for full preloading guidance.

---

## JIT (PHP 8.0+)

| Directive | Type | Default | Changeable | Since |
|-----------|------|---------|------------|-------|
| `opcache.jit` | string\|int | `"disable"` | INI_ALL | PHP 8.0 |
| `opcache.jit_buffer_size` | int | `64M` | INI_SYSTEM | PHP 8.0 |
| `opcache.jit_debug` | int (bitmask) | `0` | INI_ALL | PHP 8.0 |
| `opcache.jit_prof_threshold` | float | `0.005` | INI_ALL | PHP 8.0 |
| `opcache.jit_max_root_traces` | int | `1024` | INI_SYSTEM | PHP 8.0 |
| `opcache.jit_max_side_traces` | int | `128` | INI_SYSTEM | PHP 8.0 |
| `opcache.jit_max_exit_counters` | int | `8192` | INI_SYSTEM | PHP 8.0 |
| `opcache.jit_hot_loop` | int | `64` | INI_SYSTEM | PHP 8.0 |
| `opcache.jit_hot_func` | int | `127` | INI_SYSTEM | PHP 8.0 |
| `opcache.jit_hot_return` | int | `8` | INI_SYSTEM | PHP 8.0 |
| `opcache.jit_hot_side_exit` | int | `8` | INI_SYSTEM | PHP 8.0 |
| `opcache.jit_blacklist_root_trace` | int | `16` | INI_ALL | PHP 8.0 |
| `opcache.jit_blacklist_side_trace` | int | `8` | INI_ALL | PHP 8.0 |
| `opcache.jit_max_loop_unrolls` | int | `8` | INI_ALL | PHP 8.0 |
| `opcache.jit_max_recursive_calls` | int | `2` | INI_ALL | PHP 8.0 |
| `opcache.jit_max_recursive_returns` | int | `2` | INI_ALL | PHP 8.0 |
| `opcache.jit_max_polymorphic_calls` | int | `2` | INI_ALL | PHP 8.0 |

### `opcache.jit` string values

| Value | Meaning |
|-------|---------|
| `disable` | Completely off; cannot be enabled at runtime |
| `off` | Disabled; can be enabled at runtime via `ini_set()` |
| `tracing` / `on` | Tracing JIT — recommended mode |
| `function` | Function-level JIT |

### `opcache.jit` numeric format (CRTO)

Four digits controlling: **C**PU optimization, **R**egister allocation, **T**rigger, **O**ptimization level.

| Position | Options |
|----------|---------|
| C — CPU flags | `0` = none, `1` = AVX if available |
| R — Register alloc | `0` = none, `1` = block-local, `2` = global |
| T — Trigger | `0` = compile all at load, `1` = first exec, `2` = profile first request, `3` = profile on-the-fly, `5` = tracing |
| O — Opt level | `0` = no JIT, `1` = minimal, `2` = inline handlers, `3` = type inference, `4` = call graph, `5` = whole script |

`"tracing"` = `1254`. `"function"` = `1205`.

### `opcache.jit_buffer_size`

Memory reserved for compiled JIT code. Separate from `memory_consumption`. `0` disables JIT regardless of `opcache.jit`. Prior to PHP 8.4, default was `0` (JIT disabled by default).

---

## Windows-Only

| Directive | Notes |
|-----------|-------|
| `opcache.mmap_base` | Fix "Unable to reattach to base address" with e.g. `0x20000000` |
| `opcache.cache_id` | Isolate cache per IIS app pool: use `APP_POOL_ID` env var |
| `opcache.file_cache_fallback` | Falls back to file cache when SHM reattach fails |
