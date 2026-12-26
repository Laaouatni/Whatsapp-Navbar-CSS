# WhatsApp Navbar with HTML, CSS and JavaScript
![Repository views](https://visitor-badge.laobi.icu/badge?page_id=Laaouatni/Whatsapp-Navbar-CSS)

A small, static interface experiment inspired by WhatsApp's mobile navigation. It focuses on the interaction between a three-item tab bar and horizontally arranged page panels: selecting a tab moves the active underline and slides the matching panel into view.

This is a front-end mockup, not WhatsApp and not a messaging application. The panels contain placeholder text; there are no chats, calls, status updates, accounts or network features.

## What it demonstrates

- Three navigation tabs: **chat**, **stato** and **chiamate**.
- A moving active indicator and horizontal panel transition, both driven by CSS custom properties.
- JavaScript that updates the active tab, sets the current panel index and adjusts vertical scrolling based on the selected panel's height.
- A light/dark color palette that follows the operating system's `prefers-color-scheme` setting.
- A simple mobile-style header with search and overflow icons.

The interface text is partly Italian, matching the original prototype.

## How the interaction works

`script.js` finds the `.nav-item` elements, writes their count to `--total-nav-items`, and attaches a click handler to each one. Clicking a tab updates `--active-index` and the selected element's `active` class.

In `style.css`, those values control both animations:

- `nav::before` positions the underline beneath the active tab.
- `#container` shifts left by one panel width per active index, revealing the corresponding section.

The script also checks whether the selected section is taller than the available viewport space and enables or hides vertical scrolling accordingly.

## Project files

- `index.html` defines the header, tab labels, three content panels and external icon scripts.
- `style.css` provides the layout, responsive-width panels, transition effects and system color-scheme styling.
- `script.js` handles tab selection and scrolling behavior.

The project uses plain HTML, CSS and JavaScript—there is no build step or framework. The page loads Poppins from Google Fonts and Ionicons from unpkg, so those assets require an internet connection.

## Run locally

Open `index.html` in a browser. If your browser restricts local scripts, serve the repository with any static file server, for example:

```bash
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000).

## Scope and limitations

- The tabs only switch between static sections; they do not represent real WhatsApp features.
- Navigation items are clickable `div` elements rather than semantic buttons or links, so keyboard and assistive-technology support is limited.
- The page uses fixed viewport-based panel widths and changes document scrolling based on the active panel. Mobile overflow behavior was still being investigated in the final commits.
- There are no automated tests or build scripts.
- Fonts and icons are loaded from external services.

## Commit history

The repository's seven commits are grouped around a short prototype cycle in July 2022:

1. **Initial interface (July 27):** Added the complete HTML/CSS/JavaScript mockup, including the tab labels, placeholder panels, active indicator, panel transition and click behavior.
2. **README and presentation updates (July 27):** Added and revised the project documentation and screenshots.
3. **Mobile overflow experiment and rollback (July 28):** Tried a CSS positioning change to address mobile overflow, then removed it in the next commit after it broke the page. The current CSS reflects that rollback; mobile behavior was not conclusively resolved.

The history captures a focused design experiment rather than a maintained or production-ready navigation component.

## Screenshots

![WhatsApp-style navigation mockup](https://user-images.githubusercontent.com/87947051/181285748-8939137b-118d-4b9b-9f80-f49002176aad.png)

![WhatsApp-style navigation on a narrow screen](https://user-images.githubusercontent.com/87947051/181285373-097cf7d9-5fa5-42fe-929b-947380e6a864.png)

## License

This project is distributed under the MIT License. See [`LICENSE`](LICENSE).
