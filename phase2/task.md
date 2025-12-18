# Tasks for Phase 2: Configuration ("Tactical Cockpit")

## 1. 环境准备
- [x] 1.1 验证 `phase1/index.html` 存在并可作为基础
- [x] 1.2 读取 `stitch_simulator.md` 确认架构规则
- [x] 1.3 读取 `design_token.json` 获取设计令牌

## 2. 状态管理
- [x] 2.1 添加 Asset 状态变量和数据模型
  - `currentAsset` 对象 (id, name, underlying, baseYield, currency)
  - 3 个预设 Asset 选项数据

- [x] 2.2 添加 Strategy 状态变量
  - `executionStrategy` ('flexible' | 'fixed')
  - `currentYield` (基础收益 + 策略加成)

- [x] 2.3 添加 Deposit 状态变量
  - `depositAmount` 数值

- [x] 2.4 添加 Bank 状态变量
  - `bankLinked` 布尔值
  - `linkedBank` 银行名称

## 3. UI 生成

### 3.1 页面框架
- [x] 3.1.1 创建 Configuration 屏幕基础结构
  - Top Header (带返回按钮)
  - 可滚动内容区域
  - Sticky Footer

### 3.2 Section 1: Asset Selection
- [x] 3.2.1 实现自定义下拉选择器
  - 标签 "1. Choose Asset Class"
  - 3 个选项 (GBP, USD, Gilts)
  - 选中状态样式

- [x] 3.2.2 实现 Asset 选择交互
  - 点击展开/收起选项列表
  - 选择后更新 `currentAsset` 状态

### 3.3 Section 2: Execution Strategy
- [x] 3.3.1 实现 Segmented Control
  - 标签 "2. Select Execution Strategy"
  - 两个选项按钮 (Flexible Access, Fixed 6-Month)

- [x] 3.3.2 实现策略切换逻辑
  - 更新 `executionStrategy` 状态
  - 重新计算 `currentYield` (Fixed +0.50%)

### 3.4 Section 3: X-Ray Panel
- [x] 3.4.1 实现 X-Ray 卡片容器
  - 标题 "DEPLOYMENT X-RAY"
  - 动态内容区域

- [x] 3.4.2 实现 Instrument 字段
  - 映射显示当前 Asset 的 underlying fund

- [x] 3.4.3 实现条件中间字段
  - Flexible: Risk Meter (7 条视觉指示器, Level 1)
  - Fixed: Maturity Date (今天 + 6 个月 + 锁定图标)

- [x] 3.4.4 实现 Fees 字段
  - 静态显示 "0.25%" 平台费用

### 3.5 Section 4: Deposit Input
- [x] 3.5.1 实现数字输入框
  - 货币符号前缀 (根据 Asset)
  - 居中大字体显示

- [x] 3.5.2 实现 Quick Chips
  - 3 个快捷按钮: +£1k, +£5k, +£10k
  - 点击累加金额

- [x] 3.5.3 实现滑动条
  - 范围: £500 - £50,000
  - 使用 `onchange` 事件

- [x] 3.5.4 实现 Yield Projection 展示
  - 实时计算: depositAmount × currentYield
  - 显示格式: "£X → £Y/year projected"

### 3.6 Section 5: Funding Source
- [x] 3.6.1 实现 "Link Bank" 按钮
  - 初始状态: "Link Bank Account"
  - 已连接状态: "Lloyds Bank Linked ✓"

- [x] 3.6.2 实现银行选择 Modal
  - 银行列表 (Lloyds, Barclays, HSBC, Santander)
  - 选择后关闭 Modal 并更新状态

### 3.7 Footer Action
- [x] 3.7.1 实现 "Preview Plan" 按钮
  - 条件启用: depositAmount > 0 AND bankLinked
  - 禁用状态样式

- [x] 3.7.2 实现按钮点击行为
  - (Phase 3 占位) 显示 alert 或导航占位

## 4. 配置 screens 数组
- [x] 4.1 添加 config 屏幕到 screens 数组
  - 使用 getHtml() 动态生成函数
  - 确保响应状态变化

- [x] 4.2 实现 Home → Config 导航
  - "Create Smart Plan" 按钮点击切换屏幕

- [x] 4.3 实现 Config → Home 返回导航
  - Back 按钮点击返回首页

## 5. 样式验证
- [x] 5.1 验证设计令牌正确应用
  - Primary Color, Page Background
  - Font Display, Font Body
  - Border Radius

- [x] 5.2 验证响应式布局
  - Sticky Footer 始终可见
  - 内容区域正确滚动
  - 各 Section 间距一致

## 6. 功能验证
- [x] 6.1 验证 Asset Selection 交互
  - 下拉展开/收起正常
  - X-Ray Instrument 实时更新

- [x] 6.2 验证 Strategy Toggle 交互
  - Segmented Control 切换正常
  - X-Ray 条件字段切换正常
  - Yield 计算包含策略加成

- [x] 6.3 验证 Deposit Input 交互
  - 数字输入正常
  - Quick Chips 累加正常
  - 滑动条同步更新
  - Yield Projection 实时计算

- [x] 6.4 验证 Bank Modal 交互
  - Modal 打开/关闭正常
  - 选择银行后状态更新
  - Footer 按钮启用状态变化

## 完成标准
- [x] 所有任务标记为完成
- [x] Configuration 屏幕正常显示
- [x] 5 个 Section 全部实现且交互正确
- [x] 状态变化实时反映到 UI
- [x] Home ↔ Config 导航正常
