# 同步官方记录

每次同步官方 release 在此追加一行。规则见 `ext/AGENTS.md` §7。

| 日期 | 官方版本 | 操作 | 冲突文件 | 处理方式 | 验证结果 | 执行人 |
|---|---|---|---|---|---|---|
| 2026-11-13 | v1.0.0-rc.50（`f2aa91232`） | **建立基线**：fork 自 `QuantumNous/new-api`，`main`/`develop` 均指向该 tag | 无 | — | 官方源码未改动 | ftcaicai |
| 2026-11-14 | v1.0.0-rc.51（`c9c6da278`） | sync/20261114-rc51真实merge release | 无 | 官方34文件原样合并，自有HOOKS保留 | 完整UbuntuPR CI43545005397后端/前端与差异门禁全success后merge0ebd2e0e2并同步main/develop；本地Windowscleanup及optional全lint失败仍保留，见acceptance/p1/upstream-rc51-sync.md | ftcaicai |
| 2026-12-03 | v1.0.0-rc.52（`04dfcbb71`） | `sync/20261203` 合并官方 release（50 个提交） | `controller/video_proxy.go`、`model/ability.go`、`pkg/jsplugin/registry.go`、`pluginkit/engine.go`、`relay/channel/task/jsplugin/adaptor.go`、`relay/requestplugin/plan.go`、`relay/requestplugin/task_report.go`、`relay/responses_websocket.go` | 按新模块边界迁移 H1，保留任务归档、目标检查和渠道级插件路由；见 [迁移 RFC](rfc/2026-12-03-rc52-plugin-hooks.md) | 四个 Go 模块的 vet、构建及全量测试通过；插件 fixture 43/43，两套前端生产构建通过。SQLite 3.50.4、MySQL 8.4.9、PostgreSQL 16.13 的归档与品牌登录通过。差异门禁 H1 为 52 文件、4668/6000 行；完整结果、三库命令与平台差异见 [同步 PR #8](https://github.com/ftcaicai/cmh-gateway/pull/8) | ftcaicai（Codex 辅助） |
