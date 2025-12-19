# UI Design: Nexus Smart Cash - Phase 1 (Discovery & Entry)

## Goal Overview
Create a Home Dashboard injection point for the Nexus Smart Cash feature. The UI conditionally displays either a `CashOpportunitiesCard` (for new users without a plan) or an `ActivePerformanceCard` (for users with an active plan), controlled by a `hasSmartCashPlan` boolean flag. The card must be positioned as the first item in the scrollable list, above existing legacy cards.

## Screen List
| Screen ID | Screen Name | Description |
|-----------|-------------|-------------|
| home-new-user | Home (New User) | Home dashboard showing CashOpportunitiesCard when `hasSmartCashPlan == false` |
| home-active-plan | Home (Active Plan) | Home dashboard showing ActivePerformanceCard when `hasSmartCashPlan == true` |

## Component Manifest

### Screen: home-new-user
- **Top Header Area:** 
  - Greeting text "Welcome back, Stuart" (font-size slightly larger than body text, positioned top-left)
- **CashOpportunitiesCard (First Item in Scrollable List):**
  - **Header Section:**
    - Title: "Cash Opportunities"
    - Badge: "New" (small, subtle badge next to title)
  - **Visual Comparison:**
    - Horizontal bar chart showing yield comparison:
      - Bar 1 (Gray): "Current" yield at 2.48%
      - Bar 2 (Green Gradient): "SmartCash" yield at ~4.05%
    - Each bar should display label, visual bar, and percentage value
  - **Action Button:**
    - Full-width primary button labeled "Create Smart Plan"
    - Triggers navigation to Configuration Page (Phase 2 - not implemented in this phase)
- **Legacy Cards (Static Placeholders):**
  - "FIL UK Pension Plan" card
  - "Stocks & Shares ISA" card
  - Note: These are existing components, rendered as simple placeholders
- **Bottom Navigation:**
  - Standard 4-icon bottom nav (Home, Explore, Activity, Profile)
  - Home icon should be in active state

### Screen: home-active-plan
- **Top Header Area:**
  - Same greeting: "Welcome back, Stuart"
- **ActivePerformanceCard (First Item in Scrollable List):**
  - Placeholder card with title "Smart Cash Performance"
  - Simple text: "Your plan is active"
  - Note: Full implementation deferred to Phase 5
- **Legacy Cards (Static Placeholders):**
  - Same as home-new-user
- **Bottom Navigation:**
  - Same as home-new-user

## Design Token Application
- **Primary Color:** `#004B87` (from `design_token.json` → `color.primary.value`)
  - Used for: Primary button background, active navigation icons
- **Page Background:** `#F2F4F8` (from `design_token.json` → `color.background.page.value`)
  - Used for: Screen background
- **Font Display:** `'Spline Sans', sans-serif` (from `design_token.json` → `fontFamily.display.value`)
  - Used for: Greeting text, card titles, large numbers (percentages)
- **Font Body:** `'Noto Sans', sans-serif` (from `design_token.json` → `fontFamily.body.value`)
  - Used for: Body text, labels, button text, descriptions
- **Border Radius:** `4px` (from `design_token.json` → `borderRadius.base.value`)
  - Used for: Cards, buttons, bars

## Special Notes

### Conditional Display Logic
- **Mock User State:** Create a global state object with `hasSmartCashPlan` boolean flag
- **Toggle Mechanism:** Include a simulation toggle button in the viewer to switch between the two states
- **Rendering Logic:**
  ```
  if (user.hasSmartCashPlan == false) {
    render CashOpportunitiesCard
  } else {
    render ActivePerformanceCard
  }
  ```

### Bar Chart Implementation (CRITICAL)
- **Orientation:** Use **horizontal bars** (as per `stitch_simulator.md` Section 1.3)
- **Layout Pattern:**
  - Each bar row: `flex items-center gap-2`
  - Structure: `[Label] [Bar Container] [Value]`
  - Bar container: `flex-1 h-8 bg-gray-200 rounded`
  - Inner bar: `h-full rounded` with `width: X%` inline style
- **Percentage Calculation:**
  - Current bar: `width: 61%` (calculated as `2.48 / 4.05 * 100%`)
  - SmartCash bar: `width: 100%` (reference value)
- **Colors:**
  - Current bar: Gray (`bg-gray-400`)
  - SmartCash bar: Green gradient (`bg-gradient-to-r from-green-500 to-green-600`)

### Placement Rules
- **Strict Ordering:** CashOpportunitiesCard/ActivePerformanceCard MUST be the first card in the scrollable content area
- **Legacy Cards:** Do NOT regenerate code for Pension/ISA cards; use simple placeholder divs with titles only
- **Scroll Container:** Use `overflow-y-auto` with appropriate padding-bottom for bottom navigation clearance

### Interaction Notes
- **Button Click:** "Create Smart Plan" button should have visual hover/active states but no functional navigation (Phase 2 not implemented)
- **State Toggle:** Include a debug toggle in the viewer sidebar to switch `hasSmartCashPlan` value for demonstration purposes

### Containment Protocol Compliance
- **Screen Root:** `class="relative w-full h-full overflow-hidden"`
- **Scrollable Area:** `class="absolute inset-0 overflow-y-auto pb-16"`
- **Bottom Nav:** `class="absolute bottom-0 left-0 right-0 h-16 bg-white"`
- **NO `position: fixed`** - All positioning must use `absolute` within the screen container
