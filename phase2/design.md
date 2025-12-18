# UI Design: Nexus Smart Cash - Phase 2 Configuration ("Tactical Cockpit")

## 目标概述
在 Phase 1 基础上新增一个动态配置页面，用户可以在此配置投资策略。UI 必须根据用户选择实时更新，所有状态变化即时反映在界面上。

## 基础约束
- **继承自：** `phase1/index.html`
- **方法：** 在现有 `screens` 数组中添加新屏幕
- **交互源：** 从 Home Dashboard 的 "Create Smart Plan" 按钮进入

## 屏幕列表
| 屏幕 ID | 屏幕名称 | 描述 |
|---------|---------|------|
| home | Home Dashboard | (来自 Phase 1) |
| config | Configuration | 新增 - 策略配置页面 "Tactical Cockpit" |

---

## 组件清单

### 屏幕: config (Configuration Page)

**布局结构：** 垂直可滚动表单 + 底部固定 Footer

```
┌──────────────────────────────────┐
│ ← Back       Configuration       │  ← Top Header
├──────────────────────────────────┤
│                                  │
│ [Section 1: Asset Selection]     │
│                                  │
│ [Section 2: Execution Strategy]  │
│                                  │
│ [Section 3: X-Ray Panel]         │  ← Scrollable
│                                  │
│ [Section 4: Deposit Input]       │
│                                  │
│ [Section 5: Funding Source]      │
│                                  │
├──────────────────────────────────┤
│      [ Preview Plan ]            │  ← Sticky Footer
└──────────────────────────────────┘
```

---

### Section 1: Asset Selection (资产选择)

**UI 组件：** 自定义下拉选择器
**标签：** "1. Choose Asset Class"

**数据模型 (3个选项)：**

| Asset ID | 名称 | Underlying Fund | Base Yield | Currency |
|----------|------|-----------------|------------|----------|
| `gbp` | GBP (Sterling) | BlackRock ICS Sterling Liquidity | 4.05% | £ |
| `usd` | USD (US Dollar) | BlackRock ICS US Dollar | 5.10% | $ |
| `gilts` | Gilts (Gov Bonds) | iShares UK Gilts ETF | 4.20% | £ |

**状态更新：** 选择任一选项更新全局状态 `currentAsset`

**UI 样式：**
- 下拉框使用 `rounded-base` 边框
- 选中项显示打勾图标
- 悬停时背景变色

---

### Section 2: Execution Strategy (执行策略)

**UI 组件：** Segmented Control（分段控制器）
**标签：** "2. Select Execution Strategy"

**选项：**

| 策略 | 默认 | Liquidity | Yield Modifier | UI 影响 |
|------|------|-----------|----------------|---------|
| Flexible Access | ✅ 是 | T+1 | 无 | X-Ray 显示 "Risk Profile" |
| Fixed 6-Month | 否 | Locked | +0.50% | X-Ray 显示 "Maturity Date" |

**状态更新：** 更新 `executionStrategy` 状态

**UI 样式：**
- 两个等宽按钮
- 选中项使用 Primary 背景色
- 未选中项使用灰色背景

---

### Section 3: X-Ray Panel (动态透视面板)

**UI 组件：** 卡片容器
**标题：** "DEPLOYMENT X-RAY"

**动态内容规则：**

| 字段 | 数据源 | 规则 |
|------|--------|------|
| **Instrument** | `currentAsset.underlying` | 始终显示，映射自 Asset 选择 |
| **Middle Field** | 条件渲染 | Flexible → Risk Meter (1/7); Fixed → Maturity Date (今天+6月) |
| **Fees** | 静态 | 始终显示 "0.25%" 平台费用 |

**Risk Meter 设计：**
- 7 个条形指示器
- Level 1 激活 (最低风险)
- 使用绿色 → 红色渐变色

**Maturity Date 设计：**
- 显示锁定图标
- 计算: Current Date + 6 Months
- 格式: "Jun 18, 2026"

---

### Section 4: Deposit Input (存款输入)

**UI 组件组合：**
1. 数字输入框 (带货币符号前缀)
2. 快捷金额按钮: +£1k, +£5k, +£10k
3. 滑动条 (范围: £500 - £50,000)

