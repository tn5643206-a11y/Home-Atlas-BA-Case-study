# Backlog Sample — User Stories & Acceptance Criteria
---

## HA1-01 | Capture & Validate Interior Needs
**As a** guest customer, **I want to** select room type, area, style(s), and budget and keep my inputs after refresh, **so that** I can pass accurate criteria to recommendations without re-entering data.

**Acceptance Criteria**
- Given I select mandatory fields (room, style) and leave area/budget blank, when I confirm, then criteria pass to HA-2 preserving `Null` values.
- Given I refresh the page (`F5`) during intake, when the app reloads, then temporary selections remain intact.

## HA2-01 | Switch Mode View & Save Favorites on Demand
**As a** customer, **I want to** toggle between `Combo` and `Single Item` views and only be prompted to log in when saving to Favorites, **so that** I can explore options without friction.

**Acceptance Criteria**
- Given I open recommendations, when results load, then `Combo` is selected by default and budget soft-cap rules apply.
- Given I am a guest and click `Save to Favorites`, when auth completes, then the item is saved and I return to the same detail view and scroll context.

## HA3-01 | Customize Combo Quantities & Live Total
**As a** customer, **I want to** adjust item quantities up to stock limits and add single items with immediate price recalculation, **so that** I can tailor a combo without mutating the original catalog combo.

**Acceptance Criteria**
- Given an item reaches available stock, when I view controls, then the increment action is disabled and no budget-exceeded warning is shown.
- Given I save a customized combo to Favorites repeatedly, when persistence succeeds, then the latest version updates without creating duplicates.

## HA4-01 | Idempotent Consultation Request with Snapshot
**As a** customer, **I want to** submit my contact info with a snapshot of my active HA-3 plan and retry safely after network errors, **so that** my inquiry is recorded once with accurate details.

**Acceptance Criteria**
- Given a network timeout occurs after commit, when I retry with the same submission ID, then no duplicate inquiry is created and the existing request ID is returned.
- Given submission succeeds, when the confirmation screen renders, then it shows the request ID and `Received` status (noting it is not a confirmed appointment).

## HA5-01 | Atomic Bulk Product Import
**As an** Admin, **I want to** import products via `.xlsx`/`.csv` with row-level validation before saving, **so that** invalid rows cannot partially corrupt catalog data.

**Acceptance Criteria**
- Given an uploaded file contains one invalid row, when validation runs, then zero records are committed and row-level errors are reported for correction.
