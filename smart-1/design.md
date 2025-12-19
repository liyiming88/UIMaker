# UI Design: Nexus Smart Cash - Phase 1

## 目标概述
为 Nexus Smart Cash 应用构建"发现与入口"（Phase 1）原型。主要目标是在现有的 `HomeScreen` 中根据用户状态动态注入新的入口卡片，引导用户发现或查看 Smart Cash 计划。

## 屏幕列表
| 屏幕 ID | 屏幕名称 | 描述 |
|---------|---------|------|
| home | 首页 | 主仪表盘，包含现有资产卡片和新的 Smart Cash 入口 |

## 组件清单
### 屏幕: home
- **Header:** 标准应用标题栏，显示应用名称或 Logo。
- **Condition A (CashOpportunitiesCard):**
    - 仅当 `user.hasSmartCashPlan == false` 时显示。
    - **Header:** 标题 "Cash Opportunities"，带有 "New" Badge。
    - **Visual:** 对比柱状图：
        - Bar 1 (Gray): "Current" yield (2.48%)。
        - Bar 2 (Green Gradient): "SmartCash" yield (~4.05%)。
    - **Action:** 全宽主按钮 "Create Smart Plan"。
- **Condition B (ActivePerformanceCard):**
    - 仅当 `user.hasSmartCashPlan == true` 时显示。
    - **Content:** 显示活跃计划状态（根据 Phase 5 简要描述，包含验证图标、余额、收益率等）。
- **Legacy Cards:**
    - "FIL UK Pension Plan"（静态占位符）。
    - "Stocks & Shares ISA"（静态占位符）。
- **Placement:** 新卡片（Condition A 或 B）必须位于 Legacy Cards 列表的最上方。

## 设计令牌应用
- Primary Color: `#004B87` (from design_token.json)
- Background: `#F2F4F8` (from design_token.json)
- Font Display: `'Spline Sans', sans-serif`
- Font Body: `'Noto Sans', sans-serif`
- Border Radius: `4px` (Base)

## 特殊说明
- 使用 `user.hasSmartCashPlan` 布尔值作为模拟状态的切换开关。
- 需要在该页面添加一个用于演示的调试/模拟切换按钮，以便在 "New User" 和 "Active User" 状态之间快速切换。
- CSS 需严格遵循 Containment Protocol（所有 UI 都在 screens 数组内）。
