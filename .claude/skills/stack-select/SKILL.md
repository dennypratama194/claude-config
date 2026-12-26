---
name: stack-select
description: Clean up a project's CLAUDE.md after its stack has been chosen, removing the unused stack lines and style-reference entries left over from the template so the file reflects only the actual stack. Use when the user has just picked a stack for a new project, says the stack is decided, or asks to tidy up or finalise the CLAUDE.md template.
---

Clean up CLAUDE.md after a stack has been chosen. Removes all unused stack and style-reference entries so the file only reflects the actual project stack.

## Steps

1. Read CLAUDE.md in the current project root.

2. Identify the chosen stack: the one the user named, or the only line left under `## Stack`. The known stacks are:
   - Vanilla HTML / CSS / JavaScript
   - Astro + CSS
   - React + Tailwind CSS
   - Next.js + Tailwind CSS
   - WordPress

   If several lines are left and the user has not named one, stop and ask which stack to use before proceeding.

3. Remove every stack line in `## Stack` that does not match the chosen stack.
   Keep the chosen line exactly as-is.

4. In `## Style Reference`, keep only the line whose prefix matches the chosen stack:
   - Vanilla HTML → `Vanilla HTML: index.html`
   - Astro → `Astro: src/layouts/Layout.astro`
   - React → `React: src/components/Layout.tsx`
   - Next.js → `Next.js: app/layout.tsx + app/globals.css`
   - WordPress → `WordPress: functions.php + style.css`
   Remove all other style-reference lines.

5. Update the section comments to remove the "Pick one / delete the rest" instructions since the selection is now done.

6. Show the user a before/after diff of exactly what was removed.

7. Do NOT commit. Do NOT touch any other section of CLAUDE.md.

## Example output

```
Stack selected: React + Tailwind CSS

Removed from ## Stack:
  - Vanilla HTML / CSS / JavaScript
  - Astro + CSS
  - Next.js + Tailwind CSS
  - WordPress (theme: [theme name])

Removed from ## Style Reference:
  - Vanilla HTML: index.html
  - Astro: src/layouts/Layout.astro
  - Next.js: app/layout.tsx + app/globals.css
  - WordPress: functions.php + style.css

CLAUDE.md is now clean. No commit made.
```