**状态更新：** 更新 `depositAmount` 状态

**实时计算展示：**
- "Yield Projection" 药丸标签
- 公式: `depositAmount × currentYield`
- 示例: "£5,000 → £202.50/year projected"

**UI 样式：**
- 输入框居中大字体显示
- Quick Chips 使用次级按钮样式
- 滑动条使用 Primary 颜色

---

### Section 5: Funding Source (资金来源)

**UI 组件：** 银行连接按钮 (模拟 Open Banking)

**初始状态：**
- 按钮文案: "Link Bank Account"
- 图标: bank 或 account_balance

**点击交互：**
- 打开银行选择 Modal
- Modal 内容: 银行 Logo 列表 (Lloyds, Barclays, HSBC, Santander)
- 选择后: 按钮更新为 "Lloyds Bank Linked ✓"

**状态更新：** 更新 `bankLinked` 和 `linkedBank` 状态

---

### Footer Action (底部固定操作)

**按钮文案：** "Preview Plan"

**启用条件 (AND)：**
- `depositAmount > 0`
- `bankLinked == true`

**禁用状态：**
- 灰色背景
- 不可点击
- 提示文字 (可选): "Complete all fields"

**点击交互：**
- (Phase 3 范围) 打开 Preview Modal

---

## 状态管理

### 全局状态变量

```javascript
// Asset Selection
let currentAsset = {
  id: 'gbp',
  name: 'GBP (Sterling)',
  underlying: 'BlackRock ICS Sterling Liquidity',
  baseYield: 0.0405,
  currency: '£'
};

// Execution Strategy
let executionStrategy = 'flexible'; // 'flexible' | 'fixed'
let currentYield = 0.0405; // baseYield + yieldBoost

// Deposit
let depositAmount = 0;

// Bank
let bankLinked = false;
let linkedBank = null;
```

### 派生计算

```javascript
// effectiveYield = baseYield + (strategy === 'fixed' ? 0.005 : 0)
// projectedEarnings = depositAmount * effectiveYield
// maturityDate = today + 6 months (if strategy === 'fixed')
```

---

## 设计令牌应用 (From design_token.json)

| 属性 | Token 来源 | 值 |
|------|-----------|-----|
| Primary Color | `color.primary.value` | #004B87 |
| Page Background | `color.background.page.value` | #F2F4F8 |
| Font Display | `fontFamily.display.value` | 'Spline Sans', sans-serif |
| Font Body | `fontFamily.body.value` | 'Noto Sans', sans-serif |
| Border Radius | `borderRadius.base.value` | 4px |

### 字体使用规则
- **font-display (Spline Sans):** 
  - 存款金额大数字
  - 收益率数字
  - Section 标题数字 (1., 2., etc.)
- **font-body (Noto Sans):**
  - 所有标签和描述文字
  - 按钮文字
  - X-Ray 面板内容

---

## 交互规范

### 实时更新触发

| 交互 | 触发更新 |
|------|----------|
| 选择 Asset | X-Ray Instrument 字段更新 |
| 切换 Strategy | X-Ray Middle Field 切换 (Risk ↔ Maturity) |
| 输入存款金额 | Yield Projection 实时计算 |
| 连接银行 | Footer 按钮启用状态变化 |

### 导航

| 触发 | 目标 |
|------|------|
| 点击 Back 按钮 | 返回 Home Dashboard |
| 点击 "Preview Plan" | 打开 Preview Modal (Phase 3) |

---

## 特殊说明

1. **渐进式实现：** Phase 2 聚焦于配置页面，Preview Modal 在 Phase 3 实现。"Preview Plan" 按钮点击后可先显示 alert 或跳转占位。

2. **响应式交互：** 使用 `onchange` 而非 `oninput`，避免滑动条拖动时 DOM 被重建。

3. **状态持久化：** 状态变量定义在 screens 数组外部，确保跨屏幕保持。

4. **无底部导航：** Configuration 页面类似 Modal 流程，不显示 Bottom Navigation。

5. **滑动条辅助：** 配合 Quick Chips 提供快捷输入，滑动条作为辅助调整。
