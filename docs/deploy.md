# Deploying rsywx.net

## Topology

```
browser ──TLS──▶ Cloudflare (proxied DNS) ──▶ origin VPS
                                              ├─ nginx :443
                                              └─ PM2 rsywx-svelte → node build/index.js :3000

operator ──ssh :22222──▶ origin VPS      (direct — never through Cloudflare)
```

- **Cloudflare is the router.** The DNS records for `rsywx.net` are proxied
  (orange cloud), so the public A/AAAA answers are Cloudflare anycast addresses
  (`104.21.40.37`, `172.67.175.44`, `2606:4700:…`). Cloudflare terminates TLS
  and forwards HTTP(S) to the origin. The origin address stays private.
- **SSH does not go through Cloudflare.** Only ports 80/443 are proxied, so
  `ssh rsywx.net` or `rsync rsywx.net:` will hang. Connect to the origin
  directly: host `rsywx`, `165.245.186.202`, user `tr`, port **22222**,
  key-based auth (the Lenovo key is in the server's `authorized_keys`).
- **Live tree:** `/home/tr/www/rsywx.net`. `build.prev-*` siblings are rollback
  copies — never deploy into them.
- **Process:** PM2 app `rsywx-svelte` (`build/index.js`, fork mode, port 3000,
  `ORIGIN=https://rsywx.net`). Runtime env lives in the server's
  `ecosystem.config.cjs` (mode 600, untracked — it carries the API key), and
  points at `https://api.rsywx.com/api/v1`. Only `cover_uri` is ignored: covers
  are served by this app.
- **Node/PM2:** `~/.nvm/versions/node/v24.13.0/bin`. PM2's wrapper uses
  `#!/usr/bin/env node`, so export that directory on `PATH` in non-login
  sessions or pm2 fails with `env: 'node': No such file or directory`.

## SSH config (recommended)

```sshconfig
Host prod
    HostName 165.245.186.202
    User tr
    Port 22222
    # Direct usually works. Where the direct route stalls, tunnel SSH through
    # the local HTTP proxy instead:
    # ProxyCommand nc -X connect -x 127.0.0.1:7890 %h %p
```

Do **not** set `HostName rsywx.net`: that resolves to Cloudflare and will time
out on port 22222.

## Deploy

The build is ~355 MB, almost all of it `build/client/covers` (catalogue art).
Don't upload that every time: seed `build.new` from the build currently being
served with hard links (`cp -al` — instant, copies no data), then rsync with
`--checksum` so only changed files cross the wire (typically 1–2 MB).

```bash
pnpm run build

# 1. seed the staging dir from what is live
ssh prod 'cd /home/tr/www/rsywx.net && rm -rf build.new && cp -al build build.new'

# 2. sync only the differences
rsync -a --delete --checksum -e ssh build/ prod:/home/tr/www/rsywx.net/build.new/

# 3. atomic swap + restart
ssh prod 'set -e; cd /home/tr/www/rsywx.net && \
  mv build build.prev-$(date +%Y%m%d-%H%M%S) && \
  mv build.new build && \
  export PATH=$HOME/.nvm/versions/node/v24.13.0/bin:$PATH && \
  pm2 restart rsywx-svelte'
```

`-e ssh` picks up the `prod` alias, including the port and any `ProxyCommand`.
Dependencies live in the server's `node_modules`; run `npm ci --omit=dev` there
only when `package.json` changes.

## Verify

```bash
# origin, bypassing Cloudflare
ssh prod 'curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3000/readings/3'

# process is back up
ssh prod 'export PATH=$HOME/.nvm/versions/node/v24.13.0/bin:$PATH; pm2 list | grep rsywx-svelte'

# public site, cache-busted through Cloudflare
curl -s -o /dev/null -w '%{http_code}\n' 'https://rsywx.net/readings/3?deploy=test'
```

**Edge cache matters.** HTML responses are `public, max-age=120, s-maxage=600`,
so Cloudflare can keep serving the previous HTML for up to 10 minutes after a
swap. Purge the URL in the Cloudflare dashboard — or append a query string — when
a change must be verified immediately. Hashed `_app/immutable/*` assets are
cached long-term and safe to leave: every build mints new file names.

## Rollback

```bash
ssh prod 'set -e; cd /home/tr/www/rsywx.net && \
  mv build build.failed-$(date +%Y%m%d-%H%M%S) && \
  mv build.prev-<timestamp> build && \
  export PATH=$HOME/.nvm/versions/node/v24.13.0/bin:$PATH && \
  pm2 restart rsywx-svelte'
```
