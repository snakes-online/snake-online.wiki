# Getting started

**English** | [简体中文](#简体中文)

## Requirements

- **Node.js 14 or newer** (18+ recommended). That is the only requirement.
- No `npm install` — the server uses the Node standard library only.

## Run it locally

```bash
git clone https://github.com/snakes-online/snake-online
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
| `HCAPTCHA_SITE_KEY` / `HCAPTCHA_SECRET` | (unset) | Enables the hCaptcha human check |
| `GH_TOKEN` / `GH_REPO` / `BACKUP_KEY` | (unset) | Cloud backup of accounts and scores to a private GitHub repo |

Example:

```bash
PORT=9000 ADMIN_PASS=change-me SNAKE_DATA_DIR=/var/lib/snake node server.js
```

## Next steps

- [[Server-API]] — endpoints and payloads
- [[Deployment]] — Hostless, Cloudflare, self-hosting
- [[FAQ]] — common questions

---

# 简体中文

## 运行要求

- **Node.js 14 以上**（建议 18+），这是唯一的硬要求
- 不用 `npm install`——服务端只用 Node 标准库

## 本地跑起来

```bash
git clone https://github.com/snakes-online/snake-online
cd snake-online
node server.js
```

然后浏览器打开 <http://localhost:8180>。

第一次启动时，服务端会自动建一个 `data/` 目录，里面是 `users.json` 和 `scores.json`。
这两个文件被 git 忽略了，千万不要推到公开仓库。

## 局域网里一起玩

同一个 Wi-Fi 下的设备打开 `http://<你的内网IP>:8180` 就行。查 IP：

```bash
ipconfig getifaddr en0     # macOS
ip -4 addr show            # Linux
```

## 让外网能访问

下面几种都行，游戏本身不关心你是怎么把它挂出去的。

| 方式 | 命令 / 操作 |
|---|---|
| Tailscale Funnel | `tailscale funnel --bg 8180` |
| Cloudflare Tunnel | `cloudflared tunnel --url http://localhost:8180` |
| 路由器端口转发 | 把 TCP 8180 转发到本机 |

## 配置项

全部走环境变量，没有配置文件。

| 变量 | 默认值 | 作用 |
|---|---|---|
| `PORT` | `8180` | 监听端口 |
| `SNAKE_DATA_DIR` | `./data` | `users.json` / `scores.json` 存放位置；`./data` 不可写时退到系统临时目录 |
| `ADMIN_PASS` | （未设置） | 开启 `/api/admin/*`。**线上一定要设。** |
| `OFFICIAL_EMAIL` | `nqzyy@hotmail.com` | 官方账号绑定的邮箱 |
| `OFFICIAL_ALLOW_IPS` | `127.0.0.1,::1` | 允许登录官方账号的 IP |
| `HCAPTCHA_SITE_KEY` / `HCAPTCHA_SECRET` | （未设置） | 开启 hCaptcha 人机验证 |
| `GH_TOKEN` / `GH_REPO` / `BACKUP_KEY` | （未设置） | 把账号和分数备份到私有 GitHub 仓库 |

例子：

```bash
PORT=9000 ADMIN_PASS=change-me SNAKE_DATA_DIR=/var/lib/snake node server.js
```

## 下一步

- [[Server-API]] —— 接口与参数
- [[Deployment]] —— Hostless、Cloudflare、自建
- [[FAQ]] —— 常见问题
