# Production Linux VPS Configs (Nginx FastCGI, PHP-FPM, systemd)

MIT-licensed, copy-paste server configurations benchmarked on **1–4 GB RAM Ubuntu 24.04 LTS & AlmaLinux 9/10 VPS** servers. Works standalone on any Linux VPS (no control panel required).

Maintained by [LarVPS](https://larvps.com) (`support@larvps.com`).

## What Is Inside

1. **`nginx/woocommerce-fastcgi-cache.conf`**
   - Full Nginx FastCGI Cache snippet with clean WooCommerce bypass rules (English + Vietnamese slugs `/cart/`, `/checkout/`, `/gio-hang/`, `/thanh-toan/`, cart cookies, `wp-admin`).
   - Verified with `curl -sI` (`X-FastCGI-Cache: HIT` ~18 ms TTFB vs `BYPASS` on cart).
2. **`systemd/nextjs-standalone.service`**
   - Native `systemd` unit for Next.js (`output: 'standalone'`) and NestJS — eliminates the 65–95 MB PM2 God Daemon overhead and enforces kernel-level `MemoryMax` via cgroups v2.
3. **`systemd/isolated-ai-agent.service`**
   - Hardened non-root `systemd` sandbox (`ProtectSystem=strict`, `NoNewPrivileges=true`, `MemoryMax=1200M`, `CPUQuota=65%`) for running Python/Node AI agents safely on a 2 GB VPS.
4. **`scripts/php-fpm-fair-share.sh`**
   - Read-only bash script that inspects total RAM and vCPU count and prints safe `pm.max_children`, `pm.start_servers`, and `innodb_buffer_pool_size` values to stop midnight OOM Killer `502 Bad Gateway` crashes.

## Quick Verification Commands

```bash
# Test Nginx FastCGI Cache HIT vs BYPASS
curl -sI https://your-domain.com/ | grep -iE "^HTTP/|x-fastcgi-cache"
curl -sI https://your-domain.com/cart/ | grep -iE "^HTTP/|x-fastcgi-cache"

# Measure PHP-FPM average RSS & print safe Fair-Share pool config
bash scripts/php-fpm-fair-share.sh
```

## Browser-Local Calculators (Zero Signup)

Need a visual calculator before editing `/etc/php/` or `/etc/nginx/`? Use the free client-side DevOps calculators at https://larvps.com/cong-cu.

## License

MIT — use freely on any personal or commercial Linux server.
