# Verification

A fix is complete only after all five checks pass on the same pages as the baseline.

## 1. Automated re-scan
Re-run the same tool, pages and widths as the baseline (axe-core via Playwright or the browser extension, Lighthouse accessibility). Confirm the original rule IDs are gone and no new ones appeared. Keep the output for the report.

## 2. Keyboard pass
- Tab from the top of each key page. Every control reachable, in a logical order.
- Focus always visible (3:1 contrast against its background).
- Nothing traps focus. Modals trap it on purpose and return it on close. Escape closes overlays.
- Skip link appears on first Tab and lands on main content.
- Menus, accordions, tabs, sliders and forms work with Enter, Space and arrow keys as expected.

## 3. Screen reader spot check
- macOS VoiceOver (Cmd+F5), NVDA with Firefox or Chrome on Windows. One tool per page is enough for a spot check.
- Landmarks and headings list make sense. Link and button names are clear out of context.
- Form fields announce label, required state and errors. Dynamic updates (cart, errors) are announced.
- Images announce a useful alternative or are skipped when decorative.

## 4. Zoom, reflow, text spacing
- 200 percent zoom: no loss of content or function.
- 320 CSS px width: no horizontal scrolling for normal content (1.4.10).
- Text spacing overrides do not clip text (1.4.12).
- Focus is not hidden behind sticky headers or cookie banners (2.4.11).

## 5. Regression and visual check
Compare key pages before and after. Confirm layout, forms and checkout still work. Test on a mobile viewport.

## What you cannot confirm
List honestly what was not tested: pages outside the sample, logged-in areas, PDFs, third-party widgets, assistive technology and browsers not used. Never convert a clean automated scan into a compliance statement.
