# FAQ

## Do I need to run `npm install`?

No. The project has zero runtime dependencies and only uses the Node standard library.

## How do I change the port?

```bash
PORT=9000 node server.js
```

`PORT` is the only thing that decides the listen port; the default is `8180`.

## Where are accounts and scores stored?

In `data/users.json` and `data/scores.json`, next to `server.js`. Set `SNAKE_DATA_DIR` to move
them elsewhere. If neither is writable the server falls back to the OS temp directory — which
means data disappears on reboot, so always set an explicit path in production.

## Why is the official account not on the leaderboard?

By design. At boot the server strips the official account's row from the leaderboard
(and saves the file only if something actually changed). Its account still exists and can log
in from the allowed IPs, it just never appears in rankings.

## How do I remove old test accounts?

Two ways:

1. `POST /api/admin/delete` with `x-admin-token` — but this **bans** the account as well.
2. Delete the entries directly from `data/users.json`, or keep those names in the boot cleanup
   list so they are removed on every start without being blacklisted.

Always back up `users.json` before editing it by hand, and never edit it while the server is
running — its in-memory state will overwrite your changes.

## Movement feels jittery on a bad connection

The client predicts input locally and the server echoes `lastSeq` to correct it. Above ~80 ms
latency the client disables prediction automatically to avoid rubber-banding. If latency is
consistently high, the problem is the network path, not the game loop.

## Are the installers signed?

No. macOS `.dmg`, Windows `.zip`, Android `.apk` and iOS `.ipa` are unsigned builds:
Windows needs WebView2 Runtime, iOS needs Sideloadly/AltStore, macOS needs the usual
Gatekeeper bypass on first launch.

## Can I run several rooms?

Yes. Every room owns its own `players`, `foods` and timer; joining a room does not affect
another room's match.

## Why does the wiki not list a HarmonyOS build?

There is no `.hap` artifact in the repo — the packaging project does not exist. Only these
six are shipped: `.dmg`, `-win64.zip`, `.deb`, `.apk`, `-unsigned.ipa`, `.scratch.sb3`.
