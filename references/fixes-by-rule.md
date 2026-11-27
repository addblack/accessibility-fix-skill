# Fixes by axe rule

Contrast numbers: normal text 4.5:1, large text (24 px, or 18.66 px bold) 3:1, UI components and focus indicators 3:1.

## color-contrast (1.4.3 AA)
Change the colour to the nearest passing value and state the ratio. Fix in the theme variable or Customizer setting, not per element. Check hover, focus, disabled-looking and placeholder states too.

## image-alt (1.1.1 A)
- Informative image: alt describes purpose, not "image of".
- Decorative image: `alt=""`.
- Image link: alt describes the destination.
- Needs a human decision when meaning is unclear. List these for the owner.

## label (1.3.1, 4.1.2 A)
Every field needs a programmatic label: `<label for="id">`, a wrapping label, or `aria-labelledby`. A placeholder is not a label. Group radios and checkboxes in `<fieldset><legend>`.

## button-name, link-name (4.1.2 A, 2.4.4 A)
Icon-only controls need an accessible name: visually hidden text (preferred) or `aria-label`. Links like "click here" or "read more" need context in the text or via `aria-label` that starts with the visible text.

## html-has-lang, valid-lang (3.1.1 A)
Set `lang` on `<html>` (WordPress: `language_attributes()` in the header). Mark passages in another language with `lang`.

## document-title (2.4.2 A)
Unique, descriptive `<title>` per page. WordPress: `add_theme_support('title-tag')`.

## heading-order, page-has-heading-one (best practice, 1.3.1)
One `h1` per page, no skipped levels. Choose heading level by structure, not by size. Restyle with CSS.

## landmark rules, region (best practice, 1.3.1)
One `<main>`, a `<nav>` per navigation (label it when there are several), `<header>`, `<footer>`. Add a skip link as the first focusable element.

## aria-* rules (4.1.2 A)
Remove invalid or redundant ARIA. Required attributes and roles must match. `aria-hidden="true"` never on focusable elements. Referenced IDs (`aria-labelledby`, `aria-describedby`, `for`) must exist and be unique.

## duplicate-id (4.1.1 legacy, still breaks references)
Make IDs unique, especially when a block or shortcode renders twice on one page.

## meta-viewport (1.4.4 AA)
Remove `user-scalable=no` and `maximum-scale=1`. Users must be able to zoom.

## target-size (2.5.8 AA)
Interactive targets at least 24 by 24 CSS px, or enough spacing around smaller ones.

## focus and keyboard (2.1.1, 2.4.7, 2.4.11)
Everything usable by keyboard, visible `:focus-visible` style with 3:1 contrast, logical focus order, no keyboard trap, and focused elements not hidden by sticky headers or banners (use `scroll-padding-top`).

## frame-title (4.1.2 A)
Every `<iframe>` gets a `title` describing its content.

## list, listitem (1.3.1 A)
`<li>` only inside `<ul>`/`<ol>`. Do not fake lists with line breaks.

## link-in-text-block (1.4.1 A)
Links inside text need more than colour to stand out: underline or another non-colour cue.

## video and audio (1.2.x)
Captions for prerecorded video, transcript for audio, no autoplay with sound, a visible pause control for moving content over 5 seconds.
