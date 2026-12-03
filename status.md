# 服务器运行状态

**心跳**: 2026-12-03 08:57:02 UTC / 北京时间 2026-12-03 16:57:02

## 游戏服

| 服务器 | 状态 | 在线 | 连接 | 运行时长 |
| --- | --- | --- | --- | --- |
| 本地测试(100) | running | 0 | 0 | 0d 0h 26m |
| 正式服(200) | running | 0 | 0 | 0d 0h 26m |

## Web 服务

- status: ok | 运行 ? | rss 0MB

## pm2 进程

| 进程 | 状态 | restarts | 内存 | 运行时长 |
| --- | --- | --- | --- | --- |
| mud-game | online | 4410 | 94MB | 0d 0h 26m |
| mud-web | online | 4301 | 90MB | 0d 0h 26m |
| mud-game-test | online | 1122 | 99MB | 0d 0h 26m |

## 系统

- 内存: 856MB / 3911MB
- 磁盘: 22% 已用（77G 可用）
- 端口监听: 31300✔ 31301✔ 8088✔

## 今日日志（UTC 2026-12-03）

- warn: 0 | error: 0 | fatal: 0

## 最近部署（deploy.log 末尾 20 行）

```
[2026-11-25 09:35:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-11-25 09:35:12] Verified release b365d268a2d09d27fb6dddb56beeb6a117b6d70f on web and both game services
[2026-12-02 09:25:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-02 09:25:29] Deployment failed at line 60; keep player database and inspect services
[2026-12-02 09:30:06] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-02 09:30:10] Verified release 9443851a616169cfb253264d6b42ed3ef172e3c6 on web and both game services
[2026-12-03 07:15:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-03 07:15:29] Deployment failed at line 60; keep player database and inspect services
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
```
