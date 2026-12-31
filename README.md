# SilasHub

SilasHub is a Football Fusion 3 hub interface — a single, self-contained `index.html`
(no build step, no dependencies beyond a Google Fonts stylesheet).

## Live site

Hosted with GitHub Pages: open `index.html` from the root of this repository, or use
the Pages URL shown in the repository's **Settings → Pages** panel.

## Features

- 8 tabs: Catching, Throwing, Defense, Automatics, Player, Physics, Visuals, Settings
- Sliders, toggles, dropdowns, hex colour pickers, keybind capture, config save / load / reset
- Draggable window (clamped to the viewport), double-click to re-centre, expand / restore
- **SH** launcher button that reopens the hub, plus a rebindable show/hide key (default `RShift`)
- Toast notifications, responsive layout (sidebar becomes a scrollable tab strip on narrow screens)

## Notes

This is the interface layer only. Controls, keybinds and saved configuration work and
persist in `localStorage`, but the page does not connect to Roblox or Football Fusion 3 —
"Rejoin Server" and "Server Hop" only raise a toast.
