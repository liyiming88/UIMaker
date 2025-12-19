# Nexus Smart Cash: UI Design Proposal (Phases 1-3)

## 1. Goal Overview

Create a comprehensive, multi-phase fintech UI prototype for the **Nexus Smart Cash** feature. This prototype covers the complete user journey from discovery to plan creation:

- **Phase 1 (Discovery):** Home Dashboard injection with conditional entry points
- **Phase 2 (Configuration):** Dynamic "Tactical Cockpit" form for investment strategy
- **Phase 3 (Preview & Funding):** Confirmation modal with receipt-style summary

The design prioritizes an **institutional, professional aesthetic** with clear data hierarchy, refined typography, and dynamic interactivity.

---

## 2. Screen List

| Screen ID | Name | Description |
|-----------|------|-------------|
| `home-new-user` | Home Dashboard (New User) | Shows `CashOpportunitiesCard` when `hasSmartCashPlan = false` |
| `home-active-plan` | Home Dashboard (Active Plan) | Shows `ActivePerformanceCard` when `hasSmartCashPlan = true` (Phase 5 placeholder) |
| `configuration` | Configuration (Tactical Cockpit) | Multi-section form for investment strategy configuration |
| `preview-modal` | Preview & Funding Modal | Receipt-style confirmation bottom sheet overlaid on configuration |

---

## 3. Component Manifest

### 3.1 Phase 1: Discovery & Entry Components

