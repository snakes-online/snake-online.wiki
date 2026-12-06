# Snake Online Wiki

**English** | [简体中文](#简体中文)

Real-time multiplayer Snake served by a **zero-dependency** Node.js server — the WebSocket protocol is hand-written, so no framework and no `npm install`.

**Play:** <https://snake-online.us.ci> · **Mirror:** <https://snakes-online.github.io>
**Source:** <https://github.com/snakes-online/snake-online>
**Releases:** <https://github.com/snakes-online/snake-online/releases>

## Contents

- [[Getting-Started]] — run it locally in one command
- [[Server-API]] — REST and WebSocket endpoints
- [[Deployment]] — Hostless / Cloudflare / self-hosted
- [[FAQ]] — ports, data files, leaderboard questions

## Quick start

    git clone https://github.com/snakes-online/snake-online
    cd snake-online
    node server.js

Open <http://localhost:8180>. Node.js 14+ is the only requirement.

## Downloads

| Platform | File |
|---|---|
| macOS | `贪吃蛇.dmg` |
| Windows | `贪吃蛇-win64.zip` |
| Linux | `贪吃蛇.deb` |
| Android | `贪吃蛇.apk` |
| iOS | `贪吃蛇-unsigned.ipa` |
| Scratch | `联机贪吃蛇.sb3` |

All builds live on the [Releases page](https://github.com/snakes-online/snake-online/releases).

## Features at a glance

- Rooms: each room owns its own match state
- Death drops: a dead snake's body turns into food segment by segment
- Accounts and an all-time leaderboard
- In-match chat
- Background music with a one-click toggle
- A Scratch 3 / TurboWarp extension for calling the multiplayer API from blocks

---

# 简体中文

实时多人贪吃蛇，服务端是**零依赖**的 Node.js 进程——WebSocket 协议是手写的，没有框架，也不用 `npm install`。

**线上：** <https://snake-online.us.ci> · **镜像：** <https://snakes-online.github.io>
**源码：** <https://github.com/snakes-online/snake-online>
**发布：** <https://github.com/snakes-online/snake-online/releases>

## 目录

- [[Getting-Started]] —— 一条命令在本地跑起来
- [[Server-API]] —— REST 与 WebSocket 接口
- [[Deployment]] —— Hostless / Cloudflare / 自建
- [[FAQ]] —— 端口、数据文件、排行榜

## 快速开始

    git clone https://github.com/snakes-online/snake-online
    cd snake-online
    node server.js

浏览器打开 <http://localhost:8180>。只要 Node.js 14 以上，别的都不用装。

## 下载

| 平台 | 文件 |
|---|---|
| macOS | `贪吃蛇.dmg` |
| Windows | `贪吃蛇-win64.zip` |
| Linux | `贪吃蛇.deb` |
| 安卓 | `贪吃蛇.apk` |
| iOS | `贪吃蛇-unsigned.ipa` |
| Scratch | `联机贪吃蛇.sb3` |

所有构建都在 [Releases](https://github.com/snakes-online/snake-online/releases) 上。

## 功能一览

- 房间：每个房间各自独立对局
- 死亡掉落：撞死的蛇，身体会一段段变成食物
- 账号与历史最高分排行榜
- 局内聊天
- 背景音乐，一个开关就能关
- Scratch 3 / TurboWarp 扩展，用积木调用联机接口
