# Snake Online Wiki

Real-time multiplayer Snake served by a **zero-dependency** Node.js server — the WebSocket
protocol is hand-written, so no framework and no `npm install`.

**Play:** <https://snake-online.up.railway.app>
**Source:** <https://github.com/s2ys9jgn4d-star/snake-online>
**Releases:** <https://github.com/s2ys9jgn4d-star/snake-online/releases>

## Contents

- [[Getting-Started]] — run it locally in one command
- [[Server-API]] — REST and WebSocket endpoints
- [[Deployment]] — Railway / Cloudflare / self-hosted
- [[FAQ]] — ports, data files, leaderboard questions

## Quick start

    git clone https://github.com/s2ys9jgn4d-star/snake-online
    cd snake-online
    node server.js

Open <http://localhost:8180>. Node.js 14+ is the only requirement.

## Downloads

| Platform | File |
|---|---|
| macOS | `snake-online-macos.dmg` |
| Windows | `snake-online-win64.zip` |
| Linux | `snake-online-linux.deb` |
| Android | `snake-online-android.apk` |
| iOS | `snake-online-ios-unsigned.ipa` |
| Scratch | `snake-online-scratch.sb3` |

All builds live on the [Releases page](https://github.com/s2ys9jgn4d-star/snake-online/releases).

## Features at a glance

- Rooms: each room owns its own match state
- Death drops: a dead snake's body turns into food segment by segment
- Accounts and an all-time leaderboard
- In-match chat
- A Scratch 3 / TurboWarp extension for calling the multiplayer API from blocks