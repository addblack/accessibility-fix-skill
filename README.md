# accessibility-fix-skill

A Claude skill for fixing web accessibility (WCAG 2.2) issues in real code, with WordPress as the default target.

## What it does
- Baseline scan, triage by root cause, fixes at template or component level
- Verification: automated re-scan, keyboard, screen reader, zoom and reflow
- Plain-language before and after report that never claims compliance

## Install
Copy the `accessibility-fix` folder into your skills directory, for example `~/.claude/skills/accessibility-fix/` for Claude Code, or upload it as a skill in Claude settings.

## Files
- `SKILL.md` - workflow and principles
- `references/fixes-by-rule.md` - recipes by axe rule
- `references/wordpress.md` - themes, menus, forms, page builders, WooCommerce
- `references/verification.md` - how to prove a fix
- `references/report-template.md` - report outline

## License
MIT
