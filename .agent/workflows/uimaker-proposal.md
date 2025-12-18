---
description: 创建 UI 原型提案，生成 design.md 和 task.md 文件
---
<!-- UIMAKER:START -->
**Guardrails**
- 优先采用最直接、最小化的实现，仅在明确需要时才增加复杂度。
- 保持变更紧密围绕请求的结果。
- 参考 `uimaker/AGENTS.md` 和 `stitch_simulator.md` 获取 UIMaker 规范和说明。
- 识别任何模糊或歧义的细节，在编辑文件之前提出必要的后续问题。
- **不要在提案阶段编写任何代码。** 只创建设计文档（design.md, task.md）。代码实现在用户批准后的 apply 阶段进行。

**Steps**
1. **解析用户输入**
   - 从用户命令中提取 `<folder-name>` 和 `<description>`
   - 如果信息不完整或模糊，询问澄清问题

2. **检查环境**
   - 确认 `stitch_simulator.md` 存在
   - 检查 `design_token.json` 是否存在（记录是否需要使用）
   - 检查 `template.html` 是否存在（可作为生成基础）

3. **创建项目文件夹**
   - 在项目根目录创建 `<folder-name>/` 目录

4. **创建 design.md**
   - 基于用户描述，撰写 UI 设计方案
   - 包含：目标概述、屏幕列表、组件清单、设计令牌应用、特殊说明
   - 使用 `uimaker/AGENTS.md` 中定义的格式

5. **创建 task.md**
   - 将设计分解为可验证的小粒度工作项
   - 包含：环境准备、UI 生成（每个屏幕一个任务）、验证
   - 使用 `- [ ]` 格式的任务清单
   - 确保用户可见进展

6. **汇报提案**
   - 总结创建的文件和内容
   - 等待用户审核和批准
   - 不要自动开始 apply 阶段

**Reference**
- 阅读 `uimaker/AGENTS.md` 了解完整的 UIMaker 规范
- 阅读 `stitch_simulator.md` 了解 UI 生成的架构规则
- 如果存在 `design_token.json`，确保在 design.md 中引用

**Output Format**
```
📁 Created: <folder-name>/
├── design.md  - UI 设计方案
└── task.md    - 任务清单 (N 项待完成)

准备好后，请运行 /uimaker-apply <folder-name> 开始实施。
```
<!-- UIMAKER:END -->
