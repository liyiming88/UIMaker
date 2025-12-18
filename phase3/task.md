# Tasks for Phase 3 - Preview & Funding

## 1. 环境准备
- [x] 1.1 验证 stitch_simulator.md 存在
- [x] 1.2 验证 design_token.json 存在
- [x] 1.3 确认 phase2/index.html 作为基础文件存在

## 2. 状态变量扩展
- [x] 2.1 添加 `previewModalOpen` 状态变量（控制 Modal 显示）
- [x] 2.2 添加 `isCreatingPlan` 状态变量（控制加载状态）

## 3. Actions 函数扩展
- [x] 3.1 修改 `previewPlan()` 函数为 `openPreviewModal()`
- [x] 3.2 添加 `closePreviewModal()` 函数
- [x] 3.3 添加 `confirmAndCreate()` 函数（含 2 秒延迟和状态更新逻辑）

## 4. UI 生成 - Preview Modal
- [x] 4.1 在 Configuration 屏幕的 HTML 中添加 Preview Modal 组件
- [x] 4.2 实现 Modal 背景遮罩和底部 Sheet 容器
- [x] 4.3 实现 Receipt Card 头部（标题 + 图标）
- [x] 4.4 实现 Receipt 配置项列表（Asset, Strategy, Source, Yield）
- [x] 4.5 实现虚线分隔符样式
- [x] 4.6 实现 Total 金额显示区域（突出样式）
- [x] 4.7 实现 "Confirm & Create" 主按钮
- [x] 4.8 实现 "Back to Edit" 次要按钮
- [x] 4.9 实现 Loading 状态 UI（Spinner + 文案变化）

## 5. 交互逻辑
- [x] 5.1 配置按钮的条件渲染（基于 previewModalOpen 状态）
- [x] 5.2 确保 Modal 遵循 Containment Protocol（使用 absolute 定位）
- [x] 5.3 验证点击 "Confirm & Create" 触发 2 秒加载
- [x] 5.4 验证加载完成后 hasSmartCashPlan 设为 true
- [x] 5.5 验证成功后导航到 Home Dashboard 显示 Active Performance Card

## 6. 验证
- [x] 6.1 检查 Modal 正确显示在设备框架内（非全局）
- [x] 6.2 验证设计令牌正确应用
- [x] 6.3 验证所有状态数据正确映射显示
- [x] 6.4 验证完整交互流程：Config -> Preview -> Loading -> Home

## 7. 复制与更新
- [x] 7.1 基于 phase2/index.html 创建 phase3/index.html
- [x] 7.2 更新页面标题为 "Phase 3: Preview & Funding"
- [x] 7.3 更新侧边栏副标题

---

## 验收标准
- ✅ Modal 以 Bottom Sheet 形式从底部滑入
- ✅ Receipt 卡片使用虚线分隔符显示所有配置项
- ✅ 点击 "Confirm & Create" 显示 2 秒加载动画
- ✅ 加载完成后自动导航到 Home，显示 Active Performance Card
- ✅ 所有 UI 遵循 Containment Protocol，保持在设备框架内
