# Operations runbook

## Deployment channel (no SSH/SFTP credentials needed)
1. Build patch locally (`optimize_pack/roundN_pack.py`).
2. Upload to tmpfiles.org one-shot link; fetch direct `/dl/` URL.
3. On server (Tencent Lighthouse OrcaTerm):
   `curl -fsSL '<direct>' -o /tmp/patch.tar.gz && sudo tar -xzf /tmp/patch.tar.gz -C /var/www/outdooryaju.com/release-v1`
4. Verify: run `optimize_pack/verify_live.py` and `optimize_pack/round2_verify_live.py`;
   **always server-side spot-check a key change** (e.g. `grep -c '"offers"' .../products/yj-t046/index.html`).

## Verification scripts
| Script | Checks |
|---|---|
| `round2_verify_local.py` | JSON-LD validity, GA4 presence, noindex, dead links, sitemap |
| `verify_live.py` / `round2_verify_live.py` | live HTTP, GA4, GEO assets, conversion modules, WebP, HSTS, robots |

## Anti-recurrence rules (12)
1. Confirm nginx real `root` (`…/release-v1`) before any deploy.
2. Never touch `/var/www/yajufurniture.com` (main site shares the server).
3. Backup before deploy (`/var/www/_backup/outdooryaju.com.pre-opt.20261226`, nginx config backup too).
4. WebP: `try_files $uri$webp_suffix $uri =404;` + `.jpg.webp` symlinks; capture-group `$1` does not work in try_files.
5. GA ID changes must **replace** old IDs, not only append.
6. Event conditions: concatenate `action + ' ' + pathname`, never `||` short-circuit.
7. Scripts touching DOM ids must run inside `DOMContentLoaded`; verify in a real browser.
8. Fix GSC noindex blockers before producing more content.
9. Transfer channel: tmpfiles.org one-shot links for public static files only.
10. No fabricated commercial data; quotation-based wording only.
11. JSON-LD injection: single-pass `finditer` span rewrite; never re-serialize original text after mutation.
12. Product snippet requires a real `price`; enrich `Offer` structure now, prices land via `commercial.csv`.
