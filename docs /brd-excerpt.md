# Business Requirements Document (BRD) — Summary Excerpt

---

## 1. Stakeholders & Roles

| Stakeholder | Role / Responsibility |
| :--- | :--- |
| **Customer (End-User)** | Submits interior needs, explores recommendations, customizes combos, and sends consultation/experience requests. |
| **Product Owner / Mentor** | Reviews flows, approves business rules, module boundaries, and open questions. |
| **BA Intern Team** | Elicits requirements, authors BPMN 2.0 & BRDs, manages Jira backlog, designs Figma flows, and runs UAT. |
| **Admin / Operations Staff** | Manages categories, attributes, product catalog (including bulk import), concepts, recommendation priority, and reviews submitted inquiries. |

---

## 2. Module Overview & Scope

| Module | Name | Core Objective | Key Boundary / Constraint |
| :--- | :--- | :--- | :--- |
| **HA-1** | Needs Assessment | Capture customer inputs (room type, area, style, budget) and validate before passing to HA-2. | Guest-friendly (no login); area & budget are optional (`Null` allowed). |
| **HA-2** | Product Recommendations | Match and rank combos/single products based on HA-1 criteria with `Combo` / `Single Item` Mode View. | Login required **only** when saving to Favorites. |
| **HA-3** | Combo Customization | Let users adjust item quantities, add extra items, see real-time total price, and save customized drafts. | Edits happen on a session copy; original Admin combo is never modified. |
| **HA-4** | Consultation & Experience Booking | Submit contact info + immutable snapshot of the active HA-3 plan to generate a request ID. | No login required; idempotent submission (retry does not create duplicates). |
| **HA-5** | Admin Data Management | Centralize CRUD for Categories, Attributes, Products (single & bulk `.xlsx/.csv` import), Concepts, and priority sorting. | Soft-deactivation only (no hard delete on referenced data). |

---

## 3. Core Business Rules (Selected Highlights)

- **RB-HA1-01 — Optional Fields & Null Handling:** Room type and interior style are mandatory; area and budget are optional. Empty area/budget values are passed as `Null` (never auto-converted to `0`). Temporary session state persists across page reloads (`F5`).
- **RB-HA2-01 — Budget Soft Cap (110%):** When a customer provides a budget range `A–B`, combo totals match `A ≤ Total ≤ 110% × B`. For a single target amount `N`, combos match `70% × N ≤ Total ≤ 110% × N`. No upper-cap filter is applied if budget is `Null`.
- **RB-HA2-02 — Style Matching (Union):** Items matching at least one selected style (1–3 styles) are displayed and ranked by highest number of matched styles first.
- **RB-HA3-01 — Stock-Capped Quantity & Real-Time Pricing:** Item quantity ranges from `0` (removes item) up to available stock. The `+` button disables at max stock. Total price recalculates immediately after every valid change with **no budget-exceeded warning**.
- **RB-HA3-02 — Session Draft & Latest Favorite:** Customizations run on a session copy. Saving to Favorites overwrites the latest customized version for that entry without duplicating records or altering the Admin master combo.
- **RB-HA4-01 — Immutable Plan Snapshot & Idempotency:** Each consultation request stores a fixed snapshot of room, budget, concept, items, quantities, and reference prices at submission time. A stable submission ID prevents duplicate records on double-clicks or network retries.
- **RB-HA4-02 — Status Honesty:** `Received` (`Đã tiếp nhận`) confirms database persistence only—not an automatically confirmed appointment or reserved stock.
- **RB-HA5-01 — All-or-Nothing Bulk Import:** `.xlsx`/`.csv` uploads validate every row prior to database commit. If even 1 row fails, the entire batch is rejected with row-level error details.
- **RB-HA5-02 — Soft Deactivation & 3-Tier Priority:** Referenced Categories, Attributes, Products, and Concepts use soft states (`Active / Inactive / Hidden`) to preserve HA-4 history. Recommendation priority is configured across Parent Category → Product (with Pin to Top) → Concept.

---

## 4. Key Non-Functional Requirements (NFRs)

- **Data Consistency:** Real-time HA-3 totals match line items; HA-4 snapshots remain immutable after catalog changes; HA-5 updates sync cleanly to HA-2/HA-3.
- **Performance Targets:**
  - HA-1: Reload/state restore `≤ 1s`; initial catalog load `≤ 1.5s`; validation & handoff to HA-2 `≤ 0.8s`.
  - HA-3: Recalculation/load time `≤ 3s` (confirmed by Mentor).
- **Reliability & Recovery:** Network/save failures preserve all user-entered form data, selections, and drag-and-drop ordering so users/admins can retry without data loss.
- **Access Control:** Admin views (HA-5 and HA-4 internal intake list) require authenticated accou
