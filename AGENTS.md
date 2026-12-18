# CoffeeBean — 工作区指令

模块化 Unity 框架：**一个模块 = 一个 GitHub 仓库 = 一个独立功能**。游戏工程用 UPM Git 引用接入，Core 模块统一管理安装/卸载/升级/依赖。设计入口 `docs/design.md`（**先读 §0**：部分原始原则已被实际架构取代）。

## 铁律

1. `packages/` 下每个模块是**独立 git 仓库**，被根仓库 `.gitignore` 忽略 → 改模块要在 `packages/<模块>` 内各自提交推送，**不要**在根仓库提交模块内容。
2. `dev/`（联调 Unity 工程）**入库**：模块只是 UPM 包跑不了测试，CI 需要消费工程。只排除生成物。
3. Core 是**可选**的：模块主程序集零 Core 依赖，只在 `Runtime/Bridge/` 用 `versionDefines` + `defineConstraints: ["COFFEEBEAN_CORE"]` 条件编译接入；不装 Core 模块照常独立工作。
4. `CoffeeBeanToolAttribute` 在各模块 Editor 程序集里是**同名副本**（Hub 按全名反射匹配）→ 改它必须同步所有副本。
5. Hub 工具形态**纯结构判定**：`EditorWindow` 派生类 → 独立窗口；`static class` + `public static void DrawTool(Action requestRepaint)` → 内嵌面板。**不要给 attribute 加字段**。
6. 新模块从 `templates/module/` 复制（见其 `PLACEHOLDERS.md`）。模块版本**只有一处真相**：`packages/com.coffeebean.core/Editor/Resources/coffeebean.registry.json`（CI 从它读各模块 latest tag，别在 README / 工作流里硬编码）。
7. 测试：`powershell -File scripts/run-editmode-tests.ps1`（CI 实际用 game-ci action，不调这个脚本）。

## 记忆系统

长期记忆已改为 **dsh-plugin-memory**（store `C:\Users\Administrator\.memory`，插件每次会话自动注入 SOUL/MEMORY/index）。

- **以插件记忆为准**：接活前先读插件注入的 index；命中再读 `C:\Users\Administrator\.memory\**` 的对应页面。
- **收尾**：必须做 memory digest——更新相关页面 + `index.md` + 追加 `log.md`（插件会提醒；确无新增也要在 log 记一条说明）。
- 旧的自维护记忆 `.dsh/memory/` 已于 2026-12-18 **冻结为只读历史**（原文亦保存在插件 `raw/coffeebean-legacy-memory-2026-12-18/`）；不要再往旧库写，避免双写分裂。
- 插件记忆是跨项目共享的；新增页用 `coffeebean-` 前缀，改共享 `index.md`/`log.md` 要读后合并。
- 人格尚未确认（BOOTSTRAP pending）：用户确认前不要擅自填 `SOUL.md`。
