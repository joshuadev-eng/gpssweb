# Navbar alignment change

What I'll do
- Move the navigation links (Home, About, Admissions, Contact) to the side (right) of the header on desktop screens.
- Keep the mobile behavior (stacked / full-width links) intact for small screens.

Files to change
- `index.html` — update header/nav CSS only.

Why
- Your site currently centers the nav in the header on larger screens. The change will align the nav to the right for a more standard header layout and better usability.

How I'll test
- Open `index.html` in a browser and resize to desktop and mobile widths.
- On desktop: logo left, nav aligned to the right in the header.
- On mobile: nav remains stacked and easy to tap.

Assumptions
- No JavaScript-driven menu is required. This is a pure CSS layout change.
- The header contains only the `.logo-container` and `nav` elements as in the current `index.html`.

If you want a hamburger menu for very small screens instead of stacked links, tell me and I'll add it next.
