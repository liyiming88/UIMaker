# UIMaker Instructions

Instructions for AI coding assistants using UIMaker for UI prototype generation.

## TL;DR Quick Checklist

- Understand user requirements: page types, components, interaction specifications
- Check dependency files: `stitch_simulator.md`, `design_token.json` (if available)
- Create project folder: `<folder-name>/design.md` + `<folder-name>/task.md`
- Task execution: complete tasks sequentially per `task.md`, mark `[x]` when done
- Final deliverable: generate `<folder-name>/index.html`

## Two-Stage Workflow

### Stage 1: Proposal

**Trigger Command:** `/uimaker-proposal` + (folder name) + (content description)

**Workflow:**
1. Parse user input, extract folder name and content description
2. Create `<folder-name>/` folder in project root
3. Create `design.md`: UI design proposal document
4. Create `task.md`: verifiable task checklist

**Guardrails:**
- Prefer the most direct, minimal implementation
- Only add complexity when explicitly needed
- Do not write any code during the proposal stage
- If there's ambiguity, ask clarifying questions first

### Stage 2: Apply

**Trigger Command:** `/uimaker-apply` + (folder name)

**Workflow:**
1. Read `<folder-name>/design.md` and `task.md`
2. Execute tasks sequentially as listed in `task.md`
3. After completing each task, update `task.md` to mark as `- [x]`
4. Finally generate `<folder-name>/index.html`

**Guardrails:**
- Strictly follow the architectural rules in `stitch_simulator.md`
- Strictly use design tokens from `design_token.json` (if present)
- Keep edits minimal, focus on the requested changes
- Only finish after all tasks are complete

---

## File Formats

### design.md Format

```markdown
# UI Design: [Brief Description]

## Goal Overview
[1-2 sentences describing what to build]

## Screen List
| Screen ID | Screen Name | Description |
|-----------|-------------|-------------|
| home | Home | Main dashboard |
| detail | Detail | Product details |

## Component Manifest
### Screen: [screen-id]
- **Header:** [Description]
- **Content:** [Description]
- **Bottom Nav:** Yes/No

## Design Token Application
- Primary Color: [Source]
- Font Display: [Source]
- Font Body: [Source]
- Border Radius: [Source]

## Special Notes
[Any interaction or style details that need attention]
```

### task.md Format

```markdown
# Tasks for [Project Name]

## 1. Environment Preparation
- [ ] 1.1 Verify stitch_simulator.md exists
- [ ] 1.2 Verify design_token.json exists (if needed)

## 2. UI Generation
- [ ] 2.1 Create index.html base framework (if not exists)
- [ ] 2.2 Generate [Screen 1] screen
- [ ] 2.3 Generate [Screen 2] screen
- [ ] 2.4 Configure screens array

## 3. Verification
- [ ] 3.1 Check all screens display correctly in Viewer
- [ ] 3.2 Verify design tokens are correctly applied
```

---

## Directory Structure

```
project-root/
├── stitch_simulator.md      # UI generation rules (must exist)
├── design_token.json        # Design tokens (optional)
├── template.html            # Template file (optional)
│
├── uimaker/                  # UIMaker configuration directory
│   └── AGENTS.md             # This file
│
├── <project-folder-1>/       # User-created UI project
│   ├── design.md             # UI design proposal
│   ├── task.md               # Task checklist
│   └── index.html            # Generated prototype
│
└── <project-folder-2>/       # Another UI project
    ├── design.md
    ├── task.md
    └── index.html
```

---

## Generation Rules (From stitch_simulator.md)

### Architectural Rules (The Containment Protocol)

1. **Viewer Tool vs App Prototype** - Strict Separation
   - Viewer Tool: `<body>` only contains Sidebar and Main Canvas
   - App Prototype: All App UI must be within the `html` string of the `screens` array

2. **No Global App UI**
   - Never place Bottom Nav, FAB, Status Bar in `<body>` or `<main>` tags
   - Correct: `const screens = [{ html: '<nav>...</nav>' }]`
   - Wrong: `<body> ... <nav>App Nav</nav> </body>`

3. **Self-contained Screens**
   - If Screen A needs Bottom Nav, include `<nav>` within Screen A's HTML string
   - If Screen B is a Modal, don't include `<nav>` in Screen B's string

### Technical Setup

- **Tailwind CSS:** Include via CDN, configure extend using design tokens
- **Icons:** Material Symbols Outlined
- **Fonts:** Google Fonts (configure according to design_token.json)
- **Data Structure:** `const screens = [{ id: 'home', name: 'Home', html: '...' }, ...]`

---

## Best Practices

### Simplicity First
- Default to generating < 3 screens
- Single file implementation, unless more is explicitly needed
- Avoid unnecessary complex interactions
- Choose proven UI patterns

### Complexity Triggers
Only add complexity in these cases:
- User explicitly requests multi-screen complex interactions
- Multiple dynamic state management is needed
- Multiple device adaptations are involved

### Quality Checks
- All screens render correctly
- Design tokens are correctly applied
- Bottom navigation displays conditionally as expected
- Fonts, colors, border-radius match specifications

---

## Quick Reference

### Stage Indicators
- `design.md` - Proposal, not yet built
- `task.md` - Implementation steps
- `index.html` - Built prototype

### Command Quick Reference
```
/uimaker-proposal <folder> <description>  # Create proposal
/uimaker-apply <folder>                    # Execute tasks
```

Remember: `design.md` is the vision, `task.md` is the path, `index.html` is the outcome.
