# Tasks for Nexus Smart Cash - Phase 1

## 1. Environment Preparation
- [x] 1.1 Verify `stitch_simulator.md` exists in project root
- [x] 1.2 Verify `design_token.json` exists in project root
- [x] 1.3 Check if `template.html` exists (can be used as generation base)

## 2. UI Generation

### 2.1 Base Framework Setup
- [x] 2.1.1 Create `index.html` base framework (if not exists)
  - Include HTML structure with `<head>` and `<body>`
  - Configure Tailwind CSS via CDN with design token extensions
  - Import Google Fonts: Spline Sans (weights: 300, 400, 500, 600, 700) and Noto Sans (weights: 400, 500, 600, 700)
  - Import Material Symbols Outlined icons
  - Create Sidebar (left) and Main Canvas (right) layout
  - Add device frame container (iPhone-shaped, border-radius: 40px, border: 12px solid #111)
  - Implement screen rendering logic and "View Source" feature

### 2.2 Mock User State Setup
- [x] 2.2.1 Create global state object with `hasSmartCashPlan` boolean flag (default: `false`)
- [x] 2.2.2 Add state toggle button in viewer sidebar to switch between new user and active plan states
- [x] 2.2.3 Implement state change handler that re-renders the appropriate screen

### 2.3 Generate Home Screen (New User View)
- [x] 2.3.1 Create screen object with `id: 'home-new-user'`
- [x] 2.3.2 Implement screen root container with Containment Protocol:
  - Root: `class="relative w-full h-full overflow-hidden"`
  - Scrollable area: `class="absolute inset-0 overflow-y-auto pb-16"`
- [x] 2.3.3 Add top header area with greeting "Welcome back, Stuart"
  - Use `font-display` (Spline Sans)
  - Font size slightly larger than body text
  - Position in top-left region with appropriate padding
- [x] 2.3.4 Create `CashOpportunitiesCard` component:
  - **Header Section:**
    - Title "Cash Opportunities" with `font-display`
    - "New" badge (small, subtle styling)
  - **Horizontal Bar Chart:**
    - Bar 1: Label "Current", gray bar at 61% width, value "2.48%"
    - Bar 2: Label "SmartCash", green gradient bar at 100% width, value "~4.05%"
    - Use `flex items-center gap-2` layout pattern
    - Apply `borderRadius.base` (4px) to bars
  - **Primary Button:**
    - Full-width button labeled "Create Smart Plan"
    - Background: `color.primary` (#004B87)
    - Text: white, `font-body` (Noto Sans)
    - Border radius: 4px
    - Include hover/active states
- [x] 2.3.5 Add legacy card placeholders:
  - "FIL UK Pension Plan" card (simple placeholder)
  - "Stocks & Shares ISA" card (simple placeholder)
  - Use white background, 4px border radius, appropriate padding
- [x] 2.3.6 Add bottom navigation bar:
  - Position: `class="absolute bottom-0 left-0 right-0 h-16 bg-white"`
  - 4 icons: Home (active), Explore, Activity, Profile
  - Use Material Symbols icons
  - Home icon in primary color, others in gray

### 2.4 Generate Home Screen (Active Plan View)
- [x] 2.4.1 Create screen object with `id: 'home-active-plan'`
- [x] 2.4.2 Implement same screen root container structure as 2.3.2
- [x] 2.4.3 Add same top header area with greeting (same as 2.3.3)
- [x] 2.4.4 Create `ActivePerformanceCard` placeholder:
  - Title "Smart Cash Performance" with `font-display`
  - Simple text "Your plan is active"
  - Note: Full implementation deferred to Phase 5
  - Use white background, 4px border radius, appropriate padding
- [x] 2.4.5 Add same legacy card placeholders as 2.3.5
- [x] 2.4.6 Add same bottom navigation bar as 2.3.6

### 2.5 Configure Screens Array and Conditional Rendering
- [x] 2.5.1 Create `const screens = []` array with both screen objects
- [x] 2.5.2 Implement conditional rendering logic in main render function:
  ```javascript
  function renderHomeScreen() {
    if (userState.hasSmartCashPlan) {
      return screens.find(s => s.id === 'home-active-plan').html;
    } else {
      return screens.find(s => s.id === 'home-new-user').html;
    }
  }
  ```
- [x] 2.5.3 Wire up state toggle button to trigger re-render

## 3. Verification

### 3.1 Visual Checks
- [x] 3.1.1 Verify both screens display correctly in device frame
- [x] 3.1.2 Confirm CashOpportunitiesCard appears as first item in scrollable list (new user view)
- [x] 3.1.3 Confirm ActivePerformanceCard appears as first item in scrollable list (active plan view)
- [x] 3.1.4 Verify legacy cards appear below feature card in both views
- [x] 3.1.5 Check bottom navigation stays within device frame (no overflow)

### 3.2 Design Token Application
- [x] 3.2.1 Verify primary color (#004B87) is used for button and active nav icon
- [x] 3.2.2 Verify page background (#F2F4F8) is applied
- [x] 3.2.3 Verify Spline Sans is used for greeting, titles, and percentages
- [x] 3.2.4 Verify Noto Sans is used for body text and labels
- [x] 3.2.5 Verify 4px border radius is applied to cards, buttons, and bars

### 3.3 Bar Chart Validation
- [x] 3.3.1 Confirm horizontal bar orientation is used
- [x] 3.3.2 Verify Current bar width is ~61% relative to SmartCash bar
- [x] 3.3.3 Verify SmartCash bar width is 100% (full width of container)
- [x] 3.3.4 Check bar colors: gray for Current, green gradient for SmartCash
- [x] 3.3.5 Confirm percentage values (2.48%, ~4.05%) are displayed correctly

### 3.4 Interaction Testing
- [x] 3.4.1 Test state toggle button switches between new user and active plan views
- [x] 3.4.2 Verify "Create Smart Plan" button has visible hover/active states
- [x] 3.4.3 Confirm scrolling works smoothly in both views
- [x] 3.4.4 Check that bottom navigation remains fixed at bottom during scroll

### 3.5 Containment Protocol Compliance
- [x] 3.5.1 Verify NO `position: fixed` is used in screen HTML
- [x] 3.5.2 Confirm all app UI is contained within `screens` array HTML strings
- [x] 3.5.3 Verify bottom navigation uses `position: absolute` within screen container
- [x] 3.5.4 Check that all UI elements stay within device frame boundaries

## 4. Final Deliverable
- [x] 4.1 Confirm `page-1/index.html` is generated and functional
- [x] 4.2 Verify all 23 tasks above are marked as complete `[x]`
- [x] 4.3 Test in browser to ensure smooth user experience
