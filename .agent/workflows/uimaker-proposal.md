---
description: Create UI prototype proposal, generate design.md and task.md files
---

<!-- UIMAKER:START -->
**Guardrails**
- Prefer the most direct, minimal implementation; only add complexity when explicitly needed.
- Keep changes tightly focused on the requested outcome.
- Refer to `uimaker/AGENTS.md` and `stitch_simulator.md` for UIMaker specifications and instructions.
- **MUST reference `layout_protocol.md` for institutional layout standards** when designing Home/Dashboard screens or financial UI components.
- Identify any ambiguous or unclear details; ask necessary clarifying questions before editing files.
- **Do not write any code during the proposal stage.** Only create design documents (design.md, task.md). Code implementation happens in the apply stage after user approval.

**Steps**
1. **Parse User Input**
   - Extract `<folder-name>` and `<description>` from the user command
   - If information is incomplete or ambiguous, ask clarifying questions

2. **Check Environment**
   - Confirm `stitch_simulator.md` exists
   - **Confirm `layout_protocol.md` exists** (mandatory for institutional UI standards)
   - Check if `design_token.json` exists (note whether it needs to be used)
   - Check if `template.html` exists (can be used as generation base)

3. **Create Project Folder**
   - Create `<folder-name>/` directory in the project root

4. **Create design.md**
   - Based on the user's description, write the UI design proposal
   - **MUST follow the institutional layout standards defined in `Layout_protocol.md`**:
     - Header Context: Apply brand-colored header for Home/Dashboard screens
     - Data Hierarchy: Ensure primary financial metrics use hero typography
     - Iconography: Use refined, functional icons for professional credibility
     - Card Elevation: Apply subtle borders/shadows for institutional look
   - Include: Goal Overview, Screen List, Component Manifest, Design Token Application, Layout Protocol Compliance, Special Notes
   - Use the format defined in `uimaker/AGENTS.md`

5. **Create task.md**
   - Break down the design into small, verifiable work items
   - **Include verification tasks for Layout Protocol compliance**
   - Include: Environment Preparation, UI Generation (one task per screen), Layout Protocol Verification, Final Verification
   - Use `- [ ]` format for the task checklist
   - Ensure user-visible progress tracking

6. **Report Proposal**
   - Summarize the created files and content
   - Highlight how Layout Protocol standards are applied
   - Wait for user review and approval
   - Do not automatically start the apply stage

**Reference**
- Read `uimaker/AGENTS.md` for the complete UIMaker specification
- Read `stitch_simulator.md` for UI generation architectural rules
- **Read `layout_protocol.md` for institutional layout standards (MANDATORY)**
- If `design_token.json` exists, ensure it's referenced in design.md

**Output Format**
```
📁 Created: <folder-name>/
├── design.md  - UI Design Proposal
└── task.md    - Task Checklist (N items pending)

When ready, run /uimaker-apply <folder-name> to start implementation.
```
<!-- UIMAKER:END -->