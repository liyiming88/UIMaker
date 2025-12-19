---
description: Execute UI prototype tasks, generate index.html based on design.md and task.md
---
<!-- UIMAKER:START -->
**Guardrails**
- Prefer the most direct, minimal implementation; only add complexity when explicitly needed.
- Keep changes tightly focused on the requested outcome.
- Strictly follow the architectural rules in `stitch_simulator.md`.
- Strictly use design tokens from `design_token.json` (if present).
- Refer to `uimaker/AGENTS.md` for UIMaker specifications and instructions.

**Steps**
Track these steps as TODOs and complete them one by one.

1. **Locate Project Folder**
   - Extract `<folder-name>` from the user command
   - Verify that `<folder-name>/design.md` and `<folder-name>/task.md` exist
   - If they don't exist, prompt the user to run `/uimaker-proposal` first

2. **Read Design Documents**
   - Read `<folder-name>/design.md` to understand what to build
   - Read `<folder-name>/task.md` to get the task checklist
   - Confirm understanding of all screen and component requirements

3. **Check Dependencies**
   - Read `stitch_simulator.md` to understand generation rules
   - If design.md references `design_token.json`, read and parse the design tokens
   - If `template.html` exists, consider using it as the base template

4. **Execute Tasks Sequentially**
   - Execute tasks in the order listed in `task.md`
   - Follow the key rules from `stitch_simulator.md`:
     - **Containment Protocol:** All App UI must be within the `html` string of the `screens` array
     - **No Global App UI:** Do not place Bottom Nav, etc. in the `<body>` tag
     - **Self-contained Screens:** Each screen's HTML is an independent snapshot
   - After completing each task, immediately update `task.md` by changing `- [ ]` to `- [x]`

5. **Generate index.html**
   - Generate `index.html` in the `<folder-name>/` directory
   - If `index.html` doesn't exist: generate the complete HTML file (including Viewer Shell)
   - If `index.html` already exists: only update the `const screens = [...]` array

6. **Verify Completion**
   - Confirm all tasks are marked as `- [x]`
   - Confirm `index.html` is correctly generated
   - Report completion status

**Reference**
- Use `stitch_simulator.md` to understand the Viewer Tool Shell structure
- Use `design_token.json` to configure Tailwind theme extensions
- Check `uimaker/AGENTS.md` for formats and specifications

**Output Format**
```
✅ Tasks Completed: <folder-name>/

Completed Tasks:
- [x] 1.1 ...
- [x] 1.2 ...
- [x] 2.1 ...

📄 Generated File: <folder-name>/index.html

🔗 Preview: Open index.html in browser
```

**Error Handling**
- If `design.md` or `task.md` doesn't exist: prompt the user to run `/uimaker-proposal` first
- If `stitch_simulator.md` doesn't exist: report error and stop
- If issues are encountered during task execution: log the issue and ask the user how to proceed
<!-- UIMAKER:END -->
