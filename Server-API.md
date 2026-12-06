# Server API

**English** | [简体中文](#简体中文)

The server exposes a small REST surface plus one WebSocket endpoint. Everything is plain JSON; errors always look like `{ "ok": false, "msg": "...", "key": "errSomething" }`.

## Authentication

`POST /api/login` and `POST /api/register` both return a bearer token:

```json
{ "ok": true, "token": "…", "user": "pynqz" }
```

Send it back either as `Authorization: Bearer <token>` or via the auth cookie the server sets.

## REST endpoints

### `POST /api/register`

```json
{ "u": "player1", "p": "secret1", "email": "a@b.com", "code": "123456", "agree": true }
```

- `u` — 1–16 characters, letters / digits / Chinese only
- `p` — 4–32 characters
- `email` — required; used for verification and for ban traceability
- `code` — the email verification code, when mail is configured; otherwise `cid` + `captcha` (image captcha) is used instead
- `agree: false` is rejected outright (terms acceptance)
- `hcaptcha` — required when hCaptcha is configured

Returns `{ ok, token, user }`; you are logged in immediately, no second login call needed.

### `POST /api/login`

```json
{ "u": "player1", "p": "secret1" }
```

Returns `{ ok, token, user, muteLeft }`.

### `GET /api/scores`

Returns the top 20 entries:

```json
{ "ok": true, "items": [ { "u": "公共账号", "s": 23, "off": false } ] }
```

`off` marks the official account. It is filtered out of the leaderboard at boot, so in practice you will not see it.

### `GET /api/stats`

```json
{ "ok": true, "accounts": 3, "leaderboard": 2, "guests": 0 }
```

Counts only — no names, safe to expose for uptime checks.

### `POST /api/delete-account`

Requires auth. Body `{ "p": "<password>" }`. The official account cannot be deleted this way.

### `GET /api/config`, `GET /api/platform`, `GET /api/me`

Client bootstrap helpers: runtime feature flags, platform list, and the current session respectively.

## WebSocket

Connect to `ws://<host>/ws`. The client sends room / direction / chat messages and the server broadcasts authoritative state on every tick. See `dist/game.js` for the exact frame shapes — they change faster than this page does.

## Admin endpoints

Enabled only when `ADMIN_PASS` is set.

| Method | Path | Notes |
|---|---|---|
| POST | `/api/admin/login` | Body `{ "p": "<ADMIN_PASS>" }`, returns an admin token |
| POST | `/api/admin/delete` | Header `x-admin-token`; body `{ "u": "name" }`. This *does* ban the account. |
| GET | `/api/admin/accounts` | List accounts (requires admin token) |

Do not publish `ADMIN_PASS` in this wiki, in the README, or in any screenshot.

## Social, shop and auth helpers

The server also ships endpoints for friends (`/api/friends`, `/api/friend/*`), groups (`/api/groups`, `/api/group/*`), the in-game shop (`/api/shop/*`), email/SMS verification (`/api/send-code`, `/api/sms/send`) and OAuth (`/api/oauth/*`). They follow the same `{ ok, msg }` convention.

---

# 简体中文

服务端对外只有一小套 REST 接口加一个 WebSocket 入口。全部是纯 JSON；出错时固定长这样：`{ "ok": false, "msg": "...", "key": "errSomething" }`。

## 认证

`POST /api/login` 和 `POST /api/register` 都会返回一个 Bearer 令牌：

```json
{ "ok": true, "token": "…", "user": "pynqz" }
```

回传方式二选一：请求头 `Authorization: Bearer <token>`，或者用服务端下发的登录 Cookie。

## REST 接口

### `POST /api/register`

```json
{ "u": "player1", "p": "secret1", "email": "a@b.com", "code": "123456", "agree": true }
```

- `u` —— 1 到 16 个字符，只允许字母 / 数字 / 中文
- `p` —— 4 到 32 个字符
- `email` —— 必填；用于验证和封号追溯
- `code` —— 邮件验证码（配好邮箱服务时）；没配就用 `cid` + `captcha`（图片验证码）兜底
- `agree: false` 直接拒绝（服务条款没同意）
- `hcaptcha` —— 配了 hCaptcha 时必填

返回 `{ ok, token, user }`，注册完直接就是登录状态，不用再调一次登录。

### `POST /api/login`

```json
{ "u": "player1", "p": "secret1" }
```

返回 `{ ok, token, user, muteLeft }`。

### `GET /api/scores`

返回前 20 名：

```json
{ "ok": true, "items": [ { "u": "公共账号", "s": 23, "off": false } ] }
```

`off` 标记官方账号。它会在启动时被从排行榜里剔掉，所以正常看不到。

### `GET /api/stats`

```json
{ "ok": true, "accounts": 3, "leaderboard": 2, "guests": 0 }
```

只有计数，不含名字，可以放心用来做存活探测。

### `POST /api/delete-account`

需要登录。请求体 `{ "p": "<密码>" }`。官方账号不能用这个接口注销。

### `GET /api/config`、`GET /api/platform`、`GET /api/me`

客户端启动用的辅助接口：分别是运行时特性开关、平台列表、当前会话。

## WebSocket

连 `ws://<host>/ws`。客户端发「进房间 / 转向 / 聊天」，服务端每个 Tick 广播权威状态。具体帧格式看 `dist/game.js`——它改得比这页文档快。

## 管理接口

只有设了 `ADMIN_PASS` 才启用。

| 方法 | 路径 | 说明 |
|---|---|---|
| POST | `/api/admin/login` | 请求体 `{ "p": "<ADMIN_PASS>" }`，返回管理令牌 |
| POST | `/api/admin/delete` | 请求头 `x-admin-token`；请求体 `{ "u": "名字" }`。这个**会**把账号封掉。 |
| GET | `/api/admin/accounts` | 列出账号（需要管理令牌） |

不要把 `ADMIN_PASS` 写进这份 wiki、README 或任何截图里。

## 好友、商店与认证辅助接口

服务端还带了好友（`/api/friends`、`/api/friend/*`）、群组（`/api/groups`、`/api/group/*`）、局内商店（`/api/shop/*`）、邮件/短信验证（`/api/send-code`、`/api/sms/send`）和 OAuth（`/api/oauth/*`）。它们都遵循同一套 `{ ok, msg }` 约定。
