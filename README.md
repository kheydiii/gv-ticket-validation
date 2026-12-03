# Ticket Validation

GV Florida Transport, Inc. — remitted tickets checked against the booking system.

This repository is the **phone app** for Ticket Validation: a small page on GitHub Pages that shows the Apps Script web app full-screen, so staff can install it on their home screen like an app. The app itself, and all its data, stay on Google (Apps Script + Google Sheets). No code or data of the app is here.

| File | What it is |
| --- | --- |
| `index.html` | Shows the web app full-screen; "No internet connection" when offline; the Install prompt |
| `manifest.webmanifest` | Name, colours and icons, so phones can install it |
| `sw.js` | Keeps this page and the icons so the app opens offline; never touches Google's app traffic |
| `icon-192.png`, `icon-512.png` | App icons |
| `maskable-192.png`, `maskable-512.png` | Icons for Android's rounded shapes |
| `apple-touch-icon.png` | iPhone home-screen icon |
| `favicon-32.png` | Browser tab icon |

## Set up

1. In `index.html`, replace `PASTE_YOUR_WEB_APP_URL_HERE` with the web app link (Apps Script › Deploy › Manage deployments › Web app URL, ending in `/exec`).
2. Settings › Pages › Deploy from a branch › `main` / root › Save.
3. Open `https://kheydiii.github.io/gv-ticket-validation/` on a phone and install it:
   - Android (Chrome): tap **Install**, or menu › Install app.
   - iPhone (Safari): Share › Add to Home Screen.

The web app must be version 1.11.1 or later (it allows being shown inside this page).

## Updating

A new app version needs nothing here: the page always shows the latest deployment. Change `CACHE` in `sw.js` (e.g. `tv-shell-v2`) only when a file in this repository changes.
