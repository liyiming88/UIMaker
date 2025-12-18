# UI Design: Phase 3 - Preview & Funding (Confirmation Modal)

## 目标概述
创建一个 "Receipt" 风格的确认模态框，以 Modal Bottom Sheet 形式覆盖在 Configuration 页面上，展示用户选择的所有配置摘要，并提供最终确认执行的入口。

## 屏幕列表
| 屏幕 ID | 屏幕名称 | 描述 |
|---------|---------|------|
| preview | Preview Confirmation | 确认模态框 - 以 Bottom Sheet 形式展示配置摘要 |

## 组件清单

### 屏幕: preview (Modal Bottom Sheet)

**Container:**
- 位置：`absolute inset-0` 覆盖整个设备框架
- 背景：半透明黑色遮罩 `bg-black/60`
- 内容对齐：底部对齐 (`items-end`)
- 遵循 Containment Protocol：Modal 必须在 screens 数组的 html 字符串内

**Modal Sheet:**
- 圆角顶部 `rounded-t-3xl`
- 白色背景
- 动画：从底部滑入

**Receipt Card:**
- 样式：白色卡片，细边框
- 顶部：标题 "Deployment Summary" + 图标
- 内容区域：虚线分隔的配置项列表
  
**配置项列表（Data Mapping from Phase 2 State）:**
1. **Asset** - 显示 `currentAsset.name` (e.g., "GBP Sterling")
2. **Strategy** - 显示 `executionStrategy` (e.g., "Flexible Access" 或 "Fixed 6-Month")
3. **Source** - 显示 `linkedBank` (e.g., "Lloyds Bank")
4. **Yield** - 显示 `getEffectiveYield()` (e.g., "4.05% APY")
5. **Total Deposit** - 显示 `currentAsset.currency + depositAmount` (e.g., "£10,000")

**分隔符样式:**
- 使用虚线 `border-dashed border-slate-200`
- 每个配置项之间用虚线分隔，形成 Receipt 效果

**Primary Action:**
- 按钮文案: "Confirm & Create"
- 样式: Primary 背景色，全宽
- 图标: `check_circle` 或 `rocket_launch`

**Secondary Action:**
- 按钮文案: "Back to Edit"
- 样式: Ghost/Text 样式
- 点击：关闭模态框返回 Configuration

**Loading State:**
- 触发条件：点击 "Confirm & Create"
- 持续时间：2 秒
- UI：按钮显示 Spinner + "Creating Plan..."
- 禁用状态：按钮不可点击

**Success State (Behind the Scenes):**
- 设置 `hasSmartCashPlan = true`
- 更新 `user.totalBalance`（可选）
- 导航到 Home Dashboard（Phase 5 展示 Active Performance Card）

## 设计令牌应用
- **Primary Color:** `#004B87` (from design_token.json)
- **Font Display:** `'Spline Sans', sans-serif` (for headings, amounts)
- **Font Body:** `'Noto Sans', sans-serif` (for labels, descriptions)
- **Border Radius:** `4px` (for buttons, cards) / `rounded-t-3xl` for modal top
- **Page Background:** `#F2F4F8`

## 交互流程

```
[Configuration Page (Phase 2)]
         |
         | User clicks "Preview Plan" button
         v
[Preview Modal (Phase 3)]
    - Show Receipt summary
    - Display all configuration from Phase 2 state
         |
         ├── User clicks "Back to Edit" --> Close modal, stay on Config
         |
         └── User clicks "Confirm & Create"
                |
                v
         [Loading State - 2 seconds]
                |
                v
         [State Update]
            - hasSmartCashPlan = true
            - Update balance if needed
                |
                v
         [Navigate to Home Dashboard]
            - Show Active Performance Card
```

## 特殊说明

### Containment Protocol
- **重要:** Modal 必须作为 Configuration 屏幕 HTML 的一部分存在
- 使用 `position: absolute` 而非 `position: fixed`
- Modal 的显示/隐藏通过全局状态变量 `previewModalOpen` 控制

### State Variables 新增
```javascript
let previewModalOpen = false;  // 控制 Preview Modal 显示
let isCreatingPlan = false;    // 控制加载状态
```

### Actions 新增
```javascript
function openPreviewModal() { previewModalOpen = true; render(); }
function closePreviewModal() { previewModalOpen = false; render(); }
function confirmAndCreate() {
    isCreatingPlan = true;
    render();
    setTimeout(() => {
        hasSmartCashPlan = true;
        previewModalOpen = false;
        isCreatingPlan = false;
        navigateTo(0); // Navigate back to Home
    }, 2000);
}
```

### Receipt 视觉参考
```
┌────────────────────────────────────┐
│  📋 Deployment Summary             │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│  Asset           GBP Sterling      │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│  Strategy        Flexible Access   │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│  Source          Lloyds Bank       │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│  Est. Yield      4.05% APY         │
╞════════════════════════════════════╡
│  TOTAL           £10,000           │
└────────────────────────────────────┘

       [ Confirm & Create 🚀 ]
       
          Back to Edit
```
