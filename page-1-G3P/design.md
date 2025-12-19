# UI Design: Nexus Smart Cash - Phase 1 (Discovery & Entry)

## Goal Overview
Inject a new "Cash Opportunities" entry point into the existing Home Dashboard. This card will be conditionally displayed based on the user's plan status (`hasSmartCashPlan`) and prominently features a yield comparison to drive conversion.

## Screen List
| Screen ID | Screen Name | Description |
|-----------|-------------|-------------|
| home | Home Dashboard | Main dashboard showing the new entry point card injected above existing holdings. |

## Component Manifest
### Screen: home
- **Header:**
  - Greeting: "Welcome back, Stuart" (Large font)
- **Content (Scrollable):**
  - **Component 1: Entry Point (Conditional)**
    - **Condition A (No Plan):** `CashOpportunitiesCard`
      - Header: "Cash Opportunities" + "New" Badge
      - Visual: Horizontal Bar Chart
        - Bar 1: "Current" (Gray, 2.48%)
        - Bar 2: "SmartCash" (Green Gradient, ~4.05%)
      - Action: "Create Smart Plan" (Primary Button) -> Navigates to Config (Phase 2, implementation placeholder logic)
    - **Condition B (Plan Active):** `ActivePerformanceCard` (Placeholder for Phase 5)
  - **Component 2: Existing Assets (Static Placeholders)**
    - "FIL UK Pension Plan" card
    - "Stocks & Shares ISA" card
- **Bottom Nav:** Yes (Standard App Nav)

## Design Token Application
- **Primary Color:** `color.primary.value` (#004B87) - Used for the "Create Smart Plan" button.
- **Font Display:** `fontFamily.display.value` ('Spline Sans') - Used for the "Welcome back" greeting and Card Titles.
- **Font Body:** `fontFamily.body.value` ('Noto Sans') - Used for labels and body text.
- **Border Radius:** `borderRadius.base.value` (4px) - Applied to cards and buttons.
- **Background:** `color.background.page.value` (#F2F4F8) - Main screen background.

## Special Notes
- **Mock State:** Use `const user = { hasSmartCashPlan: false/true }` to control the view. Provide a visible toggle in the tool or just a code variable to switch states during review.
- **Layout:** The "Cash Opportunities" card must be the **first** item in the scroll list.
- **Chart:** Use standard HTML/CSS standard horizontal bars (width %) for the yield comparison. Avoid chart libraries.
- **Containment:** Ensure all scrollable content is absolutely positioned within the screen container per `stitch_simulator.md` rules.
