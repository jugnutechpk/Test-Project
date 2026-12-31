<p align="center"><img src="icon.png" width="128" alt="Nova Workspace icon"></p>

# Nova Workspace

A smart, single-file web app with a full page layout, named color palette, embossed buttons and a built-in page test center.

![Nova Workspace screenshot](screenshot.png)

## Run it
Open `index.html` in any browser. No build step and no install.

To publish it with GitHub Pages: **Settings → Pages → Deploy from a branch → `main` / root**.

## Layout
| Region | Location | Color |
|---|---|---|
| Navigation bar | Top, sticky, 60px | Sky Blue `#8ED1F5` |
| Sidebar | Left, 240px | Mint Green `#C8EFC9` |
| Breadcrumb bar | Top of main area | Peach `#FFE3C7` |
| Main content | Right of sidebar, max 1080px | Sky Mist `#EEF8FE` |
| Status bar | Bottom, fixed, 34px | Lavender `#E2D7FA` |
| Smart Action button | Floating, bottom-right | Saffron `#E9A23B` |

## Pages
Dashboard · Page Layout · Color Palette · Buttons & Actions · Test Center · Account · About

## Buttons
Embossed 3D buttons with engraved text. They lift on hover, sink when pressed and ripple on click.
Named shapes: **Pill, Rounded, Square, Leaf, Tab, Circle**. Pick one on the Buttons page to apply it everywhere.

## Smart Action
The yellow button in the bottom-right corner tests all seven pages in one click and shows a summary.

## Icon
`icon.png` (512px) is the main app icon. `social-preview.png` (1280×640) is the GitHub banner: add it under **Settings → General → Social preview**.

The icons used by the app (`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `favicon.ico`, `nova-icon.svg`) sit in the top folder next to `index.html`, so install works even if folders are not uploaded.

## Install as an app
Served over HTTPS (GitHub Pages works), Chrome offers **Install app** (address bar on desktop, ⋮ menu on Android). On iPhone use Share → Add to Home Screen. The **About** page shows install status and an Install button when the browser allows it.

## Privacy
No server, accounts or analytics. Theme, button shape and name are stored in this browser only. Fonts load from Google Fonts when online; a service worker caches the app for offline use.

## Version history
- **1.2** (Dec 9, 2026): install check and version history on the About page.
- **1.1**: installable app with service worker and offline use; About page.
- **1.0**: first release.
- **1.3**: icons moved to the top folder so the app installs without the `icons/` folder.
