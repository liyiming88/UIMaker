# Nexus Smart Cash: Implementation Tasks (Phases 1-3)

## Environment Preparation

- [x] **ENV-01**: Verify `stitch_simulator.md` exists and review architectural rules
- [x] **ENV-02**: Verify `Layout_protocol.md` exists and review institutional standards
- [x] **ENV-03**: Parse `design_token.json` and configure Tailwind extensions
- [x] **ENV-04**: Verify `template.html` exists (optional: use as generation base)

---

## Phase 1: Discovery & Entry (Home Dashboard)

### Screen: Home (New User)

- [x] **P1-01**: Create base screen structure with `relative w-full h-full overflow-hidden`
- [x] **P1-02**: Implement `BrandHeader` with `brand-header-bg` (#002B4D) and `pt-8` padding
- [x] **P1-03**: Add greeting text "Welcome back, Stuart" using `text-sm font-body text-white`
- [x] **P1-04**: Implement Total Portfolio Value display with `typography.hero-amount` (32px, semibold)
- [x] **P1-05**: Add portfolio meta text "+2.35% this month" with `text-xs` secondary styling
- [x] **P1-06**: Create `CashOpportunitiesCard` container with proper card styling (border, shadow, radius)
- [x] **P1-07**: Add card header with "Cash Opportunities" title and "New" badge (green pill)
- [x] **P1-08**: Implement horizontal comparison bar chart with:
  - [x] Current bar (gray) showing 2.48%
  - [x] SmartCash bar (green gradient) showing ~4.05%
- [x] **P1-09**: Apply `barGrow` animation (0.8s ease-out) to chart bars
- [x] **P1-10**: Add "Create Smart Plan" CTA button (full-width, primary color)
- [x] **P1-11**: Create static `PensionCard` placeholder ("FIL UK Pension Plan" with icon)
- [x] **P1-12**: Create static `ISACard` placeholder ("Stocks & Shares ISA" with icon)
- [x] **P1-13**: Implement bottom navigation bar using `absolute bottom-0` (NOT fixed)
- [x] **P1-14**: Apply proper scroll container with `pb-16` padding for nav clearance

### Screen: Home (Active Plan)

- [x] **P1-15**: Create `ActivePerformanceCard` component for returning users
- [x] **P1-16**: Display current plan performance metrics and active yield
- [x] **P1-17**: Add "View Details" secondary action button
- [x] **P1-18**: Implement conditional rendering logic based on `hasSmartCashPlan` state

---

## Phase 2: Configuration (Tactical Cockpit)

### Screen: Configuration

#### Base Layout
- [x] **P2-01**: Create scrollable form container with sticky footer
- [x] **P2-02**: Add header with back navigation and title "Configure Your Plan"

#### Section 1: Asset Selection
- [x] **P2-03**: Create section label "1. Choose Asset Class"
- [x] **P2-04**: Implement custom dropdown/selector component
- [x] **P2-05**: Add GBP option (BlackRock ICS Sterling, 4.05%, £)
- [x] **P2-06**: Add USD option (BlackRock ICS US Dollar, 5.10%, $)
- [x] **P2-07**: Add Gilts option (iShares UK Gilts ETF, 4.20%, £)
- [x] **P2-08**: Connect dropdown to `currentAsset` state

#### Section 2: Execution Strategy
- [x] **P2-09**: Create section label "2. Select Execution Strategy"
- [x] **P2-10**: Implement segmented control component
- [x] **P2-11**: Add "Flexible Access" option (default, T+1 liquidity)
- [x] **P2-12**: Add "Fixed 6-Month" option (+0.50% yield boost)
- [x] **P2-13**: Connect toggle to `strategy` state

#### Section 3: X-Ray Panel
- [x] **P2-14**: Create "DEPLOYMENT X-RAY" card container
- [x] **P2-15**: Implement Instrument Field (dynamic fund name based on asset)
- [x] **P2-16**: Implement conditional middle field:
  - [x] Risk Meter (bars, level 1/7) when strategy = 'flexible'
  - [x] Maturity Date with Lock Icon when strategy = 'fixed'
- [x] **P2-17**: Display static Fees field (0.25%)
- [x] **P2-18**: Ensure panel updates reactively on state changes

#### Section 4: Deposit Input
- [x] **P2-19**: Create numeric input with currency symbol prefix (dynamic)
- [x] **P2-20**: Implement Quick Chips (+£1k, +£5k) with tap handlers
- [x] **P2-21**: Add amount slider (range input)
- [x] **P2-22**: Connect all inputs to `depositAmount` state
- [x] **P2-23**: Implement real-time Yield Projection pill (`depositAmount × currentYield`)
- [x] **P2-24**: Apply number formatting with `toLocaleString()`

#### Section 5: Funding Source
- [x] **P2-25**: Create "Link Bank" button
- [x] **P2-26**: Implement bank selection modal with bank logos (Lloyds, Barclays, etc.)
- [x] **P2-27**: Handle bank selection and update `bankLinked` / `linkedBankName` state
- [x] **P2-28**: Update button state to "Linked [Bank Name]" with checkmark icon

#### Footer
- [x] **P2-29**: Create sticky footer with "Preview Plan" button
- [x] **P2-30**: Implement button enablement logic: disabled until `depositAmount > 0 && bankLinked == true`
- [x] **P2-31**: Ensure footer uses `absolute bottom-0` positioning (NOT fixed)

---

## Phase 3: Preview & Funding (Confirmation Modal)

### Screen: Preview Modal

#### Modal Container
- [x] **P3-01**: Create bottom sheet modal container (slides up from bottom)
- [x] **P3-02**: Add semi-transparent dark backdrop
- [x] **P3-03**: Implement drag handle pill at top
- [x] **P3-04**: Ensure modal is positioned within screen HTML (NOT using `position: fixed`)

#### Receipt Card
- [x] **P3-05**: Create receipt-style card with white background
- [x] **P3-06**: Add dashed dividers between summary sections
- [x] **P3-07**: Display Asset row (read from `currentAsset` state)
- [x] **P3-08**: Display Strategy row (read from `strategy` state)
- [x] **P3-09**: Display Source row (read from `linkedBankName` state)
- [x] **P3-10**: Display Total row with formatted amount (using `toLocaleString()`)

#### Actions
- [x] **P3-11**: Create "Confirm & Create" primary button
- [x] **P3-12**: Implement 2-second loading state with spinner animation
- [x] **P3-13**: On success: Update `hasSmartCashPlan = true`
- [x] **P3-14**: On success: Update `user.totalBalance` with deposit amount
- [x] **P3-15**: On success: Navigate to Home (Active Plan) screen

---

## Navigation & State Management

- [x] **NAV-01**: Implement navigation function to switch between screens
- [x] **NAV-02**: Wire "Create Smart Plan" → Configuration screen
- [x] **NAV-03**: Wire "Preview Plan" → Preview Modal overlay
- [x] **NAV-04**: Wire "Confirm & Create" success → Home (Active Plan) screen
- [x] **NAV-05**: Implement scroll position preservation on state-triggered re-renders

---

## Layout Protocol Verification

- [x] **LP-01**: Verify Home screen header uses `brand-header-bg` (#002B4D) - Layout Protocol §1
- [x] **LP-02**: Verify Total Portfolio Value uses `typography.hero-amount` - Layout Protocol §2
- [x] **LP-03**: Verify icons use Material Symbols with circular containers - Layout Protocol §3
- [x] **LP-04**: Verify cards have subtle borders and soft shadows - Layout Protocol §4
- [x] **LP-05**: Verify typography follows size hierarchy - Layout Protocol §5
- [x] **LP-06**: Verify no use of `position: fixed` inside screen HTML
- [x] **LP-07**: Verify all sticky elements use `position: absolute` pattern

---

## Final Verification

- [x] **FV-01**: Test conditional rendering: `hasSmartCashPlan = false` shows CashOpportunitiesCard
- [x] **FV-02**: Test conditional rendering: `hasSmartCashPlan = true` shows ActivePerformanceCard
- [x] **FV-03**: Test asset selection updates X-Ray panel correctly
- [x] **FV-04**: Test strategy toggle updates X-Ray panel (Risk Meter ↔ Maturity Date)
- [x] **FV-05**: Test deposit input, chips, and slider sync correctly
- [x] **FV-06**: Test yield projection calculates correctly
- [x] **FV-07**: Test bank linking flow and button state update
- [x] **FV-08**: Test "Preview Plan" button enablement logic
- [x] **FV-09**: Test preview modal displays correct summary data
- [x] **FV-10**: Test loading state and navigation after confirmation
- [x] **FV-11**: Verify all monetary amounts use proper number formatting
- [x] **FV-12**: Verify horizontal bar chart uses `barGrow` animation
- [x] **FV-13**: Test complete user flow from Home → Configuration → Preview → Confirmation → Home (Active)

---

## Task Summary

| Phase | Tasks | Status |
|-------|-------|--------|
| Environment | 4 tasks | ✅ Complete |
| Phase 1: Home | 18 tasks | ✅ Complete |
| Phase 2: Configuration | 31 tasks | ✅ Complete |
| Phase 3: Preview | 15 tasks | ✅ Complete |
| Navigation | 5 tasks | ✅ Complete |
| Layout Protocol | 7 tasks | ✅ Complete |
| Final Verification | 13 tasks | ✅ Complete |
| **Total** | **93 tasks** | ✅ **All Complete** |
