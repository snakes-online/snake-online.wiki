# FAQ

**English** | [简体中文](#简体中文)

## Do I need to run `npm install`?

No. The project has zero runtime dependencies and only uses the Node standard library.

## How do I change the port?

```bash
PORT=9000 node server.js
```

`PORT` is the only thing that decides the listen port; the default is `8180`.

## Where are accounts and scores stored?

In `data/users.json` and `data/scores.json`, next to `server.js`. Set `SNAKE_DATA_DIR` to move them elsewhere. If neither is writable the server falls back to the OS temp directory — which means data disappears on reboot, so always set an explicit path in production.

## Why is the official account not on the leaderboard?

By design. At boot the server strips the official account's row from the leaderboard (and saves the file only if something actually changed). Its account still exists and can log in from the allowed IPs, it just never appears in rankings.

## How do I remove old test accounts?

Two ways:

1. `POST /api/admin/delete` with `x-admin-token` — but this **bans** the account as well.
2. Delete the entries directly from `data/users.json`, or keep those names in the boot cleanup list so they are removed on every start without being blacklisted.

Always back up `users.json` before editing it by hand, and never edit it while the server is running — its in-memory state will overwrite your changes.

## Movement feels jittery on a bad connection

The client predicts input locally and the server echoes `lastSeq` to correct it. Above ~80 ms latency the client disables prediction automatically to avoid rubber-banding. If latency is consistently high, the problem is the network path, not the game loop.

## The captcha keeps asking me again after I solved it

Two things to know:

- hCaptcha tickets live **2 minutes** and are **single-use**. Solve it, then submit within the window; the client resets the widget right before the ticket expires.
- If you see "please finish the human verification" the moment you press log in, the ticket was already consumed by a previous attempt — solve it again.

## Are the installers signed?

No. macOS `.dmg`, Windows `.zip`, Android `.apk` and iOS `.ipa` are unsigned builds: Windows needs WebView2 Runtime, iOS needs Sideloadly/AltStore, macOS needs the usual Gatekeeper bypass on first launch.

## Can I run several rooms?

Yes. Every room owns its own `players`, `foods` and timer; joining a room does not affect another room's match.

## Why does the wiki not list a HarmonyOS build?

There is no `.hap` artifact in the repo — the packaging project does not exist. Only these six are shipped: `.dmg`, `-win64.zip`, `.deb`, `.apk`, `-unsigned.ipa`, `.sb3`.

---

# 简体中文

## 需要跑 `npm install` 吗？

不需要。项目零运行时依赖，只用 Node 标准库。

## 怎么改端口？

```bash
PORT=9000 node server.js
```

监听端口只看 `PORT`，默认 `8180`。

## 账号和分数存在哪？

`server.js` 旁边的 `data/users.json` 和 `data/scores.json`。想换地方就设 `SNAKE_DATA_DIR`。两个位置都不可写时，服务端会退到系统临时目录——那意味着重启就丢数据，所以线上一定要显式指定路径。

## 为什么官方账号不在排行榜上？

这是设计如此。启动时服务端会把官方账号那一行从排行榜里剔掉（只在真的改了内容时才写文件）。账号本身还在，也能从允许的 IP 登录，只是永远不出现在排名里。

## 怎么删掉以前测试留下的账号？

两种办法：

1. 用 `x-admin-token` 调 `POST /api/admin/delete` —— 但这**同时会把账号封掉**
2. 直接改 `data/users.json` 删掉那几条，或者把名字写进启动清理名单，每次启动自动清掉且不进黑名单

手改 `users.json` 之前一定先备份，而且千万别在服务运行中改——内存里的状态会把你的修改覆盖掉。

## 网络差的时候操作发飘

客户端在本地做输入预测，服务端回传 `lastSeq` 做纠正。延迟超过大约 80 毫秒时，客户端会自动关掉预测，避免来回拉扯。如果延迟一直很高，问题在网络链路，不在游戏循环。

## 明明做完人机验证，它又让我再做一次

两点要清楚：

- hCaptcha 票据只有 **2 分钟**有效期，而且**一次性的**。做完就尽快提交；客户端会在票据快过期前主动重置
- 如果你一点登录就提示「请先完成上方的人机验证」，说明这张票已经被上一次尝试用掉了，得重新验一次

## 安装包签名了吗？

没有。macOS 的 `.dmg`、Windows 的 `.zip`、安卓的 `.apk`、iOS 的 `.ipa` 都是未签名构建：Windows 需要 WebView2 Runtime，iOS 需要 Sideloadly/AltStore，macOS 首次打开要过一次 Gatekeeper。

## 能同时开多个房间吗？

能。每个房间有自己的 `players`、`foods` 和定时器，进一个房间不影响另一个房间的对局。

## 为什么 wiki 里没有鸿蒙版本？

仓库里没有 `.hap` 产物，打包工程压根没做。只发这六个：`.dmg`、`-win64.zip`、`.deb`、`.apk`、`-unsigned.ipa`、`.sb3`。
