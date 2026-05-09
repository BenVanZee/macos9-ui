# macos9-ui

A single-file Tailwind tribute to the Mac OS 9 *Platinum* interface — windows, buttons, dialogs, tabs, scrollbars, all the iconic chrome — built with nothing but CSS and inline SVG. No JS framework. No build step.

> The kit is branded **"Platinum Kit"** inside the file (Apple Platinum was the official name of the OS 9 theme). The repo is `macos9-ui` for discoverability.

## What's in the box

Open `index.html` in any browser. You'll get:

- **Windows** with pinstripe title bars, white-pill titles, beveled borders, soft drop shadows, and resize grips
- **Chrome buttons** with proper close / collapse / zoom interior icons
- **Buttons** with the platinum gradient face, beveled edges, and the static thick-ring "default action" outline (à la OS 9, not the OS X Aqua pulse)
- **Form controls** — inputs, textareas, popup-menu selects, OS 9 checkboxes / radios, and a beveled slider
- **Dialogs** with the iconic yellow caution triangle
- **Tabs** with rounded tops
- **List boxes** with alternating rows and steel-blue selection
- **Progress bars** with the animated barber-pole stripes
- **Scrollbars** with horizontal grippy lines on the thumb
- **A Finder window** with icon view and path bar
- **A real-world example** — a "New Carrier" intake form proving the kit can carry actual product UI
- **A menu bar** with a CSS-mask rainbow Apple

Plus four theme variants ready to use: `theme-default` (teal), `theme-lavender`, `theme-bondi`, `theme-graphite`.

## How it works

The whole aesthetic is built on a small set of CSS techniques:

1. **Stacked `box-shadow` for 3D bevels** — every raised or sunken element uses the same 3-shadow pattern: inset white highlight, inset gray shadow, outer 1px black border. Inverting the highlight/shadow pair gives the pressed-in look.
2. **Repeating linear gradients for pinstripes** — title bar texture is one CSS line: `repeating-linear-gradient(to bottom, #f4f4f4 0 1px, #d6d6d6 1px 2px)`.
3. **CSS mask + gradient for the rainbow Apple logo** — an inline-SVG mask cuts the apple silhouette out of a vertical 5-band rainbow gradient. No image file.
4. **Inline-SVG data URLs for icons** — folder, document, trash, system folder, happy Mac. Cacheable with the CSS, no extra HTTP requests.
5. **Authentic typography** — ChicagoFLF, FindersKeepers, and ChiKareGo loaded from the open-source `system.css` repo via jsdelivr. Single biggest fidelity lift.

## Run it

```bash
# from the repo root
python3 -m http.server 8765 --bind 127.0.0.1
# then open http://127.0.0.1:8765
```

Or just open `index.html` directly in a browser — `file://` works fine for everything except the web fonts (those need HTTP).

## Why does this exist?

Because OS 9 looked great and modern UI doesn't.

## Credits

- Fonts (ChicagoFLF, FindersKeepers, ChiKareGo) from [sakofchit/system.css](https://github.com/sakofchit/system.css)
- Reference screenshots: [Guidebook Gallery](https://guidebookgallery.org/screenshots/macos90)

## License

MIT.
