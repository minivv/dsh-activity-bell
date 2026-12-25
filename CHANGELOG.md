# Changelog

本文件记录 dsh-activity-bell 的重要变更；完整发布说明见 [GitHub Releases](https://github.com/minivv/dsh-activity-bell/releases)。

## 0.3.0 — 2026-12-25

### 兼容

- 适配 DSH 0.4.0-alpha.1：`engines.dsh` 与各 `@deepseek-ai/dsh-*` peer 追加 `^0.4.0-alpha.1`，`@deepseek-ai/cordis` peer 追加 `~4.2.2-alpha.3`；继续支持 DSH 0.3.x（含 0.3.0-rc.5）。
- 开发依赖升级到 DSH 0.4.0-alpha.1 与 cordis 4.2.2-alpha.3；保留 `uiSession.sessionStatus` 旧服务键写法以同时兼容 0.3.x 与 0.4.x。

## 0.2.1 — 2026-12-14

- 兼容 DSH 0.3.0-rc.1 与 0.3.0-rc.2。

## 0.2.0 — 2026-12-14

- 适配 DSH 0.3.0-rc.2，客户端升级到 React 19 运行时与类型。

## 0.1.2 — 2026-09-29

- 支持 DSH 0.2.0-rc.1：拓宽 peer 范围到 0.2.x，开发依赖升级到 0.2.0-rc.1。

## 0.1.1 — 2026-09-23

- 安装说明优先推荐 npm，补充徽章、WeiSpot 链接与相关插件推荐。

## 0.1.0 — 2026-09-23

- 首个版本：侧边栏活动铃铛、未读角标、按天分组活动列表、置顶 / 归档等。
