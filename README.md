# UIMaker

**UIMaker** is an AI-powered UI prototype generator designed for rapid creation of high-fidelity mobile interface mockups. Built with a unique two-stage workflow, UIMaker separates design planning from implementation, ensuring clarity, traceability, and consistent quality.

## 🎯 What is UIMaker?

UIMaker enables AI coding assistants to generate production-quality UI prototypes through:

- **Structured Workflows**: Separate proposal and implementation phases
- **Design System Integration**: Centralized design tokens and layout protocols
- **Visual Containment**: Device-frame preview for true mobile simulation
- **Single-File Output**: Self-contained HTML prototypes with embedded styles

## 🚀 Quick Start

### Prerequisites

- AI coding assistant with workflow support (e.g., Antigravity)
- Modern web browser for viewing prototypes

### Basic Usage

1. **Create a Proposal**
   ```
   /uimaker-proposal my-app "Dashboard with user stats and activity feed"
   ```
   This generates:
   - `my-app/design.md` - UI design specification
   - `my-app/task.md` - Implementation checklist

2. **Review & Approve**
   - Review the generated design specification
   - Request changes if needed

3. **Implement the Prototype**
   ```
   /uimaker-apply my-app
   ```
   This generates:
   - `my-app/index.html` - Complete interactive prototype

4. **View Your Prototype**
   - Open `my-app/index.html` in your browser
   - Use the sidebar to navigate between screens
   - Click "View Source" to inspect screen HTML

## 📁 Project Structure

```
UIMaker/
├── README.md                    # This file
├── .agent/
│   └── workflows/
│       ├── uimaker-proposal.md  # Proposal workflow definition
│       └── uimaker-apply.md     # Application workflow definition
│
├── uimaker/
│   └── AGENTS.md                # Instructions for AI assistants
│
├── design_token.json            # Global design tokens (colors, fonts, spacing)
├── Layout_protocol.md           # Layout and typography guidelines
├── stitch_simulator.md          # Core UI generation rules
├── template.html                # Optional HTML template
│
└── [your-projects]/             # Generated UI projects
    ├── design.md                # Design specification
    ├── task.md                  # Task checklist
    └── index.html               # Final prototype
```

## 🎨 Design System

UIMaker enforces consistent design through three core files:

### 1. `design_token.json`
Centralized design tokens defining:
- **Colors**: Primary brand colors, backgrounds, borders
- **Typography**: Font families, sizes, weights
- **Spacing**: Border radius, shadows, elevation

### 2. `Layout_protocol.md`
Layout guidelines including:
- Header hierarchy and structure
- Typography sizing philosophy
- Iconography standards
- Card elevation patterns

### 3. `stitch_simulator.md`
Technical implementation rules:
- Architectural patterns (The Containment Protocol)
- CSS positioning guidelines
- Component structure templates
- Animation patterns

## 🛠️ How It Works

### Stage 1: Proposal (`/uimaker-proposal`)

**Purpose**: Plan before you build

**Process**:
1. Parse user requirements
2. Create project folder
3. Generate `design.md` with:
   - Goal overview
   - Screen list
   - Component manifest
   - Design token applications
4. Generate `task.md` with:
   - Environment checks
   - Implementation tasks
   - Verification steps

**Guardrails**:
- Prefer minimal, direct implementations
- Add complexity only when explicitly needed
- No code generation at this stage

### Stage 2: Apply (`/uimaker-apply`)

**Purpose**: Execute the plan systematically

**Process**:
1. Read `design.md` and `task.md`
2. Execute tasks sequentially
3. Mark completed tasks as `[x]`
4. Generate final `index.html`

**Guardrails**:
- Strictly follow architectural rules
- Apply design tokens from `design_token.json`
- Keep edits minimal and focused
- Complete all tasks before finishing

## 📖 Key Concepts

### The Containment Protocol

UIMaker enforces strict separation between the **Viewer Tool** (the preview environment) and the **App Prototype** (your UI):

- ✅ **Correct**: All app UI lives inside `screens` array HTML strings
- ❌ **Wrong**: Placing app components directly in `<body>` tag

This ensures your prototype renders correctly within the device frame.

