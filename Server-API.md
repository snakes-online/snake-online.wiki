# Server API

The server exposes a small REST surface plus one WebSocket endpoint. Everything is
plain JSON; errors always look like `{ "ok": false, "msg": "...", "key": "errSomething" }`.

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

`off` marks the official account. It is filtered out of the leaderboard at boot, so in practice
you will not see it.

### `GET /api/stats`

```json
{ "ok": true, "accounts": 3, "leaderboard": 2, "guests": 0 }
```

Counts only — no names, safe to expose for uptime checks.

### `POST /api/delete-account`

Requires auth. Body `{ "p": "<password>" }`. The official account cannot be deleted this way.

### `GET /api/config`, `GET /api/platform`, `GET /api/me`

Client bootstrap helpers: runtime feature flags, platform list, and the current session
respectively.

## WebSocket

Connect to `ws://<host>/ws`. The client sends room / direction / chat messages and the server
broadcasts authoritative state on every tick. See `dist/game.js` for the exact frame shapes — they
change faster than this page does.

## Admin endpoints

Enabled only when `ADMIN_PASS` is set.

| Method | Path | Notes |
|---|---|---|
| POST | `/api/admin/login` | Body `{ "p": "<ADMIN_PASS>" }`, returns an admin token |
| POST | `/api/admin/delete` | Header `x-admin-token`; body `{ "u": "name" }`. This *does* ban the account. |
| GET | `/api/admin/accounts` | List accounts (requires admin token) |

Do not publish `ADMIN_PASS` in this wiki, in the README, or in any screenshot.

## Social, shop and auth helpers

The server also ships endpoints for friends (`/api/friends`, `/api/friend/*`), groups
(`/api/groups`, `/api/group/*`), the in-game shop (`/api/shop/*`), email/SMS verification
(`/api/send-code`, `/api/sms/send`) and OAuth (`/api/oauth/*`). They follow the same
`{ ok, msg }` convention.
