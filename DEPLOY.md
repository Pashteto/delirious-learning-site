# Deployment — Delirious Learning site

Deployed: 2026-08-22 · Moved to deliriouslearning.com: 2026-09-07

## Live

- **URL:** https://deliriouslearning.com (+ https://www.deliriouslearning.com, HTTP → HTTPS 301)
- **Repo:** https://github.com/Pashteto/delirious-learning-site (public, branch `main`)

## Server

- **Host:** oracle-1 — `129.146.183.89` (Oracle Cloud US, ARM, Ubuntu 22.04)
- **SSH:** `ssh oracle-1` (alias in `~/.ssh/config`, user `ubuntu`, key `~/.ssh/oracle-pavel`)
- **Web root:** `/var/www/deliriouslearning.com/html/` (owner `www-data:www-data`)
- **nginx:** `/etc/nginx/sites-available/deliriouslearning.com`,
  symlinked into `sites-enabled/`. Static site, `try_files $uri $uri/ /index.html`.
  Logs: `/var/log/nginx/deliriouslearning.{access,error}.log`
- **TLS:** Let's Encrypt via certbot
  (`sudo certbot --nginx -d deliriouslearning.com -d www.deliriouslearning.com`).
  Cert at `/etc/letsencrypt/live/deliriouslearning.com/`, expires 2026-12-06,
  auto-renewal scheduled by certbot.

## DNS

- Cloudflare, account `helikonartresidency@gmail.com`, zone `deliriouslearning.com`
  (nameservers `aiden`/`meilani.ns.cloudflare.com`).
- A records, both **DNS only** (grey cloud, no proxy — needed for Let's Encrypt HTTP-01):
  - `deliriouslearning.com` → `129.146.183.89`
  - `www.deliriouslearning.com` → `129.146.183.89`
- Turning on the orange cloud (proxied) later requires SSL/TLS mode **Full (strict)**.

## Old address (retired 2026-09-07)

`delirious.pashteto.com` is switched off: its symlink was removed from
`/etc/nginx/sites-enabled/`. The config, web root and LE cert are still on disk
(`/etc/nginx/sites-available/delirious.pashteto.com`,
`/var/www/delirious.pashteto.com/`, `/etc/letsencrypt/live/delirious.pashteto.com/`).
The Namecheap A record still points at the server — remove it, then run
`sudo certbot delete --cert-name delirious.pashteto.com` to stop failing renewals.

## To redeploy

The whole site is a single `index.html`:

```bash
scp index.html oracle-1:/tmp/index.html
ssh oracle-1 'sudo mv /tmp/index.html /var/www/deliriouslearning.com/html/index.html \
  && sudo chown www-data:www-data /var/www/deliriouslearning.com/html/index.html'
```
