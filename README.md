# FreshTrack – Food Waste Reduction and Expiry Management System

A simple website to track food products, highlight items that are close to expiry and show reminders, so food is used before it goes to waste.

**Community Project – Review 1**
Department of Computer Science and Engineering, CITNC

## Team
- Likhitha K – 1AJ25CS060
- Namitha M – 1AJ25CS075
- Rathika BN – 1AJ25CS096
- Ranjita UM – 1AJ25CS094

**Guide:** Krishna Reddy, Asst Prof, Dept of CSE
**Co-Guide:** Pushpa, Asst Prof, Dept of CSE

## Problem Statement
People often forget the expiry dates of food products stored at home. Without tracking and timely reminders, usable food gets wasted.

## Features
- **Digital inventory** – store product name, category, quantity and expiry date.
- **Status indicators** – items are marked Fresh, Near expiry or Expired with colours.
- **Reminders** – the dashboard lists items nearing expiry (reminder days can be set per product).
- **Summary view** – counts of saved, fresh, near-expiry and expired items, plus a "Use first" list.
- Search, category filter, sorting, "Mark used" and "Remove" options.
- Light and dark mode support.

## Technologies
HTML, CSS and JavaScript (no frameworks). Data is saved in the browser using `localStorage`.

## Project Structure
```
freshtrack/
├── index.html   # page structure
├── style.css    # styling
├── script.js    # logic (add, status, reminders, filters)
└── README.md
```

## How to Run
1. Download or clone this repository.
2. Open `index.html` in any web browser.
3. Click **Load sample data** to try it quickly.

## Host on GitHub Pages
1. Push the files to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Branch**, select `main` and `/ (root)`, then **Save**.
4. Your site will be live at `https://<your-username>.github.io/<repo-name>/`.

## Future Scope
- Email or phone notifications
- Barcode scanning
- Recipe suggestions for near-expiry items
