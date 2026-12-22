# Prototype Notes — Interior Product Recommendation Mini App

This folder contains the consolidated interactive HTML prototype (`full-prototype-5-modules.html`) built to align stakeholders across all five modules before development and UAT.
---

## 1. Module Coverage

| Module | Flow Included in Prototype | Key Interactive States |
| :--- | :--- | :--- |
| **HA-1 — Needs Assessment** | Room type, area (preset/custom), interior style(s), and budget intake | Inline validation errors, session state preserved on reload (`F5`) |
| **HA-2 — Product Recommendations** | `Combo` / `Single Item` Mode View toggle, price sorting, and item detail modal | Style match tags, 110% budget soft cap, login prompt triggered only on Save to Favorites |
| **HA-3 — Combo Customization** | Quantity stepper (capped by stock), add single item drawer, filter/sort, and live total | Disabled `+` button at max stock, exit confirmation dialog (`Stay` / `Exit`), no budget-exceeded warning |
| **HA-4 — Consultation & Experience Booking** | Contact form with prefill (logged-in), plan summary snapshot, and submission feedback | Field-level validation, `Sending...` lock, retry without duplicate ID, `Received` status note |
| **HA-5 — Admin Data Management** | Parent categories, attributes, product list & bulk `.xlsx/.csv` import, concepts, priority order | Row-level import error report, soft deactivation toggles, 3-tier drag-and-drop priority |

---

## 2. How to View

- **Local preview (Recommended):** Download `full-prototype-5-modules.html` (or clone this repo) and open the file directly in any modern web browser (Chrome, Edge, Safari).
- **Live link (Optional):** If GitHub Pages is enabled for this repository, access the rendered page directly via your Pages URL instead of GitHub's raw code viewer.

---

## 3. Design & Review Notes

- **Language:** Original UI labels inside the prototype remain in Vietnamese to reflect the target users at Home Atlas; descriptions and documentation in this repo are written in English.
- **Purpose:** Used as a visual reference during Product Owner reviews and UAT walkthroughs to verify flows, edge cases, and business rules alongside the BRDs and BPMN 2.0 diagrams.
- **Known Limitations:** Backend persistence, live authentication, and real payment/inventory APIs are simulated with client-side mock data.
