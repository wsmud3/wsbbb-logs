# 服务器运行状态

**心跳**: 2026-12-06 15:12:02 UTC / 北京时间 2026-12-06 23:12:02

## 游戏服

| 服务器 | 状态 | 在线 | 连接 | 运行时长 |
| --- | --- | --- | --- | --- |
| 本地测试(100) | running | 0 | 0 | 0d 11h 56m |
| 正式服(200) | running | 1 | 0 | 0d 11h 56m |

## Web 服务

- status: ok | 运行 ? | rss 0MB

## pm2 进程

| 进程 | 状态 | restarts | 内存 | 运行时长 |
| --- | --- | --- | --- | --- |
| mud-game | online | 4425 | 133MB | 0d 11h 56m |
| mud-web | online | 4316 | 98MB | 0d 11h 56m |
| mud-game-test | online | 1145 | 136MB | 0d 11h 56m |

## 系统

- 内存: 941MB / 3911MB
- 磁盘: 22% 已用（77G 可用）
- 端口监听: 31300✔ 31301✔ 8088✔

## 今日日志（UTC 2026-12-06）

- warn: 0 | error: 0 | fatal: 0

## 最近部署（deploy.log 末尾 20 行）

```
[2026-12-04 08:35:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-04 08:35:12] Verified release c291c8a8b7467c11cf82b9c1011b13f00aa007fa on web and both game services
[2026-12-04 08:55:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-04 08:55:29] Deployment failed at line 60; keep player database and inspect services
[2026-12-04 09:00:08] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-04 09:00:13] Verified release 544957e156cd66bb5a7d19a33772f0bb5745ba3d on web and both game services
[2026-12-05 05:10:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-05 05:10:29] Deployment failed at line 60; keep player database and inspect services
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
```
