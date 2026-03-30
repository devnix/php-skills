# OPcache in Production

Optimization guide and gotchas. Sources:
- [php.net/manual/en/opcache.configuration.php](https://www.php.net/manual/en/opcache.configuration.php)
- [Tideways: Fine-tune your OPcache configuration](https://tideways.com/profiler/blog/fine-tune-your-opcache-configuration-to-avoid-caching-suprises)

---

## Recommended Configuration

```ini
opcache.memory_consumption=256
opcache.interned_strings_buffer=32
opcache.max_accelerated_files=100000
opcache.validate_timestamps=0
opcache.save_comments=1
opcache.file_cache=/var/cache/php/opcache
```

### Reasoning Per Directive

**`memory_consumption=256`** (default: 128)
The default is insufficient for real-world applications. Common causes of exhaustion:
- Frameworks with code generation (Symfony, Magento, Shopware)
- File-based caches in directories that get scanned
- Multiple deployments coexisting on the same server (blue/green, rollbacks)

When memory is full and wasted memory hasn't reached `max_wasted_percentage`, OPcache cannot restart. **Every uncached script is recompiled on every request** as if OPcache didn't exist — with no visible warnings. ([source](https://tideways.com/profiler/blog/fine-tune-your-opcache-configuration-to-avoid-caching-suprises))

**`interned_strings_buffer=32`** (default: 8)
This buffer deduplicates strings shared across requests: class names, function names, constants, string literals. Frameworks with large vendor trees benefit significantly. This allocation comes out of `memory_consumption`, so increasing one requires increasing the other. ([source](https://www.php.net/manual/en/opcache.configuration.php))

**`max_accelerated_files=100000`** (default: 10000)
Maximum slots in the OPcache hash table. The actual value used is the **first prime from the fixed list `{223, 463, 983, 1979, 3907, 7963, 16229, 32531, 65407, 130987, 262237, 524521, 1048793}` that is ≥ your configured value**. So `100000` becomes `130987`. ([source](https://www.php.net/manual/en/opcache.configuration.php))

Count your PHP files and set this higher:
```bash
find /var/www/app -type f -name "*.php" | wc -l
```
Add headroom for runtime-generated files (Doctrine proxies, Symfony container cache).

**`validate_timestamps=0`** (default: 1)
Disables `stat()` syscalls per request. Typical gain: **1–3%** depending on application type. ([source](https://tideways.com/profiler/blog/fine-tune-your-opcache-configuration-to-avoid-caching-suprises))
- **Consequence:** PHP won't detect file changes automatically.
- **How to invalidate on deploy:** see "Invalidation Strategies" section below.

**`save_comments=1`** (default: 1, already enabled)
Keep enabled if using Doctrine, Symfony, PHPUnit, or any framework that reads PHPDoc annotations (`/** @Column(...) */`). Could theoretically be disabled if the project uses only PHP 8 native attributes (`#[Column(...)]`), but the risk isn't worth it.

**`file_cache=/var/cache/php/opcache`**
Secondary disk-based cache. Benefits:
- Survives FPM restarts without re-parsing everything
- Reduces cold starts in containers
- Works with `file_cache_read_only=1` (PHP 8.5+) for read-only filesystems (Lambda/Bref)

---

## Where NOT to Configure (Critical Gotcha)

**Do not put memory settings in PHP-FPM pool files.**

OPcache allocates its shared memory segment once at PHP startup, before pool configuration is applied. Settings in `www.conf` via `php_admin_value` are silently ignored for `opcache.memory_consumption` and `opcache.interned_strings_buffer`. Always configure these in `php.ini`. ([source](https://tideways.com/profiler/blog/fine-tune-your-opcache-configuration-to-avoid-caching-suprises))

---

## Invalidation Strategies on Deploy

With `validate_timestamps=0`, stale code stays cached until you explicitly invalidate it.

> **If `file_cache` is enabled:** the disk cache persists across FPM restarts. Reloading FPM clears the in-memory (SHM) cache but leaves opcodes on disk. On the next startup PHP reloads them from disk — potentially serving stale code. **Any full invalidation strategy must also clear the disk cache directory.**

**Option 1 — FPM reload (without `file_cache`)**
```bash
systemctl reload php8.3-fpm
```
Clears the entire SHM cache. No application code required. **Not sufficient alone when `file_cache` is set.**

**Option 1b — FPM reload + disk cache wipe (with `file_cache`)**
```bash
# Adjust path to match your opcache.file_cache setting
rm -rf /var/cache/php/opcache/*
systemctl reload php8.3-fpm
```
Removes all cached opcodes from disk, then clears SHM on restart.

**Option 2 — `opcache_invalidate()` per file**
```php
opcache_invalidate('/var/www/app/src/SomeClass.php', true);
```
Invalidates a specific file from both SHM and disk cache. Useful for fine-grained deployments. The second parameter (`true`) also invalidates files that included this one.

**Option 3 — `opcache_reset()` from a script**
```php
// Only works if the script path matches opcache.restrict_api (if set)
if (function_exists('opcache_reset')) {
    opcache_reset();
}
```
Clears the SHM cache in the worker executing the script. **Does not clear the disk cache.** With multiple FPM workers, each has its own SHM state — you'd need to hit all workers or use a mechanism that forces a reset across all of them.

**"New directory per release" strategy**
If each release lives in its own directory (`/var/www/releases/20240315/`), files from previous releases stay in cache consuming memory. Clean up with `opcache_invalidate()` on the abandoned directory, or simply reload FPM (plus disk cache wipe if `file_cache` is set). ([source](https://tideways.com/profiler/blog/fine-tune-your-opcache-configuration-to-avoid-caching-suprises))

---

## Monitoring

Use `opcache_get_status(false)` to get metrics without the full script list:

```php
$status = opcache_get_status(false);

// Watch for these:
$status['cache_full'];                                        // true = memory or slots exhausted
$status['memory_usage']['current_wasted_percentage'];         // compare to max_wasted_percentage
$status['opcache_statistics']['oom_restarts'];                // restarts due to OOM
$status['opcache_statistics']['hash_restarts'];               // restarts due to slot exhaustion
$status['opcache_statistics']['opcache_hit_rate'];            // should be near 100%
$status['opcache_statistics']['num_cached_keys'];             // compare to max_cached_keys
$status['opcache_statistics']['last_restart_time'];           // unexpected restarts
```

**Minimal status dashboard:**
```php
$s = opcache_get_status(false);
$mem = $s['memory_usage'];
printf("Hit rate: %.2f%%\n", $s['opcache_statistics']['opcache_hit_rate']);
printf("Memory: %dMB used / %dMB total (%.1f%% wasted)\n",
    ($mem['used_memory'] + $mem['wasted_memory']) / 1024 / 1024,
    ($mem['used_memory'] + $mem['wasted_memory'] + $mem['free_memory']) / 1024 / 1024,
    $mem['current_wasted_percentage']
);
printf("Cache full: %s | OOM restarts: %d\n",
    $s['cache_full'] ? 'YES' : 'no',
    $s['opcache_statistics']['oom_restarts']
);
```

### Sizing `memory_consumption`

```bash
# On a warmed-up staging environment, check actual usage:
php -r "
\$s = opcache_get_status(false);
\$m = \$s['memory_usage'];
echo round((\$m['used_memory'] + \$m['wasted_memory']) / 1024 / 1024) . 'MB used\n';
"
```
Set `memory_consumption` to 1.5x–2x that value to have headroom.

---

## JIT in Production

JIT benefits **CPU-bound** code: math-heavy computation, string processing, algorithms. In typical I/O-bound web apps (database, network), the gain is marginal or zero.

```ini
; Standard web application — start here
opcache.jit=tracing
opcache.jit_buffer_size=64M

; CPU-intensive workloads (image generation, crypto, ML inference)
opcache.jit=tracing
opcache.jit_buffer_size=128M
```

`jit_buffer_size` is reserved **in addition to** `memory_consumption`, not from the same pool.

To disable JIT completely (default before PHP 8.4):
```ini
opcache.jit=disable
; or equivalently
opcache.jit_buffer_size=0
```

---

## Deploy Checklist

- [ ] `validate_timestamps=0` in production
- [ ] `memory_consumption` sized correctly (count PHP files + headroom)
- [ ] `max_accelerated_files` greater than the actual PHP file count
- [ ] `save_comments=1` if the project uses annotations
- [ ] Configuration in `php.ini`, not in FPM pool files
- [ ] Documented and automated invalidation strategy
- [ ] If `file_cache` is set: deploy script clears the disk cache directory before FPM reload
- [ ] Monitoring `cache_full` and `oom_restarts`
