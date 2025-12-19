# Tasks for Nexus Smart Cash (smart-1)

## 1. 环境准备
- [x] 1.1 验证 stitch_simulator.md 存在
- [x] 1.2 确认 design_token.json 可用并已理解

## 2. UI 生成
- [x] 2.1 创建 `index.html` 基础框架（基于 template.html 或 stitch_simulator.md 规则）
- [x] 2.2 实现 `HomeScreen` 基础布局（Header, ScrollView Background）
- [x] 2.3 实现 `CashOpportunitiesCard` 组件（Condition A：Chart, Badge, Button）
- [x] 2.4 实现 `ActivePerformanceCard` 组件（Condition B：Status, Balance）
- [x] 2.5 实现 `Legacy Cards` 组件（Pension, ISA 占位符）
- [x] 2.6 组装 `HomeScreen` 并实现 Conditional Rendering 逻辑 (`user.hasSmartCashPlan`)
- [x] 2.7 添加 DevTools 状态切换按钮（为了演示方便）

## 3. 验证
- [x] 3.1 验证 New User 状态下显示 Opportunities Card 且位于顶部
- [x] 3.2 验证 Active User 状态下显示 Performance Card
- [x] 3.3 验证图表和样式的设计令牌应用正确
