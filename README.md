# Claude Code — Project Template

## What This Is

A reusable Claude Code config template. Copy it into every new project.
Edit only `CLAUDE.md` per project. The rule files stay the same.

---

## Folder Structure

```
claude-config/
  standards.md                ← Canonical base standards. NOT copied per project —
                                 imported once per device (see Device Setup below)

  CLAUDE.template.md          ← Template. Copy to your project as CLAUDE.md, then edit
  .gitignore

  .claude/
    settings.json             ← Allow/deny permissions

    rules/                    ← NOT copied per project — linked once per device
                                 (see Device Setup below)
      html-static.md          ← Loaded for *.html, assets/css and assets/js
      astro-static.md         ← Loaded for *.astro only
      react.md                ← Loaded for *.tsx and *.jsx only (React and Next.js)
      wordpress.md            ← Loaded for *.php and wp-content only
      gsap.md                 ← Loaded for *.astro and assets/js; standards.md points to it
      figma-to-code.md        ← Canonical Figma policy; explicitly read by build-from-figma

    skills/                   ← the first four are linked once per device,
                                 the last two are copied per project
      build-from-figma/       ← /build-from-figma — Figma → code → visual QA → audit
      handoff-audit-lite/     ← /handoff-audit-lite — fast single-pass audit
      optimize-images/        ← /optimize-images — WebP + width/height + lazy loading
      performance-audit/      ← /performance-audit — audit / optimize / verify performance
      handoff-audit/          ← /handoff-audit — orchestrates the 19 agents below
      stack-select/           ← /stack-select — prune CLAUDE.md to the chosen stack

    agents/
      figma/                  ← figma-visual-qa: Figma vs local screenshots (linked once per device)
      audit-*.md              ← 18 read-only inspectors (tools: Read, Grep, Glob)
      audit-reconciler.md     ← consolidates their 18 reports into one

    hooks/
      format.mjs              ← PostToolUse: runs the project's own prettier after edits
```

### The hook

`format.mjs` runs after every Edit/Write, but **only in projects that already have
prettier installed and configured**. On a client's hand-maintained codebase with no
prettier setup it does nothing at all — reformatting those files would be exactly the
structural churn the standards forbid. Opt a project in by adding prettier to
`package.json` plus a prettier config.

Frontend design guidance is **not** duplicated in this repo — Claude Code ships its own
`frontend-design` skill. `standards.md` carries the constraints it does not cover
(4px spacing scale, type scale, 1440 max width, breakpoints).

### Build from Figma

Install and authenticate Figma's official Claude Code plugin once:

```bash
claude plugin install figma@claude-plugins-official
```

Then run the workflow from the target project:

```bash
/build-from-figma <figma-frame-url> [target-route-or-file]
```

Keep the responsibilities separate: `figma-to-code.md` owns translation policy,
`build-from-figma` owns workflow order and retry limits, and `figma-visual-qa` owns
visual comparison and verdicts. The skill explicitly reads the rule even for routes
outside its path globs. The skill and the QA agent are linked once per device, and
both read the rule from `~/claude-config`.

The skill reads the design and existing codebase, implements in one coordinated context,
runs the project's existing checks, delegates screenshot comparison to the read-only
`figma-visual-qa` agent, performs at most two correction rounds, then runs
`/handoff-audit-lite`. It does not commit, push, deploy, or install dependencies.

---

## Device Setup (once per machine)

`standards.md` is the single source of truth for all your projects. Point each
device's global config at it instead of copying it around:

```bash
git clone <this repo> ~/claude-config
```

Then in `~/.claude/CLAUDE.md`:

```markdown
@~/claude-config/standards.md
```

Then link the rules, the everyday commands and the Figma checker, so they work in every
project too. Running this again is safe:

```bash
# Mac / Linux
mkdir -p ~/.claude/skills ~/.claude/agents
for p in rules agents/figma skills/build-from-figma skills/handoff-audit-lite skills/optimize-images skills/performance-audit; do
  [ -e ~/.claude/$p ] || ln -s ~/claude-config/.claude/$p ~/.claude/$p
done
```

```powershell
# Windows (PowerShell)
New-Item -ItemType Directory -Force "$HOME\.claude\skills", "$HOME\.claude\agents" | Out-Null
foreach ($p in 'rules', 'agents\figma', 'skills\build-from-figma', 'skills\handoff-audit-lite', 'skills\optimize-images', 'skills\performance-audit') {
  if (-not (Test-Path "$HOME\.claude\$p")) { New-Item -ItemType Junction -Path "$HOME\.claude\$p" -Target "$HOME\claude-config\.claude\$p" | Out-Null }
}
```

That's it. The standards, rules and commands now apply to **every** project on that machine, template
or not. To change them: edit them here, commit, `git pull` on the other device.
Never edit them in two places.

---

## How to Use on a New Project

**Step 1 — Copy the config into your project**
```
Copy .claude/ folder    → your-project/.claude/ (without rules/)
Copy CLAUDE.template.md → your-project/CLAUDE.md
Copy .gitignore         → your-project/.gitignore (or merge with existing)
```
Do **not** copy `standards.md` or `.claude/rules/` — they load from your global config already.
A project that has its own copy loads both, and the copy goes stale.

**Step 2 — Edit CLAUDE.md**
Fill in the placeholders: project name, stack, constraints, style reference file.
Keep it under 30 lines. Everything else is handled by the rule files.

**Step 3 — Start Claude Code**
Rules load automatically. You're done.

---

## How Path-Scoped Rules Work

Rules with a `paths:` block only load when Claude touches matching files.

- Working on a `.html` file → `html-static.md` loads
- Working on a `.astro` file → `astro-static.md` loads
- Working on a `.tsx` file → `react.md` loads
- Working on `.php` → `wordpress.md` loads
- Working on anything → `standards.md` always loads (via your global config)

Claude never sees all rules at once. Context stays clean.

Path-scoped rules load when Claude *reads a matching file*, not on every tool call,
and they reload after `/compact`. Run `/context` to see which rules are actually loaded.

---

## What to Edit Per Project (CLAUDE.md only)

```markdown
# Brenom Systems — Client Site

## Project
B2B industrial supplier. Static HTML. Staging: brenom.netlify.app

## Stack
Vanilla HTML / CSS / JavaScript. GSAP via CDN. No build tools.

## Style Reference
index.html — read this before touching any inner page.

## Active Constraints
- Accent orange (#f57418) — max 6 instances total
- Bebas Neue: hero and process section only
- Barlow: all other headings, varied sizes per section
- IBM Plex Mono: labels and utility text only
- No copy changes. No section removals. Improve only.
```

---

## What NOT to Edit

The rule files in `.claude/rules/` are project-agnostic standards.
Don't edit them per project. If a project needs a special exception,
put it in `CLAUDE.md` under Active Constraints.

Only update rule files when your global standards change across all projects.

---

## Maintenance

- `standards.md` — update when your layout/type/color standards change (repo root).
  It is also the single authority on the never-touch-client-copy rule; the stack rules
  defer to it rather than restating it.
- `.claude/agents/audit-*.md` — update when an audit check changes; the skill just orchestrates
- `html-static.md` / `astro-static.md` — update when your static site workflow changes
- `react.md` — update when your React or Next.js conventions change
- `wordpress.md` — update when your WP workflow changes
- Add new rule files for new stacks (e.g. `shopify.md`, `svelte.md`)
