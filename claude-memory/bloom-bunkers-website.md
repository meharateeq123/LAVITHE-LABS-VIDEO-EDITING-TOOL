---
name: bloom-bunkers-website
description: Bloom Bunkers website (D:\bloom bunkers) — static site live on bloombunkers.com; how it is built and deployed
metadata:
  node_type: memory
  type: project
  originSessionId: 4fb596ac-f94a-4033-ac15-947ee4b09efa
  modified: 2026-12-01T22:49:57.324Z
---

Static multi-page site in `D:\bloom bunkers` (index, contact, services, authorized, school, landscaping, nevtech, arfa). Shared look in `assets/site.css` + `assets/site.js` (nav/footer injected by JS, bubbles canvas, WebGL ink). Blue theme, BB shield logo `assets/logo.png`. Went live 2026-11-29 on https://bloombunkers.com.

**Deploy:** FTP port 21 is blocked from this PC. Upload via cPanel UAPI over HTTPS: session login `POST https://webs30.futuresouls.com:2083/login/?login_only=1` (cookie jar + security_token), then `/execute/Fileman/upload_files` (multipart, dir=public_html/..., overwrite=1); mkdir via API2 Fileman::mkdir. Credentials are in the user's hosting welcome email (never store them). Bump `?v=N` on asset links in every page after CSS/JS changes.

**Admin portal (deployed live 2026-11-30; owner still had to run first setup at bloombunkers.com/admin with the live setup code; cPanel password was still the leaked one then):** `/admin` (index.html + admin.js + admin.css + api.php). Services live in `data/services.json` (rendered by `assets/services.js`; one template `service.html?s=slug`; old school/landscaping/nebtech/arfa.html are redirects). Page text edits live in `data/content.json` keyed "page:n" by `assets/editable.js` (must load BEFORE site.js on every page; footer uses data-gk keys). PHP only allowed for admin/api.php via admin/.htaccess; uploads/ serves images only. First run needs the one-time code in admin/setup-code.php (deleted after setup). Local test: `python _dev/dev_server.py` emulates api.php on :5500 (no PHP on this PC; downloading PHP was blocked). Never read JSON with PowerShell Get-Content without UTF-8 — it mangled emoji in a test.

**Security incident 2026-11-30:** attacker logged into cPanel with the leaked password (IP 23.160.56.155, 08:25) and planted index.php + cgi-bin/.blo loader, read-only .htaccess, wp-xmlrpc.php backdoor, renamed index.html -> _index.html (backdated mtimes). Cleaned (files in ~/.trash), and a hardening `.htaccess` (repo copy at `D:\bloom bunkers\.htaccess`, chmod 0444 on server) now denies all .php/scripts, dotfiles, logs, listing; forces HTTPS; sets CSP/HSTS headers. Site must stay pure static (CSP: script-src 'self', no inline scripts). After any deploy, list public_html with show_hidden=1 and check `~/.lastlogin` for unknown IPs. User was told to change the cPanel password + enable 2FA.

**2026-12-02 changes:** admin redesigned for a non-technical owner (3 big tabs, numbered steps with previews, block tiles, one sticky "Save & publish" bar); videos (mp4/webm/mov ≤60 MB) allowed everywhere pictures are (admin/.user.ini raises PHP limits, uploads/.htaccess allows mp4/webm); cards have "photos" inside (panel on click); service pictures sit in one sideways row with arrows; 2+ consecutive text blocks render as cards. Before any live upload the auto-mode classifier blocks it unless the user has just said "live karo" in that turn. Never upload data/.

**Why/How to apply:** user wants changes shown on localhost (python http.server 5500) and wants things to appear instantly — no intro delays (laptop intro was removed on request). Explore pages for school/nevtech/arfa still say "Details coming soon" until the user sends content. Related: [[answer-questions-dont-act]].
