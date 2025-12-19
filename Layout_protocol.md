# Institutional Layout Protocol in 'Screen'

## 1. Header Context

If the screen is a "Home" or "Dashboard", it **MUST** include a deep brand-colored header (`--brand-header-bg`). Ensure adequate top padding (e.g., `pt-8`) so the first line of text has breathing room from the top edge.

## 2. Data Hierarchy

The "Total Portfolio Value" or primary financial metric must be the largest visual element in the header, using `typography.hero-amount`.

## 3. Iconography

Use refined, functional icons (e.g., pictograms for Pension/ISA) rather than plain text to enhance professional credibility. Prefer Material Symbols icons (`material-symbols-outlined`) with circular background containers (`w-12 h-12 rounded-full bg-primary/10`) for product/feature cards to maintain visual consistency.

## 4. Card Elevation

Cards should have a subtle 1px border or extremely soft shadow to maintain a "solid and secure" institutional look.

## 5. Typography Philosophy

### Size Hierarchy
Use **compact, refined text sizes** that create clear hierarchy without overwhelming the interface:

- **Greeting/Context Text**: `text-sm` (14px) - Small, unobtrusive greeting
- **Hero Amount** (Primary Financial Metric): `text-3xl` (30px) - Large but not oversized
- **Subtitle/Meta Info**: `text-xs` (12px) - Minimal, subtle context
- **Card Titles**: `text-base` (16px) - Clear but not prominent
- **Card Amounts**: `text-lg` (18px) - Readable financial data
- **Secondary Text**: `text-xs` (12px) - Supporting information
- **Badge/Label Text**: `text-xs` (12px) - Compact labels

### Spacing Philosophy
- **Generous vertical spacing** between elements (use `mt-1`, `mb-2`, `py-3`, etc.)
- **Compact text sizes** paired with **adequate breathing room** creates a refined, institutional aesthetic
- Avoid oversized text (e.g., `text-[32px]`, `text-2xl` for card amounts) - these feel consumer-grade rather than institutional
- Use `font-display` for numbers and headings, `font-body` for descriptive text

### Font Weight
- **Headings**: `font-semibold` (600) for titles
- **Numbers**: `font-semibold` (600) or `font-bold` (700) for financial metrics
- **Body Text**: `font-medium` (500) for labels, regular (400) for descriptions