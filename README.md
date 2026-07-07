# Spark Estimator

A mobile-first field repair estimation application built for the Spark Equity Group Developer Challenge.

Designed for contractors, inspectors, and acquisition teams, Spark Estimator enables rapid property inspections, repair-cost estimation, and investment analysis entirely within a single offline-capable HTML application.

---

## Highlights

- Mobile-first interface optimized for field inspections
- Works completely offline
- Single-file deployment (`index.html`)
- 108 repair items organized into 5 categories and 22 inspection groups
- Live repair estimate updates
- Property Health Score (0–100)
- Deal Quality Score with ROI, repair ratio, projected profit, and risk analysis
- Inspection progress tracker with completion guidance
- Photo evidence attached directly to repair items
- Multiple property management
- Custom repair items
- Price overrides
- Budget tracking
- One-click ZIP export including estimate CSV and inspection photos

---

## Running

Simply open `index.html` in any modern browser.

No installation.

No build process.

No dependencies.

For mobile use, select **Add to Home Screen**.

---

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- LocalStorage
- JSZip

---

## Security

- User input is HTML escaped
- CSV exports are protected against spreadsheet formula injection
- All project data remains on the user's device
- Graceful fallback when JSZip is unavailable

---

## Browser Support

Tested on:

- Chrome
- Safari
- Edge

Responsive layouts verified at:

- 360px
- 412px
- 1440px

Supports Reduced Motion accessibility preferences.

---

## Project Structure

```
index.html
README.md
SUBMISSION.md
```

---

Created for the Spark Equity Group Developer Challenge.
