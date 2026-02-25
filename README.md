# Henna Spell by Ahona — Static Website (3D / Realistic Feel)

This is a lightweight **static website** designed for **Henna Spell by Ahona** (Bajitpur) with a premium 3D-style look and realistic depth effects.

## Pages
- `index.html` — Home (hero + preview + booking)
- `gallery.html` — Full gallery + filters + lightbox
- `packages.html` — Packages & pricing
- `booking.html` — WhatsApp booking form
- `about.html` — About the artist
- `contact.html` — Contact + map
- `404.html` — Optional (for GitHub Pages)

## How to run
Just open `index.html` in your browser.

**Best**: use a local server (recommended for smooth navigation)
- VS Code → install **Live Server** → Right click `index.html` → “Open with Live Server”
- OR run:
  - Python: `python -m http.server 8000`

Then open: `http://localhost:8000`

## WhatsApp booking
The booking form opens WhatsApp with a pre-filled message.
Update the phone number inside: `assets/js/main.js` (variable `WHATSAPP_NUMBER`) if needed.

## Editing
- Colors & design: `assets/css/style.css`
- Text content: edit the HTML files
- Images: replace files inside `assets/images/` (keep file names or update references)

## Deploy
- GitHub Pages: upload everything to a repo, enable Pages.
- Netlify: drag-and-drop the folder.

Enjoy!
