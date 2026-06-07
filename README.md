[README.md](https://github.com/user-attachments/files/28686415/README.md)
# Risk Register

A self-contained HTML risk register with EMV-based prioritisation, mitigation tracking, and a built-in methodology guide — no server, no dependencies, just open the file.

## What it is

A single HTML file you can open in any browser and use immediately. All data is saved automatically in your browser's local storage. Designed for project managers who want a structured, lightweight tool without a SaaS subscription or a backend.

## Features

**Register**
- Log threats and opportunities with probability, consequence level, owner, category, and status
- Five named consequence tiers with configurable monetary ranges (Negligible → Critical)
- Expected Monetary Value (EMV) calculated automatically: `probability × consequence midpoint`
- Sort by EMV, probability, name, or type — default is EMV descending
- Filter by type, status, or free-text search
- Card view and list view

**Risk matrix**
- Visual 5×5 probability × consequence grid, separate for threats and opportunities
- Colour-coded cells by risk score; click any dot to open the risk
- Updates live as you adjust sliders in the detail panel

**Mitigation tasks**
- Add tasks to any risk directly from the detail panel
- All tasks view: full table across all risks, showing which risk each task belongs to, with parent risk EMV for prioritisation
- Check tasks off from any view

**Focus list**
- Bookmark any risk with a single click (☆/★)
- Focused risks appear in a dedicated view with full detail and inline task checkboxes
- Sidebar badge shows count of bookmarked risks

**Guide & Settings**
- Configurable currency symbol (USD, EUR, GBP, NOK, JPY, or custom)
- Editable consequence tier ranges — midpoints auto-calculate and cascade through all EMV figures
- Export data to a timestamped `.json` file
- Import a backup `.json` to restore or transfer data
- Built-in methodology reference covering risk concepts, EMV, and tips for use

## Getting started

1. Download `risk-register.html`
2. Open it in Chrome, Firefox, Edge, or Safari
3. Click **Add risk** to get started

No installation, no internet connection required after the first load (fonts and icons load from CDN on first open — after that the tool works offline if you have them cached).

## Data & persistence

Data is saved automatically to browser local storage on every change. To avoid data loss:

- Keep the file in the same location on your computer
- Use the same browser each time
- **Export a JSON backup regularly** via Guide & Settings → Export data

If you move the file or switch browsers, import your last export to restore your data.

## Customisation

Open Guide & Settings to:
- Change the currency symbol (display only — no data is modified)
- Adjust the monetary bounds of each consequence tier to match your project scale
- All EMV figures update instantly across the entire register

## Built with

- Vanilla HTML, CSS, and JavaScript — zero frameworks, zero build steps
- [Lora](https://fonts.google.com/specimen/Lora) and [Source Sans 3](https://fonts.google.com/specimen/Source+Sans+3) (Google Fonts)
- [Tabler Icons](https://tabler.io/icons)

## License

MIT
