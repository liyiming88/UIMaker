---
description: 执行 UI 原型任务，根据 design.md 和 task.md 生成 index.html
---
<!-- UIMAKER:START -->
**Guardrails**
- 优先采用最直接、最小化的实现，仅在明确需要时才增加复杂度。
- 保持变更紧密围绕请求的结果。
- 严格遵循 `stitch_simulator.md` 的架构规则。
- 严格使用 `design_token.json` 的设计令牌（如存在）。
- 参考 `uimaker/AGENTS.md` 获取 UIMaker 规范和说明。

**Steps**
Track these steps as TODOs and complete them one by one.

1. **定位项目文件夹**
   - 从用户命令中提取 `<folder-name>`
   - 验证 `<folder-name>/design.md` 和 `<folder-name>/task.md` 存在
   - 如果不存在，提示用户先运行 `/uimaker-proposal`

2. **阅读设计文档**
   - 读取 `<folder-name>/design.md` 理解要构建什么
   - 读取 `<folder-name>/task.md` 获取任务清单
   - 确认理解所有屏幕和组件要求

3. **检查依赖**
   - 读取 `stitch_simulator.md` 了解生成规则
   - 如果 design.md 引用了 `design_token.json`，读取并解析设计令牌
   - 如果存在 `template.html`，考虑作为基础模板

4. **顺序执行任务**
   - 按照 `task.md` 中的任务顺序逐项执行
   - 遵循 `stitch_simulator.md` 的关键规则：
     - **Containment Protocol:** 所有 App UI 必须在 `screens` 数组的 `html` 字符串内
     - **禁止全局 App UI:** 不要把 Bottom Nav 等放在 `<body>` 标签里
     - **屏幕自包含:** 每个屏幕的 HTML 是独立快照
   - 每完成一项任务，立即更新 `task.md` 将 `- [ ]` 改为 `- [x]`

5. **生成 index.html**
   - 在 `<folder-name>/` 目录下生成 `index.html`
   - 如果 `index.html` 不存在：生成完整的 HTML 文件（包含 Viewer Shell）
   - 如果 `index.html` 已存在：只更新 `const screens = [...]` 数组

6. **验证完成**
   - 确认所有任务都标记为 `- [x]`
   - 确认 `index.html` 正确生成
   - 汇报完成状态

**Reference**
- 使用 `stitch_simulator.md` 了解 Viewer Tool Shell 的结构
- 使用 `design_token.json` 配置 Tailwind 主题扩展
- 检查 `uimaker/AGENTS.md` 获取格式和规范

**Output Format**
```
✅ 任务完成: <folder-name>/

已完成任务:
- [x] 1.1 ...
- [x] 1.2 ...
- [x] 2.1 ...

📄 生成文件: <folder-name>/index.html

🔗 预览：在浏览器中打开 index.html
```

**Error Handling**
- 如果 `design.md` 或 `task.md` 不存在：提示用户先运行 `/uimaker-proposal`
- 如果 `stitch_simulator.md` 不存在：报错并停止
- 如果任务执行中遇到问题：记录问题，询问用户如何继续
<!-- UIMAKER:END -->
