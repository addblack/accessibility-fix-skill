# WordPress specifics

## Where to fix
- **Own or child theme:** templates, `functions.php`, CSS. Preferred.
- **Parent theme or plugin output:** use a filter or hook, a template override in the child theme, or a setting. Never edit vendor files: updates erase the change.
- **Content (post editor):** alt text, link text, heading levels, table headers. Needs the owner or editor.

## Theme basics to check first
- `add_theme_support('title-tag')`, `add_theme_support('html5', [...])` with `search-form`, `comment-form`, `comment-list`, `gallery`, `caption`.
- `<html <?php language_attributes(); ?>>` and a valid `lang`.
- A skip link right after `<body>` (`wp_body_open`):
  ```php
  add_action('wp_body_open', function () {
      echo '<a class="skip-link screen-reader-text" href="#main">' . esc_html__('Skip to content', 'textdomain') . '</a>';
  });
  ```
  Make it visible on focus and make sure `#main` exists and is focusable (`tabindex="-1"`).
- Visually hidden text class:
  ```css
  .screen-reader-text { position:absolute; width:1px; height:1px; margin:-1px; padding:0; overflow:hidden; clip:rect(0 0 0 0); white-space:nowrap; border:0; }
  ```

## Navigation
- Wrap menus in `<nav aria-label="Primary">`. Label additional navs differently.
- Menu toggles: a real `<button>` with `aria-expanded` kept in sync and `aria-controls`.
- Submenus must open on focus and keyboard, not hover only. Escape closes and returns focus to the toggle.
- Filter menu link attributes with `nav_menu_link_attributes` (for `aria-current`, `aria-label`) rather than editing walkers when possible.

## Forms
- Contact Form 7: put a `<label>` around or beside each tag in the form template, add `aria-required` where required, and make error messages text, not colour only.
- Gravity Forms and WPForms: turn on the built-in accessibility or "label visibility" options, avoid placeholder-only labels, test the validation message announcement.
- Always give errors an association with the field (`aria-describedby`) and a clear instruction.

## Page builders
- Elementor, Divi, WPBakery: fix at widget settings level where possible (HTML tag for headings, alt text, link labels). Heading widgets often default to the wrong level.
- Check that decorative sections do not create empty headings, empty links or empty buttons.
- Sliders and carousels: need pause control, keyboard operation and no content that only appears on hover.

## WooCommerce
- Product images: meaningful alt, gallery thumbnails operable by keyboard.
- Quantity inputs, variation selects and coupon fields need labels.
- Cart and checkout: error summary, `aria-live` for updates (cart totals), visible focus, sufficient contrast on buttons and sale badges.
- Star ratings need a text alternative ("Rated 4 out of 5").
- Payment iframes need titles. If a gateway is the source, report it to the vendor and note it.

## Plugin output you cannot edit
Use the plugin's own filter or template override. If none exists, add a small `mu-plugin` or theme hook that adjusts markup on output, and record it in the report as a maintenance risk after plugin updates.

## Overlays
Do not install accessibility overlay or widget plugins as a fix. They add a toolbar and leave the underlying code issues. If one is already installed, report it neutrally and fix the code underneath.

## Useful commands
```bash
wp theme list
wp plugin list --status=active
wp option get template
wp eval 'echo get_stylesheet_directory();'
```
