## What I picked
I fixed a severe WCAG 2.1 AA keyboard accessibility violation (Success Criterion 2.1.1) in the desktop main navigation menu (`snippets/header-menu.liquid` and `assets/site-overrides.css`).

## Why it's the highest-impact thing here
The primary navigation dropdown items ("Shop by Series", "Knives", "Accessories", "Top Picks") and their "CLOSE" buttons were constructed using plain `<span>` and `<div>` tags with `onclick` handlers, but without any `tabindex`, keydown listeners, or ARIA roles. Keyboard-only and assistive technology users were completely locked out of the store's core product catalog. Resolving navigation lockouts is the highest-priority, highest-impact item in any commercial storefront audit, mitigating legal risk and expanding the addressable customer base.

## What I did
1. **Semantic Elements:** Added `tabindex="0"`, `role="button"`, and `aria-label` to all custom dropdown triggers and Close buttons.
2. **Keyboard Operation:** Injected robust `onkeydown` listeners to handle both `Enter` and `Space` key actions to open and close menus.
3. **Focus Management:** Upgraded the global `openMenu` and `closeMenu` JavaScript functions to trap and restore focus. Opening a dropdown immediately focuses the `CLOSE` button, and closing it gracefully returns focus back to the menu item that triggered it.
4. **Brand Focus Indicators:** Added high-contrast, custom gold (`#FFD380`) focus rings under `:focus-visible` in CSS, matching the storefront style guide.

## What I'd do next
I would audit the Mobile Menu (`header-drawer.liquid`) and Search Modal to ensure keyboard traps and arrow-key focus navigation are equally robust.
