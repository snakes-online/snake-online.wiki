# Getting started

## Requirements

- **Node.js 14 or newer** (18+ recommended). That is the only requirement.
- No `npm install` — the server uses the Node standard library only.

## Run it locally

```bash
git clone https://github.com/s2ys9jgn4d-star/snake-online
cd snake-online
node server.js
```

Then open <http://localhost:8180>.

On first launch the server creates a `data/` directory holding `users.json` and `scores.json`.
Those files are gitignored — never commit them to a public repository.

## Playing over your local network

Players on the same Wi-Fi can open `http://<your-lan-ip>:8180`. Find your IP with:

```bash
ipconfig getifaddr en0     # macOS
ip -4 addr show            # Linux
```

## Exposing it to the internet

Any of these work; the game itself does not care how it is reachable.

| Method | Command / action |
|---|---|
| Tailscale Funnel | `tailscale funnel --bg 8180` |
| Cloudflare Tunnel | `cloudflared tunnel --url http://localhost:8180` |
| Router port forward | Forward TCP 8180 to your machine |

## Configuration

All configuration is environment variables — there is no config file.

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `8180` | Listen port |
| `SNAKE_DATA_DIR` | `./data` | Where `users.json` / `scores.json` live; falls back to the OS temp dir if `./data` is not writable |
| `ADMIN_PASS` | (unset) | Enables `/api/admin/*`. **Always set this in production.** |
| `OFFICIAL_EMAIL` | `nqzyy@hotmail.com` | Email bound to the official account |
| `OFFICIAL_ALLOW_IPS` | `127.0.0.1,::1` | IPs allowed to log in as the official account |
| `GH_TOKEN` / `GH_REPO` / `BACKUP_KEY` | (unset) | Cloud backup of accounts and scores to a private GitHub repo |

Example:

```bash
PORT=9000 ADMIN_PASS=change-me SNAKE_DATA_DIR=/var/lib/snake node server.js
```

## Next steps

- [[Server-API]] — endpoints and payloads
- [[Deployment]] — Railway, Cloudflare, self-hosting
- [[FAQ]] — common questions
