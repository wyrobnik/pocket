# Pocket

Small web apps that install on a phone from Chrome and work offline. Each one is a folder of plain static files: no build step, no server, no accounts. Anything an app saves stays on the device.

| App | What it does |
| --- | --- |
| [Move Instead](workout/) | Picks a random exercise and a number of reps, a timed one, or a Beat Saber song. The list is editable. |

The site is served by GitHub Pages from the root of the `main` branch. `index.html` links to every app.

## Install an app

Open its page in Chrome on Android, then ⋮ > **Add to Home screen** > **Install**.

## Add an app

1. Make a folder with `index.html`, `manifest.webmanifest`, `sw.js` and icons (192 px, 512 px and a 512 px maskable). `workout/` is a working example.
2. Add it to the list in `index.html` and to the table above.

All apps share one web address, so each must keep to itself:

- Use relative paths everywhere, and set `start_url` and `scope` to `./`.
- Leave `id` out of the manifest. `"id": "./"` resolves to the site root, which would give every app the same identity.
- Start every `localStorage` key and cache name with the app's own name, and only delete caches with that prefix.

## Change an app

Raise the version in the `CACHE` name in its `sw.js` with every change. Installed copies load the new files the next time they are opened, and show them the time after.

This repository is public. Don't put keys, personal data or anything private in it.