#### Header Components
| Component | Props/Content | Design Token Reference |
|-----------|--------------|------------------------|
| `BrandHeader` | Background: `brand-header-bg` (#002B4D), Top padding: `pt-8` | Per Layout Protocol §1 |
| `Greeting` | "Welcome back, Stuart" | `text-sm`, `font-body`, white text |
| `TotalPortfolioValue` | Dynamic total (e.g., "£51,089.41") | `typography.hero-amount` (32px, semibold) |
| `PortfolioMeta` | "+2.35% this month" | `text-xs`, secondary white text |

#### CashOpportunitiesCard (Condition A: New User)
| Element | Specification |
|---------|---------------|
| Header Row | Title: "Cash Opportunities" + "New" badge (green, rounded pill) |
| Icon | Material Symbol: `trending_up` in circular primary/10 background |
| Comparison Chart | Horizontal bar chart with animation (`barGrow`) |
| Bar 1 (Current) | Gray bar, label "Current", value "2.48%" |
| Bar 2 (SmartCash) | Green gradient bar, label "SmartCash", value "~4.05%" |
| CTA Button | "Create Smart Plan", full-width, primary color |

#### Static Placeholder Cards (Existing UI)
| Card | Content |
|------|---------|
| `PensionCard` | "FIL UK Pension Plan", icon: pension pictogram, balance display |
| `ISACard` | "Stocks & Shares ISA", icon: graph pictogram, balance display |

#### ActivePerformanceCard (Condition B: Active Plan)
| Element | Specification |
|---------|---------------|
| Status | Shows current plan performance metrics |
| Yield Display | Active yield rate with earnings |
| Action | "View Details" secondary button |

---

### 3.2 Phase 2: Configuration Components

#### Section 1: Asset Selection
| Component | Specification |
|-----------|---------------|
| `AssetDropdown` | Custom dropdown labeled "1. Choose Asset Class" |
| Option: GBP | Underlying: "BlackRock ICS Sterling Liquidity", Base Yield: 4.05%, Symbol: £ |
| Option: USD | Underlying: "BlackRock ICS US Dollar", Base Yield: 5.10%, Symbol: $ |
| Option: Gilts | Underlying: "iShares UK Gilts ETF", Base Yield: 4.20%, Symbol: £ |

#### Section 2: Execution Strategy
| Component | Specification |
|-----------|---------------|
| `StrategyToggle` | Segmented control labeled "2. Select Execution Strategy" |
| Flexible Access | Default, Liquidity: "T+1", Shows Risk Profile in X-Ray |
| Fixed 6-Month | Liquidity: "Locked", +0.50% yield boost, Shows Maturity Date in X-Ray |

#### Section 3: X-Ray Panel (Dynamic)
| Component | Specification |
|-----------|---------------|
| `XRayPanel` | Contained card labeled "DEPLOYMENT X-RAY" |
| Instrument Field | Dynamic: Fund name based on asset selection |
| Middle Field | Conditional: Risk Meter (Flexible) OR Maturity Date with Lock Icon (Fixed) |
| Fees Field | Static: "0.25%" |

#### Section 4: Deposit Input
| Component | Specification |
|-----------|---------------|
| `AmountInput` | Numeric input with currency symbol prefix |
| `QuickChips` | +£1k, +£5k buttons |
| `AmountSlider` | Range slider for amount adjustment |
| `YieldProjection` | Real-time calculated pill: `depositAmount × currentYield` |

#### Section 5: Funding Source
| Component | Specification |
|-----------|---------------|
| `LinkBankButton` | "Link Bank" button, opens modal |
| `BankSelectionModal` | Grid of bank logos (Lloyds, Barclays, etc.) |
| `LinkedState` | Button updates to "Linked [Bank Name]" with checkmark |

#### Footer
| Component | Specification |
|-----------|---------------|
| `PreviewButton` | "Preview Plan", sticky bottom, enabled only when `depositAmount > 0 && bankLinked == true` |

---

### 3.3 Phase 3: Preview & Funding Components

#### Modal Container
| Component | Specification |
|-----------|---------------|
| `BottomSheetModal` | Slides up from bottom, overlays configuration page |
| `DragHandle` | Small pill indicator at top for dismissal |
| Backdrop | Semi-transparent dark overlay |

#### Receipt Card
| Component | Specification |
|-----------|---------------|
| `ReceiptCard` | White card with dashed dividers between sections |
| Asset Row | Label: "Asset", Value: e.g., "GBP Sterling" |
| Strategy Row | Label: "Strategy", Value: e.g., "Flexible Access" |
| Source Row | Label: "Source", Value: e.g., "Lloyds Bank" |
| Total Row | Label: "Total", Value: e.g., "£10,000" (formatted with locale) |

#### Actions
| Component | Specification |
|-----------|---------------|
| `ConfirmButton` | "Confirm & Create", primary, full-width |
| `LoadingState` | 2-second simulated loading with spinner |
| On Success | Set `hasSmartCashPlan = true`, update `totalBalance`, navigate to Home |

---

## 4. Design Token Application

### Colors
| Token | Value | Usage |
|-------|-------|-------|
| `color.primary` | #004B87 | Primary buttons, active states, highlights |
| `color.brand-header-bg` | #002B4D | Dashboard header background |
| `color.background.page` | #F2F4F8 | Page background |
| `color.border.card` | rgba(0,0,0,0.08) | Card borders |

### Typography
| Token | Value | Usage |
|-------|-------|-------|
| `fontFamily.display` | 'Spline Sans' | Headings, financial amounts |
| `fontFamily.body` | 'Noto Sans' | Body text, labels, buttons |
| `typography.hero-amount` | 32px, weight 600 | Total Portfolio Value |

### Borders & Shadows
| Token | Value | Usage |
|-------|-------|-------|
| `borderRadius.base` | 4px | All cards, buttons, inputs |
| `shadow.card` | 0 1px 3px rgba(0,0,0,0.04) | Card elevation |
| `border.card` | 1px solid rgba(0,0,0,0.08) | Card borders |

---

## 5. Layout Protocol Compliance

### §1 Header Context ✓
- Home screens use `brand-header-bg` (#002B4D)
- Top padding `pt-8` for breathing room

### §2 Data Hierarchy ✓
- Total Portfolio Value uses `typography.hero-amount` as largest element
- Clear visual hierarchy from hero → card → details

### §3 Iconography ✓
- Material Symbols (`material-symbols-outlined`) for icons
- Circular containers (`w-12 h-12 rounded-full bg-primary/10`)
- Refined pictograms for Pension/ISA cards

### §4 Card Elevation ✓
- Subtle 1px borders with soft shadows
- Institutional "solid and secure" aesthetic

### §5 Typography Philosophy ✓
- Compact text sizes (text-sm, text-xs for labels)
- Hero amount at text-3xl (30px)
- Generous vertical spacing
- `font-display` for numbers, `font-body` for descriptions

---

## 6. State Management

### Global State Object
```javascript
const state = {
  // User state
  user: {
    name: "Stuart",
    hasSmartCashPlan: false,  // Toggle for conditional display
    totalBalance: 51089.41
  },
  
  // Phase 2: Configuration state
  currentAsset: 'GBP',       // 'GBP' | 'USD' | 'Gilts'
  strategy: 'flexible',       // 'flexible' | 'fixed'
  depositAmount: 0,
  bankLinked: false,
  linkedBankName: null,
  
  // Asset data
  assets: {
    GBP: { name: 'GBP Sterling', underlying: 'BlackRock ICS Sterling Liquidity', yield: 4.05, symbol: '£' },
    USD: { name: 'US Dollar', underlying: 'BlackRock ICS US Dollar', yield: 5.10, symbol: '$' },
    Gilts: { name: 'Gilts (Gov Bonds)', underlying: 'iShares UK Gilts ETF', yield: 4.20, symbol: '£' }
  }
};
```

### Computed Values
- **Current Yield:** `assets[currentAsset].yield + (strategy === 'fixed' ? 0.50 : 0)`
- **Currency Symbol:** `assets[currentAsset].symbol`
- **Maturity Date:** `currentDate + 6 months` (only when strategy = 'fixed')
- **Yield Projection:** `depositAmount × (currentYield / 100)`

---

## 7. Interaction Flow

```
┌─────────────────────────────────────────────────────────────────┐
│  HOME (New User)                                                │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ CashOpportunitiesCard                                      │ │
│  │ [Create Smart Plan] ──────────────────┐                    │ │
│  └───────────────────────────────────────│────────────────────┘ │
└──────────────────────────────────────────│──────────────────────┘
                                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  CONFIGURATION                                                  │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ 1. Asset Selection (Dropdown)                              │ │
│  │ 2. Execution Strategy (Segmented Control)                  │ │
│  │ 3. X-Ray Panel (Dynamic Content)                           │ │
│  │ 4. Deposit Input (Amount + Chips + Slider)                 │ │
│  │ 5. Funding Source (Link Bank)                              │ │
│  │ [Preview Plan] ───────────────────────┐                    │ │
│  └───────────────────────────────────────│────────────────────┘ │
└──────────────────────────────────────────│──────────────────────┘
                                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  PREVIEW MODAL (Bottom Sheet)                                   │
│  ┌───────────────────────────────────────────────────────────┐ │
│  │ Receipt Summary                                            │ │
│  │ [Confirm & Create] ───► Loading ───► HOME (Active Plan)    │ │
│  └───────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8. Animation Specifications

### barGrow Animation
- **Usage:** Comparison chart bars in CashOpportunitiesCard
- **Effect:** Bars animate from 0% to final width on load
- **Duration:** 0.8s ease-out
- **Implementation:** CSS `@keyframes` with `var(--final-width)`

### Modal Slide-up
- **Usage:** Preview modal appearance
- **Effect:** Slides up from bottom with backdrop fade-in
- **Duration:** 0.3s ease-out

### Button State Transitions
- **Usage:** All interactive buttons
- **Effect:** Smooth opacity/scale transitions on hover/active
- **Duration:** 0.15s ease

---

## 9. Responsive Considerations

- **Device Frame:** iPhone-shaped container (390×844px content area)
- **Scroll Behavior:** Vertical scroll with bottom padding for sticky footer
- **Touch Targets:** Minimum 44×44px for all interactive elements
- **Input Accessibility:** Large tap areas for chips and slider

---

## 10. Special Notes

1. **Conditional Rendering:** Use `hasSmartCashPlan` boolean in state to toggle between `CashOpportunitiesCard` and `ActivePerformanceCard` on Home screen.

2. **Static Placeholder Cards:** The "FIL UK Pension Plan" and "Stocks & Shares ISA" cards are treated as existing UI. Render them below the feature card but do not regenerate their internal logic.

3. **Number Formatting:** All monetary amounts MUST use `toLocaleString()` with thousand separators.

4. **X-Ray Panel Reactivity:** Content must dynamically update when asset or strategy selection changes.

5. **Button Enablement Logic:** "Preview Plan" button must be disabled until both `depositAmount > 0` AND `bankLinked == true`.

6. **Loading Simulation:** On "Confirm & Create", show 2-second loading state before updating `hasSmartCashPlan = true` and navigating home.

7. **Scroll Persistence:** When re-rendering configuration screen (due to state changes), preserve scroll position using `scrollTop` save/restore pattern.
