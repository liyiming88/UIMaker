# Tasks for Phase 1: Discovery & Entry

## 1. 环境准备
- [x] 1.1 验证 `stitch_simulator.md` 存在并可读取
- [x] 1.2 读取 `design_token.json` 获取设计令牌配置
- [x] 1.3 检查 `template.html` 是否可作为生成基础

## 2. UI 生成
- [x] 2.1 创建 `index.html` 基础框架
  - 包含完整的 Standard Tool Shell
  - 配置 Tailwind CSS 使用 design tokens
  - 导入 Google Fonts (Spline Sans, Noto Sans)
  - 导入 Material Symbols Outlined

- [x] 2.2 实现状态管理逻辑
  - 添加 `hasSmartCashPlan` boolean 状态变量
  - 实现条件渲染逻辑用于切换视图

- [x] 2.3 生成 Home Dashboard 屏幕 (home)
  - 实现 Header 区域（账户总览）
  - 实现可滚动内容区域
  - 实现 Bottom Navigation

- [x] 2.4 生成 CashOpportunitiesCard 组件
  - Header: "Cash Opportunities" 标题 + "New" 徽章
  - Visual: 对比条形图 (Current 2.48% vs SmartCash ~4.05%)
  - Action: "Create Smart Plan" 全宽按钮
  - 确保卡片位于列表第一位

- [x] 2.5 创建占位卡片
  - "FIL UK Pension Plan" 占位符卡片
  - "Stocks & Shares ISA" 占位符卡片

- [x] 2.6 配置 screens 数组
  - 确保 home 屏幕正确注册
  - 验证 HTML 结构符合 Containment Protocol

## 3. 样式验证
- [x] 3.1 验证设计令牌正确应用
  - Primary Color: #004B87
  - Page Background: #F2F4F8
  - Font Display: Spline Sans
  - Font Body: Noto Sans
  - Border Radius: 4px

- [x] 3.2 验证条形图视觉效果
  - Current bar 显示灰色
  - SmartCash bar 显示绿色渐变
  - 百分比数值正确显示

## 4. 功能验证
- [x] 4.1 验证 Viewer 正常工作
  - Sidebar 显示屏幕列表
  - 屏幕切换正常
  - View Source 功能正常

- [x] 4.2 验证条件渲染
  - `hasSmartCashPlan = false` 时显示 CashOpportunitiesCard
  - 卡片放置顺序正确（第一位）

- [x] 4.3 验证 CTA 按钮
  - "Create Smart Plan" 按钮可见且样式正确
  - (Note: 实际导航到 Phase 2 在后续阶段实现)

## 完成标准
- [x] 所有任务标记为完成
- [x] `phase1/index.html` 文件已生成
- [x] Prototype Viewer 中可正常查看 Home Dashboard
- [x] CashOpportunitiesCard 正确显示在第一位
- [x] 设计令牌正确应用到所有组件
