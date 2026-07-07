# Spark Estimator — Submission Writeup

## 1. Most interesting design / UX decision

The application was designed around the workflow of an acquisition specialist walking through a vacant property. Instead of navigating multiple pages or menus, the running repair estimate remains visible throughout the inspection while repairs are grouped according to a natural inspection order. This minimizes navigation and allows users to immediately understand how each repair affects the overall project budget.

Measured repairs accept square footage while fixed repairs use steppers, reducing typing during inspections. Properties with multiple kitchens or bathrooms create independent room instances that maintain separate repair selections, pricing, photos, and scoring.

---

## 2. What is fragile or could be improved?

The application stores project data locally to remain completely offline. Browser storage limits mean very large inspection histories could eventually exceed LocalStorage capacity.

With additional development time I would migrate storage to IndexedDB, implement formatted Excel (.xlsx) export, and support cloud synchronization.

---

## 3. Creative additions beyond the requirements

Additional features include:

- Property Health Score
- Deal Quality Score
- Inspection Guidance
- Multiple property management
- Photo documentation
- Live budget tracking
- Confidence indicators
- ZIP export including photos

These features were added to create a practical field inspection tool rather than only a repair calculator.

---

## 4. What I would build with two more days

- Native Excel (.xlsx) export
- PDF estimate reports
- Cloud synchronization
- AI-assisted repair suggestions from photos
- Team collaboration
- Historical analytics

---

## Technical Implementation

The application is built as a single HTML file using HTML, CSS, and Vanilla JavaScript.

Features include:

- Offline-first architecture
- Responsive mobile interface
- LocalStorage persistence
- Dynamic room instances
- HTML escaping
- CSV formula injection protection
- Graceful fallbacks
- Progressive Web App support
