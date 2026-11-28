# Deployment

The server is a single Node process. Anywhere that can run `node server.js` and give you a
public port will work.

## Railway

1. Connect the GitHub repo; Railway detects Node and runs `node server.js`.
2. Railway injects `PORT` automatically — do not hardcode it.
3. Set `ADMIN_PASS` and, if you want cloud backups, `GH_TOKEN` + `GH_REPO` + `BACKUP_KEY`.
4. **Persistence**: the container filesystem is ephemeral on every redeploy. Accounts and
   scores survive only because the server restores them from its backup repo at boot.
   Mount a volume and point `SNAKE_DATA_DIR` at it if you want a local copy too.

Free trial credits run out; when they do the service pauses rather than deletes.

## Cloudflare Pages + Workers

The repo contains a Worker (`worker/`, Durable Object state) plus a Pages front-end.
Relevant files:

- `worker/wrangler.toml`, `worker/src/worker.js`, `worker/src/hub.js`
- `部署到Cloudflare.sh` — generates the seed and deploys both
- `cf-pages/` — the static shell

Caveat: Workers are request-driven. A `setInterval(200ms)` tick inside a Durable Object costs
about 432,000 requests per day, four times the free tier allowance of 100,000. On the free plan
you must lower the tick rate (1 s or slower) and interpolate on the client, or move the game
loop to a real server.

## A VPS or serv00

This is the straightforward option — the same `server.js`, no code changes.

```bash
git clone https://github.com/s2ys9jgn4d-star/snake-online
cd snake-online
PORT=8180 ADMIN_PASS=<random> node server.js
```

Keep it alive with systemd or pm2:

```ini
[Unit]
Description=Snake Online
[Service]
WorkingDirectory=/home/user/snake-online
Environment=PORT=8180
Environment=ADMIN_PASS=<random>
ExecStart=/usr/bin/node server.js
Restart=always
[Install]
WantedBy=default.target
```

`部署到serv00.sh` is a helper for that platform: it expects `SERV00_HOST`, `SERV00_USER`
and `APP_PORT`.

## Self-hosted behind a tunnel

Fine for testing, not for a permanent host: tunnels rotate their URL and expire.

```bash
cloudflared tunnel --url http://localhost:8180   # public, but port 7844 must be reachable
ssh -p 443 -R0:localhost:8180 a.pinggy.io        # works when outbound 7844 is blocked
```

## Checklist before going public

- Set a random `ADMIN_PASS` — the built-in default is publicly known.
- Confirm `data/` is gitignored and not in any repo.
- Point `OFFICIAL_ALLOW_IPS` at your own devices only.
- Keep the backup repo private, and store `BACKUP_KEY` somewhere safe.
