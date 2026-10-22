# Obsidian 与 Codex

笔记库：`D:\xudu27_valut`

## Codex 桌面端读写笔记

1. 在 Codex 项目列表选择 `xudu27_valut`。
2. 在该项目内新建聊天，使用本地目录。
3. 输入：`阅读“Codex接入说明.md”，在笔记末尾追加“桌面端测试完成”。`
4. 在 Obsidian 打开同名笔记，检查新增文字。

两端使用同一组 Markdown 文件，保存后即可在另一端查看。聊天记录不会自动互通。

## Obsidian 内嵌 Codex 面板

已配置现有 Claudian 2.0.21：

- Codex provider：启用。
- 运行方式：native-windows。
- CLI：桌面版内置 Codex 0.160.0。
- 模型：`gpt-6.1-sol`，沿用现有 `opencodex` provider。
- 权限：Safe；写入范围为笔记库。
- 认证：复用现有 Codex 登录与配置。

操作：

1. 打开 Obsidian；若已打开，关闭后重新打开。
2. `Ctrl+P` → 搜索 `Claudian` → `Open chat view`。
3. 新建会话；模型选择 `gpt-6.1-sol`，确认 provider 为 Codex。
4. 输入：`阅读“Codex接入说明.md”，在笔记末尾追加“Obsidian面板测试完成”。`
5. 按面板提示批准写入，检查笔记内容。

原有 Claude 会话保留；测试使用新会话。

## 验证与维护

- 现有笔记读取成功。
- 本说明已写入笔记库，并重新读取核验。
- app-server 初始化、模型列表与实际短对话成功，回复：`Obsidian-Codex 连接成功`。
- 尚未通过界面验证 Claudian 面板渲染及面板写入。

桌面版更新后若旧 CLI 路径失效：进入 Obsidian 设置 → Claudian → Codex → Codex CLI path，改为新版桌面端 `codex.exe` 路径。

当前 npm 版 Codex 0.139.0 无法解析现有配置中的 `default_tools_approval_mode = "writes"`；本次使用兼容的桌面版内置 CLI，未修改全局配置。

回退：本次修改前的 Claudian 设置备份位于笔记库 `.claudian` 目录，文件名以 `claudian-settings.before-codex-` 开头。关闭 Obsidian 后，用备份替换 `.claudian/claudian-settings.json`。

官方本地项目说明：https://developers.openai.com/codex/projects
