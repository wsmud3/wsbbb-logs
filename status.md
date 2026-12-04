# 服务器运行状态

**心跳**: 2026-12-04 06:02:04 UTC / 北京时间 2026-12-04 14:02:04

## 游戏服

| 服务器 | 状态 | 在线 | 连接 | 运行时长 |
| --- | --- | --- | --- | --- |
| 本地测试(100) | running | 0 | 0 | 0d 20h 21m |
| 正式服(200) | running | 0 | 0 | 0d 20h 21m |

## Web 服务

- status: ok | 运行 ? | rss 0MB

## pm2 进程

| 进程 | 状态 | restarts | 内存 | 运行时长 |
| --- | --- | --- | --- | --- |
| mud-game | online | 4414 | 136MB | 0d 20h 21m |
| mud-web | online | 4305 | 97MB | 0d 20h 21m |
| mud-game-test | online | 1128 | 140MB | 0d 20h 21m |

## 系统

- 内存: 1071MB / 3911MB
- 磁盘: 22% 已用（77G 可用）
- 端口监听: 31300✔ 31301✔ 8088✔

## 今日日志（UTC 2026-12-04）

- warn: 0 | error: 0 | fatal: 0

## 最近部署（deploy.log 末尾 20 行）

```
[2026-12-03 07:20:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-03 07:20:11] Verified release 2b7bd73d58d3ef1ce1d3fc420dc87ad1c7427f6c on web and both game services
[2026-12-03 07:30:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-03 07:30:29] Deployment failed at line 60; keep player database and inspect services
[2026-12-03 07:35:08] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-03 07:35:13] Verified release 5c85e84443ded77d4e44a48428190ed41b65e594 on web and both game services
[2026-12-03 07:50:36] Deployment failed at line 60; keep player database and inspect services
[2026-12-03 07:55:06] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-03 07:55:11] Verified release 6e7ff81099846749804b66a17c611600387da26c on web and both game services
[2026-12-03 08:25:35] Deployment failed at line 60; keep player database and inspect services
[2026-12-03 08:30:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-03 08:30:12] Verified release 5b8d0506e2be5a6d600e9e9935c6c3f166ca5a65 on web and both game services
[2026-12-03 09:10:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-03 09:10:28] Deployment failed at line 60; keep player database and inspect services
[2026-12-03 09:15:08] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-03 09:15:13] Verified release 71ff875e1e8328be69ba3e26c4011aa7734f0e03 on web and both game services
[2026-12-03 09:35:06] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-03 09:35:28] Deployment failed at line 60; keep player database and inspect services
[2026-12-03 09:40:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-03 09:40:11] Verified release f3e5a1b4179f8475fafe01f55eb74c7bae15e93f on web and both game services
```
