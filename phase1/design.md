# UI Design: Nexus Smart Cash - Phase 1 Discovery & Entry

## 目标概述
在现有 Home Dashboard 中注入一个新的入口点——"Cash Opportunities" 卡片。该卡片根据用户状态（`hasSmartCashPlan`）条件性显示，作为用户发现 SmartCash 功能的第一触点。

## 业务逻辑

### 显示条件 (Display Logic)
| 用户状态 | `hasSmartCashPlan` | 显示组件 |
|----------|-------------------|----------|
| 新用户/无计划 | `false` | `CashOpportunitiesCard` |
| 计划激活 | `true` | `ActivePerformanceCard` (Phase 5 范围) |

**实现说明：** 使用简单的 boolean 标志 `hasSmartCashPlan` 在 mock 用户状态中切换两个视图。

## 屏幕列表
| 屏幕 ID | 屏幕名称 | 描述 |
|---------|---------|------|
| home | Home Dashboard | 主仪表盘，包含新注入的 CashOpportunitiesCard |

## 组件清单

### 屏幕: home (Home Dashboard)

#### 1. CashOpportunitiesCard（核心新增组件）
**放置规则：** 必须作为可滚动列表的**第一个**项目，严格位于现有 "FIL UK Pension Plan" 和 "Stocks & Shares ISA" 卡片之上。

**Header 区域:**
- 标题文字: "Cash Opportunities"
- 右侧: "New" 徽章 (醒目配色，使用 primary color 背景)

**Visual 区域 - 对比条形图:**
- **Bar 1 (Current):**
  - 颜色: Gray (#9CA3AF)
  - 标签: "Current"
  - 值: 2.48%
  
- **Bar 2 (SmartCash):**
  - 颜色: 绿色渐变 (#10B981 → #34D399)
  - 标签: "SmartCash"
  - 值: ~4.05%
  - 视觉上明显更高，体现收益优势

**Action 区域:**
- 全宽主按钮
- 文案: "Create Smart Plan"
- 样式: Primary color 背景 (#004B87)
- 交互: 点击后导航到 Configuration Page (Phase 2)

#### 2. 现有占位卡片（不重新生成）
- "FIL UK Pension Plan" 卡片 (静态占位符)
- "Stocks & Shares ISA" 卡片 (静态占位符)

**约束：** 不要为 Pension 或 ISA 卡片重新生成代码；将其视为现有的静态占位符。

#### 3. Bottom Navigation
- 包含标准导航项目: Home (active), Wallet, Profile 等
- 保持在屏幕底部固定

## 设计令牌应用 (From design_token.json)

| 属性 | Token 来源 | 值 |
|------|-----------|-----|
| Primary Color | `color.primary.value` | #004B87 |
| Page Background | `color.background.page.value` | #F2F4F8 |
| Font Display | `fontFamily.display.value` | 'Spline Sans', sans-serif |
| Font Body | `fontFamily.body.value` | 'Noto Sans', sans-serif |
| Border Radius | `borderRadius.base.value` | 4px |

### 字体使用规则
- **Headings / 大数字:** 使用 `font-display` (Spline Sans)
  - "Cash Opportunities" 标题
  - 收益率百分比数字 (2.48%, ~4.05%)
- **正文 / 标签 / 按钮:** 使用 `font-body` (Noto Sans)
  - "Current", "SmartCash" 标签
  - "Create Smart Plan" 按钮文字
  - "New" 徽章文字

## 交互规范

### CTA 按钮交互
| 触发 | 行为 |
|------|------|
| 点击 "Create Smart Plan" | 导航到 Configuration Page (Phase 2) |

### 条形图动效 (可选增强)
- 页面加载时条形图可带有简单的从左到右的动画效果
- SmartCash 条可使用 pulse 或 glow 效果突出显示

## 视觉层次结构

```
┌─────────────────────────────────────┐
│ [ Cash Opportunities ]  [NEW badge] │  ← Header
├─────────────────────────────────────┤
│                                     │
│  Current   ████████░░░░░░ 2.48%     │  ← Bar Chart
│  SmartCash ██████████████ ~4.05%    │     (Green bar longer)
│                                     │
├─────────────────────────────────────┤
│      [ Create Smart Plan ]          │  ← Full-width CTA
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ FIL UK Pension Plan (placeholder)   │  ← Existing card
└─────────────────────────────────────┘

┌─────────────────────────────────────┐
│ Stocks & Shares ISA (placeholder)   │  ← Existing card
└─────────────────────────────────────┘
```

## 特殊说明

1. **条件渲染:** 实现一个简单的状态切换机制，可以通过修改 `hasSmartCashPlan` 变量来测试两种视图的显示效果。

2. **渐进式增强:** Phase 1 仅实现 `CashOpportunitiesCard`；`ActivePerformanceCard` (Phase 5) 可暂时用占位符表示或隐藏。

3. **占位卡片样式:** Pension 和 ISA 卡片使用简化的占位符样式，保持视觉一致性但不包含详细功能。

4. **响应式考虑:** 保持移动端优先设计，卡片在 iPhone 设备框架内完美适配。