### Screen Structure

Each screen is self-contained:

```javascript
const screens = [
  {
    id: 'home',
    name: 'Home',
    html: `
      <div class="relative w-full h-full">
        <!-- Your UI here -->
      </div>
    `
  }
];
```

### CSS Positioning Rules

- **Never use** `position: fixed` inside screen HTML
- **Always use** `position: absolute` with a `relative` parent
- This prevents elements from escaping the device frame

## 🎓 Examples

### Example 1: Simple Dashboard

```
/uimaker-proposal dashboard "Financial dashboard with account balance and recent transactions"
```

This creates a proposal for:
- Header with total balance
- Account summary cards
- Transaction list

### Example 2: Multi-Screen App

```
/uimaker-proposal fintech-app "User dashboard, transfer screen, and confirmation modal"
```

This creates a proposal for:
- Home screen with navigation
- Transfer form screen
- Success confirmation screen

## 🔧 Advanced Features

### Design Token Integration

All generated prototypes automatically apply tokens from `design_token.json`:

```json
{
  "color": {
    "primary": { "value": "#004B87" }
  },
  "fontFamily": {
    "display": { "value": "'Spline Sans', sans-serif" }
  }
}
```

### Layout Protocol Compliance

Generated UIs follow institutional design standards:
- Deep brand-colored headers for Home/Dashboard screens
- Largest visual element for primary financial metrics
- Refined iconography (Material Symbols)
- Subtle card elevation with 1px borders

### Animation Patterns

UIMaker includes built-in animation patterns like `barGrow`:

```css
@keyframes barGrow {
  from { width: 0%; }
  to { width: var(--final-width); }
}
```

## 📝 Best Practices

### Simplicity First
- Default to < 3 screens per prototype
- Single-file implementation unless explicitly needed
- Avoid unnecessary complex interactions
- Choose proven UI patterns

### Quality Checklist
- ✅ All screens render correctly
- ✅ Design tokens are properly applied
- ✅ Navigation works as expected
- ✅ Fonts, colors, borders match specifications

### When to Add Complexity
Only add complexity when:
- User explicitly requests multi-screen interactions
- Multiple dynamic states are needed
- Multiple device adaptations are required

## 🤝 Contributing

To extend UIMaker:

1. **Add new design tokens**: Edit `design_token.json`
2. **Update layout patterns**: Modify `Layout_protocol.md`
3. **Add generation rules**: Update `stitch_simulator.md`
4. **Create new workflows**: Add to `.agent/workflows/`

## 📚 Documentation

- **For AI Assistants**: Read `uimaker/AGENTS.md` for complete workflow instructions
- **For Developers**: See `stitch_simulator.md` for technical implementation details
- **For Designers**: Review `Layout_protocol.md` and `design_token.json` for design standards

## 🐛 Troubleshooting

### Issue: Elements escape device frame
**Solution**: Check if you're using `position: fixed` instead of `position: absolute`

### Issue: Design tokens not applied
**Solution**: Verify `design_token.json` exists and contains valid JSON

### Issue: Percentage heights don't work
**Solution**: Review Flexbox Percentage Height Pitfall in `stitch_simulator.md` (§1.2)

### Issue: Bottom nav overlaps content
**Solution**: Add appropriate padding (e.g., `pb-16`) to scrollable content area

## 📄 License

This project is part of an AI-powered UI prototyping demonstration.

## 🔗 Related Resources

- **Tailwind CSS**: Used for styling ([tailwindcss.com](https://tailwindcss.com))
- **Material Symbols**: Icon library ([fonts.google.com/icons](https://fonts.google.com/icons))
- **Google Fonts**: Typography ([fonts.google.com](https://fonts.google.com))

## 💡 Philosophy

UIMaker believes in:
- **Separation of Concerns**: Design first, implement second
- **Traceability**: Every decision documented in proposals
- **Consistency**: Design systems enforced through tokens
- **Simplicity**: Minimum viable complexity for maximum clarity

---

**Built with ❤️ for rapid UI prototyping**

For questions or issues, review the documentation files in the `uimaker/` directory or consult your AI coding assistant.
