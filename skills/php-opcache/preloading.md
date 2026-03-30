# OPcache Preloading

Preloading loads and compiles PHP files once at server startup — before any requests arrive — so functions and classes are immediately available as if built-in, eliminating autoloading overhead per request.

Sources:
- [Tideways: Should you use OPcache preloading?](https://tideways.com/profiler/blog/should-you-use-opcache-preloading-in-your-php-app)
- [Symfony Blog: PHP Preloading and Symfony](https://symfony.com/blog/php-preloading-and-symfony)
- [php.net: opcache.preload](https://www.php.net/manual/en/opcache.configuration.php)

Available since **PHP 7.4**. Not supported on Windows.

---

## Configuration

```ini
; Path to a PHP script executed once at FPM startup
opcache.preload=/var/www/app/config/preload.php
; Required when FPM starts as root then drops to an unprivileged user
opcache.preload_user=www-data
```

As of PHP 8.3, `preload_user` is not required for CLI/phpdbg.

### Writing a Preload Script

The script runs once at startup. Use `require` or `opcache_compile_file()` to load files:

```php
<?php
// Preload all compiled files — Symfony's approach
require dirname(__DIR__) . '/vendor/autoload.php';

// Symfony generates this list automatically via symfony/framework-bundle
$files = require dirname(__DIR__) . '/var/cache/prod/App_KernelProdContainer.preload.php';
foreach ($files as $file) {
    if (file_exists($file)) {
        opcache_compile_file($file);
    }
}
```

### Symfony Setup

Symfony Flex automatically generates `config/preload.php` when creating a new project. Enable it with one line in `php.ini`:

```ini
opcache.preload=/var/www/app/config/preload.php
opcache.preload_user=www-data
```

That's all. Symfony handles the file list.

---

## When Preloading Makes Sense

Use preloading when:

- Response times are already **under 100–200ms** — otherwise the gain is negligible relative to total response time
- Running **PHP-FPM or mod_php** exclusively
- You have **high-throughput, latency-sensitive endpoints**
- You want to reduce CPU load and server costs at scale

### Real-world performance data ([source](https://tideways.com/profiler/blog/should-you-use-opcache-preloading-in-your-php-app))

Tideways' own Ingest API after enabling preloading:
- Autoloading time dropped to 0ms
- **10% gain** in p95 response times (20ms → 18ms)

In a typical Symfony or Shopware app, autoloading takes ~10–16ms. If total response time is ~1 second, that's under 1% of the total — preloading won't meaningfully move the needle there.

---

## When NOT to Use Preloading

| Scenario | Reason |
|----------|--------|
| Response times > 100–200ms | Autoloading is not the bottleneck; fix the real bottleneck first |
| **Laravel Octane**, **Roadrunner**, **FrankenPHP** | Incompatible — these runtimes manage PHP state differently |
| **AWS Lambda / Bref** | Preloading runs per cold start, may just shift the delay |
| Shared hosting with multiple apps | Preloaded classes are global; name collisions between apps |
| Frequent deployments during business hours | Every deploy requires FPM restart (see below) |

---

## Limitations and Gotchas

**FPM restart required on every deploy.**
Preloaded files are loaded once at startup and held in memory for the life of the process. Deploying new code does not automatically refresh preloaded classes — you must restart FPM:

```bash
systemctl reload php8.3-fpm
```

**Startup time increases.**
All preload scripts execute sequentially at FPM startup. Large preload sets (thousands of files) noticeably slow down restarts.

**Classes are global.**
Preloaded classes live in shared memory. On shared servers or multi-app FPM instances, classes with the same name across different apps will collide. Use per-pool configuration or avoid preloading user-space classes.

**Errors in preload script abort startup.**
A fatal error in the preload script prevents FPM from starting entirely. Test changes to the preload script before deploying.

---

## Preloading vs. Regular OPcache

| | Regular OPcache | With Preloading |
|---|---|---|
| When compiled | First request per file | At FPM startup |
| Memory location | Shared memory (can be evicted on restart) | Permanently in shared memory |
| Deploy impact | No restart needed (with validate_timestamps=0 + invalidation) | FPM restart required |
| Autoloader overhead | Eliminated for cached files after first hit | Eliminated immediately |
| Compatible with async runtimes | Yes | No |

Preloading is an **optimization on top of OPcache**, not a replacement. Both work together.
