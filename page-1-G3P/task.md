# Tasks for Nexus Smart Cash - Phase 1

## 1. Environment Preparation
- [x] 1.1 Verify stitch_simulator.md exists and is readable
- [x] 1.2 Verify design_token.json exists and is readable

## 2. UI Generation
- [x] 2.1 Create index.html with the Standard Tool Shell (Sidebar + Device Frame)
- [x] 2.2 Configure Tailwind CSS and Fonts in `<head>` using `design_token.json`
- [x] 2.3 Implement `CashOpportunitiesCard` component (Condition A)
  - Layout: Title, Badge, Comparison Chart, Button
  - Interaction: Button click placeholder
- [x] 2.4 Implement `ActivePerformanceCard` component (Condition B - Placeholder view)
- [x] 2.5 Generate `home` screen
  - Header: "Welcome back, Stuart"
  - Content: Injected Card (Logic for A/B) + Static Placeholder Cards (Pension, ISA)
  - Logic: Toggle display based on `user.hasSmartCashPlan`
- [x] 2.6 Configure `screens` array in `index.html`

## 3. Verification
- [x] 3.1 Verify "Cash Opportunities" card is visually accurate (Horizontal Bars)
- [x] 3.2 Verify placement (First item in list)
- [x] 3.3 Test State Toggle: Ensure switching `hasSmartCashPlan` correctly swaps cards
- [x] 3.4 Check that SVG Export works (Container Protocol check)
