# Deployment

**English** | [简体中文](#简体中文)

The server is a single Node process. Anywhere that can run `node server.js` and give you a public port will work.

## Hostless (current production)

This is what `snake-online.us.ci` runs on today.

1. Connect the GitHub repo `snakes-online/snake-online`; auto-deploy is on, so a push to `main` ships.
2. The platform injects `PORT` (`8000` here) — do not hardcode it.
3. Add the custom domain `snake-online.us.ci` under **Domains** and let it issue the certificate.
4. Keep the container port aligned with the injected `PORT`, otherwise health checks fail.

The internal endpoint (`http://snake-online.internal:8000`) only resolves inside the platform's private network. Browsers, other domains and GitHub Pages cannot reach it — always use the public HTTPS domain.

## Railway (retired)

Railway was the first host; the trial credits ran out and the deployment is retired.

1. Connect the repo; Railway detects Node and runs `node server.js`.
2. Railway injects `PORT` automatically — do not hardcode it.
3. Set `ADMIN_PASS` and, if you want cloud backups, `GH_TOKEN` + `GH_REPO` + `BACKUP_KEY`.
4. **Persistence**: the container filesystem is ephemeral on every redeploy. Accounts and scores survive only because the server restores them from its backup repo at boot.

## Cloudflare Pages + Workers

The repo contains a Worker (`worker/`, Durable Object state) plus a Pages front-end. Relevant files:

- `worker/wrangler.toml`, `worker/src/worker.js`, `worker/src/hub.js`
- `部署到Cloudflare.sh` — generates the seed and deploys both
- `cf-pages/` — the static shell

Caveat: Workers are request-driven. A `setInterval(200ms)` tick inside a Durable Object costs about 432,000 requests per day, four times the free tier allowance of 100,000. On the free plan you must lower the tick rate (1 s or slower) and interpolate on the client, or move the game loop to a real server.

## A VPS or serv00

The straightforward option — the same `server.js`, no code changes.

```bash
git clone https://github.com/snakes-online/snake-online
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

`部署到serv00.sh` is a helper for that platform: it expects `SERV00_HOST`, `SERV00_USER` and `APP_PORT`.

## Self-hosted behind a tunnel

Fine for testing, not for a permanent host: tunnels rotate their URL and expire.

```bash
cloudflared tunnel --url http://localhost:8180
ssh -p 443 -R0:localhost:8180 a.pinggy.io
```

## Checklist before going public

- Set a random `ADMIN_PASS` — the built-in default is publicly known.
- Confirm `data/` is gitignored and not in any repo.
- Point `OFFICIAL_ALLOW_IPS` at your own devices only.
- Keep the backup repo private, and store `BACKUP_KEY` somewhere safe.
- Put a rate limit in front of `/api/*`.

---

# 简体中文

服务端就是一个 Node 进程。任何能跑 `node server.js`、并且能给你一个公网端口的地方都行。

## Hostless（当前生产环境）

`snake-online.us.ci` 现在跑在这里。

1. 连上 GitHub 仓库 `snakes-online/snake-online`，开了自动部署，往 `main` 一推就发版
2. 平台会自动注入 `PORT`（这里是 `8000`），不要写死
3. 在 **Domains** 里加上自定义域 `snake-online.us.ci`，等它签发证书
4. 容器端口要和注入的 `PORT` 对上，否则健康检查会失败

内网地址 `http://snake-online.internal:8000` 只在平台私网里能解析。浏览器、别的域名、GitHub Pages 都访问不到它——对外一律用 HTTPS 公网域名。

## Railway（已停用）

Railway 是最早的托管方案，试用额度用完后已停用。

1. 连上仓库，它会自动认出 Node 并执行 `node server.js`
2. `PORT` 由它注入，不要写死
3. 设置 `ADMIN_PASS`；想云备份再设 `GH_TOKEN` + `GH_REPO` + `BACKUP_KEY`
4. **持久化**：容器文件系统每次重新部署都会被清空。账号和分数之所以还在，是因为服务端启动时会从备份仓库还原

## Cloudflare Pages + Workers

仓库里带了一个 Worker（`worker/`，Durable Object 存状态）和一套 Pages 前端。相关文件：

- `worker/wrangler.toml`、`worker/src/worker.js`、`worker/src/hub.js`
- `部署到Cloudflare.sh` —— 生成种子数据并部署两端
- `cf-pages/` —— 静态外壳

注意：Workers 是按请求计费的。Durable Object 里跑一个 `setInterval(200ms)` 的 Tick，一天大约是 43.2 万次请求，是免费额度 10 万的 4 倍多。免费版要么把 Tick 降到 1 秒以上、在客户端做插值，要么把游戏循环搬回真服务器。

## VPS 或 serv00

最省事的方案，同一份 `server.js`，代码一行都不用改。

```bash
git clone https://github.com/snakes-online/snake-online
cd snake-online
PORT=8180 ADMIN_PASS=<随机串> node server.js
```

用 systemd 或 pm2 挂着：

```ini
[Unit]
Description=Snake Online
[Service]
WorkingDirectory=/home/user/snake-online
Environment=PORT=8180
Environment=ADMIN_PASS=<随机串>
ExecStart=/usr/bin/node server.js
Restart=always
[Install]
WantedBy=default.target
```

`部署到serv00.sh` 是那个平台的辅助脚本，需要 `SERV00_HOST`、`SERV00_USER` 和 `APP_PORT`。

## 套隧道自建

临时测试可以，长期别这么干：隧道地址会变，也会过期。

```bash
cloudflared tunnel --url http://localhost:8180
ssh -p 443 -R0:localhost:8180 a.pinggy.io
```

## 上线前检查清单

- 设一个随机的 `ADMIN_PASS`——内置默认值是公开的
- 确认 `data/` 被 git 忽略，且没进任何仓库
- `OFFICIAL_ALLOW_IPS` 只填你自己的设备
- 备份仓库设成私有，`BACKUP_KEY` 放好
- 在 `/api/*` 前面加限流
