# SHEild 360

A women's personal safety app prototype: SOS alert, live location sharing, journey check-ins, trusted contacts and nearby safe places, in English, Hindi and Kannada.

Built as a college mini project by Viresh R (II Year CSE, RYMEC).

> **Note:** This is a prototype for demonstration, so don't rely on it in a real emergency. In India, call **112**.

## Features
- **Installable app (PWA)**: add it to your phone's home screen or install it on a laptop, and it opens in its own window
- **Works offline** after the first visit
- **Phone**: the app fills the whole screen, with room for notches and home bars
- **Laptop/desktop**: the app shows in a phone frame next to a side panel for jumping between screens

## Your data
- Accounts, trusted contacts, history and settings are saved in this browser (`localStorage`), so they don't sync between devices
- Location comes from the browser's GPS and is shown on an OpenStreetMap view

## Run it
Open the live site: https://sheild360-nine.vercel.app, or open `index.html` in any browser.

## Install
- **Android (Chrome):** tap **Install** on the banner, or ⋮ menu → *Install app*
- **iPhone (Safari):** Share → *Add to Home Screen*
- **Laptop (Chrome/Edge):** click **Install app** in the side panel, or the install icon in the address bar

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` | App name, icons and colours for installing |
| `sw.js` | Service worker for offline support |
| `icons/` | App icons and the share preview image (`og-image.jpg`) |
