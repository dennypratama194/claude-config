---
paths:
  - "**/*.html"
  - "**/assets/css/**"
  - "**/assets/js/**"
---

# Static HTML/CSS Rules
# Applies to hand-written static sites: plain HTML, no framework or build step. In any other project, ignore this file.

## The Core Rule
Read the homepage (index.html) before touching any inner page.
Inherit its styles. Do NOT reinvent them.

## Style Inheritance Workflow
1. Read index.html first — understand the class patterns in use
2. Read the linked CSS files — understand custom properties and existing utilities
3. Reuse existing classes — never add new CSS unless there is no existing class that works
4. If a style gap exists, add a utility class following the existing naming pattern

## What You Can Touch
- HTML structure, only when the task explicitly asks for it (client-work rule in standards.md)
- Class names (following existing conventions)
- Inline responsive adjustments if clearly missing

## What You Cannot Touch Without Being Asked
- Copy and section order — see the client-work rule in standards.md. It governs; this file does not restate it.
- Existing class names that are already styled
- Any color value that is already defined in :root

## Client Project Constraint
This is likely a client site. Improve, never replace.
If you think something should be removed, flag it — don't do it.

## Animation (Vanilla JS Projects)
See `~/claude-config/.claude/rules/gsap.md` — it loads alongside this file when you open the JS.
