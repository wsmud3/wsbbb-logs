# 服务器运行状态

**心跳**: 2026-12-26 06:42:27 UTC / 北京时间 2026-12-26 14:42:27

## 游戏服

| 服务器 | 状态 | 在线 | 连接 | 运行时长 |
| --- | --- | --- | --- | --- |
| 本地测试(100) | running | 0 | 0 | 10d 23h 26m |
| 正式服(200) | running | 0 | 0 | 10d 23h 26m |

## Web 服务

- status: ok | 运行 ? | rss 0MB

## pm2 进程

| 进程 | 状态 | restarts | 内存 | 运行时长 |
| --- | --- | --- | --- | --- |
| mud-game | online | 3 | 142MB | 10d 23h 27m |
| mud-web | online | 3 | 103MB | 10d 23h 27m |
| mud-game-test | online | 5 | 144MB | 10d 23h 27m |

## 系统

- 内存: 1001MB / 3911MB
- 磁盘: 23% 已用（76G 可用）
- 端口监听: 31300✔ 31301✔ 8088✔

## 今日日志（UTC 2026-12-26）

- warn: 0 | error: 0 | fatal: 0

## 最近部署（deploy.log 末尾 20 行）

```
[2026-12-08 08:30:14] Verified release 7aeec0e2d308a0dafe4d1d066c383f0565c4ebda on web and both game services
[2026-12-08 08:35:10] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 08:35:32] Deployment failed at line 60; keep player database and inspect services
[2026-12-08 08:40:09] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 08:40:14] Verified release ee66d626e62395997a9b466af691417f591f17dd on web and both game services
[2026-12-08 08:45:08] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-08 08:45:27] Verified release f90f16d3f657a72633f3cbf65eda4aaecf80ff92 on web and both game services
[2026-12-09 07:25:13] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-09 07:25:34] Deployment failed at line 60; keep player database and inspect services
[2026-12-09 07:30:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-09 07:30:11] Verified release 15c7334aec755c11b6f2b2e014cc0f276ce30c63 on web and both game services
[2026-12-14 01:55:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-14 01:55:29] Deployment failed at line 60; keep player database and inspect services
[2026-12-14 02:00:06] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-14 02:00:13] Verified release ded5863c304c6e2ac053e368ee26ad3f37036551 on web and both game services
[2026-12-15 07:15:07] package-lock.json 未变化且依赖自检通过，跳过 npm ci
[2026-12-15 07:15:29] Verified release d068f1d6f0389f634a225524220509df3c64d411 on web and both game services
[2026-12-16 18:22:11] Deployment failed at line 21; keep player database and inspect services
[2026-12-20 02:05:42] Deployment failed at line 21; keep player database and inspect services
[2026-12-24 05:45:53] Deployment failed at line 21; keep player database and inspect services
```
