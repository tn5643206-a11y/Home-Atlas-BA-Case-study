# Problem Scope, Assumptions & Constraints

> **Context:** Sanitized BA case study for the **Home Atlas Interior Product Recommendation Mini App** (10-week BA internship, Oct 2026 – Dec 2026).

---

## 1. Problem Statement
Customers choosing interior furniture often struggle to translate aesthetic preferences and budget limits into cohesive combos or individual items. Without a guided intake and customization flow, inquiries require repetitive manual clarification before consultation.

## 2. Product Objective
Standardize customer needs into structured criteria, surface ranked combo/item recommendations, allow safe combo customization with live pricing, capture an immutable snapshot upon inquiry submission, and maintain clean master data for operations.

## 3. Scope Summary (Phase 1 / MVP)

### In Scope
- **HA-1 (Needs Assessment):** Select room type, area range or custom area, interior style(s), and budget range or custom budget; persist temporary session state across reloads.
- **HA-2 (Recommendations):** Match and rank combos/single items; toggle `Combo` / `Single Item` view; view item details; save/unsave favorites (auth prompted on save).
- **HA-3 (Combo Customization):** Adjust quantities within stock limits, add single items with filtering/sorting, recalculate total price immediately, and save latest draft to Favorites.
- **HA-4 (Consultation & Experience Booking):** Prefill contact info when logged in, submit contact details + immutable plan snapshot, prevent duplicate submissions on retry, and surface records to authorized staff.
- **HA-5 (Admin Data Management):** Manage parent categories, interior attributes, products (single & bulk `.xlsx`/`.csv` import), concepts, and 3-tier recommendation priority.

### Out of Scope (Deferred / External)
- Full order checkout, payment processing, warehouse stock reservation/deduction, and price locks.
- Automated sales/consultant assignment, external CRM/Zalo/email integrations, and automatic appointment confirmation.
- Complex multi-tier RBAC or rebuilding platform authentication flows.
- Hard-deleting catalog records that are already referenced by submitted snapshots.

## 4. Key Assumptions & Constraints
- **Guest Access:** Browsing, customizing, and submitting consultation requests work without mandatory login; authentication is triggered on save/favorite actions where required.
- **Null Preservation:** Missing area or budget remains `Null` across handoffs and is never auto-converted to `0`.
- **Session Isolation:** Combo edits operate on a session copy; master Admin combos are never mutated.
