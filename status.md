# 服务器运行状态

**心跳**: 2026-12-07 21:27:02 UTC / 北京时间 2026-12-08 05:27:02

## 游戏服

| 服务器 | 状态 | 在线 | 连接 | 运行时长 |
| --- | --- | --- | --- | --- |
| 本地测试(100) | running | 0 | 0 | 0d 12h 51m |
| 正式服(200) | running | 1 | 0 | 0d 12h 51m |

## Web 服务

- status: ok | 运行 ? | rss 0MB

## pm2 进程

| 进程 | 状态 | restarts | 内存 | 运行时长 |
| --- | --- | --- | --- | --- |
| mud-game | online | 4429 | 137MB | 0d 12h 51m |
| mud-web | online | 4320 | 97MB | 0d 12h 51m |
| mud-game-test | online | 1151 | 136MB | 0d 12h 51m |

## 系统

- 内存: 1015MB / 3911MB
- 磁盘: 22% 已用（77G 可用）
- 端口监听: 31300✔ 31301✔ 8088✔

## 今日日志（UTC 2026-12-07）

- warn: 0 | error: 0 | fatal: 0

## 最近部署（deploy.log 末尾 20 行）

```
[2026-12-05 05:15:09] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-05 05:15:14] Verified release 13247b0ef05c710107975721baedddc84e7712ac on web and both game services
[2026-12-06 02:50:08] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-06 02:50:30] Deployment failed at line 60; keep player database and inspect services
[2026-12-06 02:55:06] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-06 02:55:28] Deployment failed at line 60; keep player database and inspect services
[2026-12-06 03:00:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-06 03:00:12] Verified release e3b0cc6deb4710fdd8cb36675d3e4009abb766b9 on web and both game services
[2026-12-06 03:10:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-06 03:10:29] Deployment failed at line 60; keep player database and inspect services
[2026-12-06 03:15:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-06 03:15:12] Verified release 302647eee024a3c2fa74ff3905deb0c5a032d37d on web and both game services
[2026-12-07 07:50:08] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-07 07:50:29] Deployment failed at line 60; keep player database and inspect services
[2026-12-07 07:55:08] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-07 07:55:13] Verified release fbe23d5b434bf7825cd795e49dc9568040f07e5c on web and both game services
[2026-12-07 08:30:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-07 08:30:29] Deployment failed at line 60; keep player database and inspect services
[2026-12-07 08:35:08] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-07 08:35:13] Verified release 2c1b7bcafafddc4f29e94d6a1f4dfa21a5430db5 on web and both game services
```
