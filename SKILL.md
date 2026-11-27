---
name: accessibility-fix
description: Fix web accessibility (WCAG 2.2) issues in real code, WordPress first. Use when asked to fix axe, Lighthouse or WAVE findings, remediate a site or theme, make a page keyboard and screen reader friendly, or produce a before and after accessibility report.
---

# Accessibility fix

Turn accessibility findings into verified fixes in the actual code, then prove it with a re-check and a plain report. WordPress themes and plugins are the default target, but the method works for any HTML, Laravel Blade or React project.

## Principles

1. **Fix the source, not the symptom.** Change the theme, template, block or component. Never add an overlay or "accessibility widget" script as a fix.
2. **Native HTML first.** `<button>`, `<a>`, `<label>`, `<nav>`, `<main>` before any ARIA. No ARIA is better than wrong ARIA.
3. **Automated tools see only part of the problem.** Expect axe or Lighthouse to catch roughly a third of real issues. Always add a keyboard pass and a screen reader pass on key pages.
4. **Never claim compliance.** Do not write "WCAG compliant", "ADA compliant", "certified" or any legal outcome. Report measured results and what was fixed.
5. **Do not break the site.** Work on a staging copy or a branch, change as little as needed, re-test after every group of fixes.
6. **Third-party code is not yours to edit.** For plugin or parent theme output, use a filter, a child theme override or a settings change. Never edit vendor files.

## Workflow

### 1. Scope and baseline
- Confirm the target: URL(s), repo or theme path, staging or local environment, and the stack (theme, page builder, WooCommerce, key plugins).
- Pick the pages that cover the templates: home, a content page, a form or contact page, blog post, and for shops a product, cart and checkout. A few templates cover most of the site.
- Record a baseline before touching anything: run axe-core (or the project's scanner) on each page, desktop and mobile width, and note rule IDs, impact and node counts. Save the output.

### 2. Triage
Group findings by rule, then by root cause (one template or component usually explains many nodes). Order by impact: critical, serious, moderate, minor. Within a level, fix issues that block tasks first: forms, navigation, checkout, focus.
Mark each finding as one of: fix in code, fix in content (needs a human decision, such as alt text meaning), third-party, or likely false positive.

### 3. Fix
For each group apply the matching recipe from `references/fixes-by-rule.md`. For WordPress specifics (theme templates, `functions.php`, block editor, Elementor, WooCommerce, form plugins) use `references/wordpress.md`.
Rules while editing:
- One root cause, one fix, applied at the template or component level.
- Keep visual design intact. When a contrast fix changes a colour, choose the nearest passing colour and state the new ratio.
- Never remove a focus outline without a visible replacement using `:focus-visible`.
- Leave a short code comment only where the reason is not obvious.

### 4. Verify
Follow `references/verification.md`: re-run the same automated scan, then keyboard test, then screen reader spot check, then zoom and reflow at 200 percent and 320 px. A fix is done only when the original finding is gone and nothing new appeared.

### 5. Report
Write the report using `references/report-template.md`: baseline numbers, what changed and why, after numbers, what automated tools cannot confirm, and what remains. Keep wording factual and plain for a site owner. Use short hyphens only.

## Output when asked to fix a single pasted error

```
Rule: <id> - WCAG <x.x.x> <name> (A/AA) - <impact>
Problem: <one or two sentences, who it affects>
Fix: <before and after code for the stack in the snippet>
Check: <how to confirm>
```

## Stop and ask when
- The fix needs a content decision (what an image conveys, what a link should say).
- A fix would change the visual design in a way the owner may not expect.
- The issue comes from a plugin whose update would overwrite the fix.
- You cannot reproduce the finding. Say so instead of guessing.
