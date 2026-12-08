# 服务器运行状态

**心跳**: 2026-12-08 08:27:02 UTC / 北京时间 2026-12-08 16:27:02

## 游戏服

| 服务器 | 状态 | 在线 | 连接 | 运行时长 |
| --- | --- | --- | --- | --- |
| 本地测试(100) | running | 0 | 0 | 0d 0h 0m |
| 正式服(200) | running | 0 | 0 | 0d 0h 1m |

## Web 服务

- status: ok | 运行 ? | rss 0MB

## pm2 进程

| 进程 | 状态 | restarts | 内存 | 运行时长 |
| --- | --- | --- | --- | --- |
| mud-game | online | 4438 | 95MB | 0d 0h 1m |
| mud-web | online | 4329 | 88MB | 0d 0h 1m |
| mud-game-test | online | 1166 | 128MB | 0d 0h 0m |

## 系统

- 内存: 913MB / 3911MB
- 磁盘: 22% 已用（77G 可用）
- 端口监听: 31300✔ 31301✔ 8088✔

## 今日日志（UTC 2026-12-08）

- warn: 0 | error: 0 | fatal: 0

## 最近部署（deploy.log 末尾 20 行）

```
[2026-12-07 08:35:08] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-07 08:35:13] Verified release 2c1b7bcafafddc4f29e94d6a1f4dfa21a5430db5 on web and both game services
[2026-12-08 07:20:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 07:20:29] Deployment failed at line 60; keep player database and inspect services
[2026-12-08 07:25:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 07:25:12] Verified release f1c2fa438dbd206e964293118fd625fe888d78cb on web and both game services
[2026-12-08 07:50:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 07:50:29] Deployment failed at line 60; keep player database and inspect services
[2026-12-08 07:55:11] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 07:55:33] Deployment failed at line 60; keep player database and inspect services
[2026-12-08 08:00:06] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 08:00:11] Verified release 32d318ad215e2d0324d5b77844ea90b48176fdfa on web and both game services
[2026-12-08 08:05:08] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 08:05:30] Deployment failed at line 60; keep player database and inspect services
[2026-12-08 08:10:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 08:10:29] Deployment failed at line 60; keep player database and inspect services
[2026-12-08 08:15:06] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 08:15:11] Verified release 65f1006997d171867b182af2e7c1965ae5194e71 on web and both game services
[2026-12-08 08:25:09] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 08:25:30] Deployment failed at line 60; keep player database and inspect services
```
