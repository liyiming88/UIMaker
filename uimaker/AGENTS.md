# UIMaker Instructions

Instructions for AI coding assistants using UIMaker for UI prototype generation.

## TL;DR Quick Checklist

- 理解用户需求：页面类型、组件、交互说明
- 检查依赖文件：`stitch_simulator.md`、`design_token.json`（如有）
- 创建项目文件夹：`<folder-name>/design.md` + `<folder-name>/task.md`
- 任务执行：按 `task.md` 顺序逐项完成，完成后标记 `[x]`
- 最终产物：生成 `<folder-name>/index.html`

## Two-Stage Workflow

### Stage 1: Proposal（提案阶段）

**触发命令：** `/uimaker-proposal` + (文件夹名称) + (要生成的内容描述)

**工作流程：**
1. 解析用户输入，提取文件夹名称和内容描述
2. 在项目根目录创建 `<folder-name>/` 文件夹
3. 创建 `design.md`：UI 设计方案文档
4. 创建 `task.md`：可验证的任务清单

**Guardrails（护栏）：**
- 优先采用最直接、最小化的实现
- 仅在明确需要时才增加复杂度
- 不在提案阶段编写任何代码
- 如有歧义，先提出问题澄清

### Stage 2: Apply（执行阶段）

**触发命令：** `/uimaker-apply` + (文件夹名称)

**工作流程：**
1. 读取 `<folder-name>/design.md` 和 `task.md`
2. 按照 `task.md` 中的任务顺序逐项执行
3. 每完成一项任务，更新 `task.md` 标记为 `- [x]`
4. 最终生成 `<folder-name>/index.html`

**Guardrails（护栏）：**
- 严格遵循 `stitch_simulator.md` 的架构规则
- 严格使用 `design_token.json` 的设计令牌（如存在）
- 保持编辑最小化，专注于请求的变更
- 完成所有任务后才能结束

---

## File Formats

### design.md 格式

```markdown
# UI Design: [简短描述]

## 目标概述
[1-2 句话说明要构建什么]

## 屏幕列表
| 屏幕 ID | 屏幕名称 | 描述 |
|---------|---------|------|
| home | 首页 | 主仪表盘 |
| detail | 详情页 | 产品详情 |

## 组件清单
### 屏幕: [screen-id]
- **Header:** [描述]
- **Content:** [描述]
- **Bottom Nav:** 是/否

## 设计令牌应用
- Primary Color: [来源]
- Font Display: [来源]
- Font Body: [来源]
- Border Radius: [来源]

## 特殊说明
[任何需要注意的交互或样式细节]
```

### task.md 格式

```markdown
# Tasks for [项目名称]

## 1. 环境准备
- [ ] 1.1 验证 stitch_simulator.md 存在
- [ ] 1.2 验证 design_token.json 存在（如需要）

## 2. UI 生成
- [ ] 2.1 创建 index.html 基础框架（如不存在）
- [ ] 2.2 生成 [Screen 1] 屏幕
- [ ] 2.3 生成 [Screen 2] 屏幕
- [ ] 2.4 配置 screens 数组

## 3. 验证
- [ ] 3.1 检查所有屏幕在 Viewer 中正常显示
- [ ] 3.2 验证设计令牌正确应用
```

---

## Directory Structure

```
project-root/
├── stitch_simulator.md      # UI 生成规则（必须存在）
├── design_token.json        # 设计令牌（可选）
├── template.html            # 模板文件（可选）
│
├── uimaker/                  # UIMaker 配置目录
│   └── AGENTS.md             # 本文件
│
├── <project-folder-1>/       # 用户创建的 UI 项目
│   ├── design.md             # UI 设计方案
│   ├── task.md               # 任务清单
│   └── index.html            # 生成的原型
│
└── <project-folder-2>/       # 另一个 UI 项目
    ├── design.md
    ├── task.md
    └── index.html
```

---

## Generation Rules (From stitch_simulator.md)

### 架构规则（The Containment Protocol）

1. **Viewer Tool vs App Prototype** 严格区分
   - Viewer Tool: `<body>` 只包含 Sidebar 和 Main Canvas
   - App Prototype: 所有 App UI 必须在 `screens` 数组的 `html` 字符串内

2. **禁止全局 App UI**
   - 永远不要把 Bottom Nav、FAB、Status Bar 放在 `<body>` 或 `<main>` 标签里
   - 正确: `const screens = [{ html: '<nav>...</nav>' }]`
   - 错误: `<body> ... <nav>App Nav</nav> </body>`

3. **屏幕自包含**
   - 如果 Screen A 需要 Bottom Nav，在 Screen A 的 HTML 字符串内写 `<nav>`
   - 如果 Screen B 是 Modal，不在 Screen B 的字符串内包含 `<nav>`

### 技术设置

- **Tailwind CSS:** 通过 CDN 引入，配置 extend 使用 design tokens
- **Icons:** Material Symbols Outlined
- **Fonts:** Google Fonts（根据 design_token.json 配置）
- **Data Structure:** `const screens = [{ id: 'home', name: 'Home', html: '...' }, ...]`

---

## Best Practices

### 简洁优先
- 默认生成 < 3 个屏幕
- 单文件实现，除非明确需要更多
- 避免不必要的复杂交互
- 选择经过验证的 UI 模式

### 复杂度触发条件
仅在以下情况添加复杂度：
- 用户明确要求多屏幕复杂交互
- 需要多个动态状态管理
- 涉及多种设备适配

### 质量检查
- 所有屏幕正常渲染
- 设计令牌正确应用
- 底部导航条件显示正确
- 字体、颜色、圆角符合规范

---

## Quick Reference

### 阶段指示
- `design.md` - 提案，尚未构建
- `task.md` - 实施步骤
- `index.html` - 已构建的原型

### 命令速查
```
/uimaker-proposal <folder> <description>  # 创建提案
/uimaker-apply <folder>                    # 执行任务
```

Remember: `design.md` 是愿景，`task.md` 是路径，`index.html` 是成果。
