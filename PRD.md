# Payment Methods Overview Dashboard

# Overview
Entry-point screen for the Payment Methods Admin. Lists every method onboarded by the backend catalog, grouped by PSP provider, with status, slug, currencies, deposit / withdrawal flags, last-modified, and an Orchestration-enabled badge per row. Click a row to open the per-method configuration screen.

# Design
[Image Placeholder]
[Figma Link]

> **Note on segments:** Inherits the global rule — every segment surfaced anywhere in this admin (filters, tooltips, derived signals) is fetched live from the central Segmentation Engine.

# Requirements

**Page anatomy**
* Backoffice users should see the Overview Dashboard as the default landing page when entering the Payment Methods Admin.
* Backoffice users should see all integrated methods grouped under collapsible **PSP provider sections**, ordered alphabetically by provider name.
* Backoffice users should see a header strip with: global search box, filter chips, total method count, and a "Last synced" timestamp.
* Backoffice users should be able to click any method row to navigate directly into that method's detail screen on the General tab.
* The system should NOT expose a "+ New method" action on this screen — method creation is dev-side via the backend catalog.

**Catalog sync (backend→admin contract)**
* The system should subscribe to a **push webhook (or SSE channel) from the backend catalog** and apply catalog changes (additions, edits, removals) to the list in near real time.
* The system should display a "Last synced HH:MM" indicator in the header and turn it amber if the connection drops.
* Backoffice users should be able to click a manual "Resync" action as a fallback if the push channel is suspected unhealthy.
* The system should treat the following fields as **catalog-owned and read-only** in the admin: `slug`, `title`, `paysystem` (PSP), `currencies`, `test_mode`, `deposit_allowed`, `withdrawal_allowed`, plus any capability flags (licensed countries, supported segments).
* The system should treat the following fields as **operator-owned and editable**: status, schedule, routing rules, limits, orchestration, country whitelist / blacklist, display order, icon override.

**Unconfigured methods (new backend integration, no operator save yet)**
* The system should mark every backend-onboarded method that has never been saved by an operator with an amber **"Unconfigured"** pill on the row.
* The system should keep Unconfigured methods **hidden from the cashier** until an operator opens the detail page and saves the General tab at least once.
* Backoffice users should see a top-of-page banner "X methods need configuration" whenever the count of Unconfigured methods is greater than zero, linking to a filtered view.

**De-listed methods (backend removes a method from the catalog)**
* The system should mark a removed method with a red **"Deprecated upstream"** pill and a soft-archive countdown ("Purges in N days").
* The system should keep the method's operator config in read-only review mode for **30 days**, then auto-purge it.
* Backoffice users should be able to click into a deprecated method to inspect its archived config but should not be able to edit it.
* The system should also de-list the method from the cashier immediately on catalog removal (regardless of the 30-day admin archive).

**Direction model**
* Backoffice users should see two independent indicators per row: **Deposit allowed** and **Withdrawal allowed**, each rendered as a check / cross.
* The system should treat these as two backend-owned booleans (not a single tri-state) and mirror the backend catalog values exactly.

**Filters & search**
* Backoffice users should be able to type into a single search box that matches across name, internal slug, PSP, and supported currency code.
* Backoffice users should be able to filter the list by status (Active / Paused / Hidden / Unconfigured / Deprecated upstream), provider (multi-select), direction (deposit / withdrawal), country (searchable full names), and orchestration enabled / disabled.
* The system should persist filter and search state per user in browser localStorage and restore it on return.
* Backoffice users should be able to click a single "Clear all" action to reset filters back to defaults.

**Per-row columns**
* Backoffice users should see, for each method row: **Title** (display name), **Internal slug**, **PSP** (also used as section header), **Currencies** (comma chip list, e.g. `EUR, GBP, NOK`), **Deposit allowed** (check / cross), **Withdrawal allowed** (check / cross), **Status pill**, **Orchestration-enabled badge** (when applicable), **Last modified** (relative time + user email).
* The system should NOT render the column-header sort controls (no `↑↓` sort toggles).
* The system should NOT expose multi-row bulk actions in v1 (no row checkboxes, no bulk action bar).

**Permissions**
* The system should treat every authenticated admin as a single editor role in v1 (no view-only role, no audit log).
* Backoffice users should see "Last modified by {email}" on each row even though there is no formal audit trail — the field is read from the row's most recent update metadata.

**Empty / error states**
* Backoffice users should see a "Waiting on backend integrations" empty hero when the catalog returns zero methods.
* Backoffice users should see "0 matching" inside a collapsed section instead of the section disappearing when filters narrow it down.
* Backoffice users should see a red top-of-page banner if the catalog fetch / webhook is unavailable, with last-known cache rendered below and a Resync action.

**Performance**
* The system should virtualise the list when total methods exceed 200 rows.
* The system should pre-compute row-level signals (Orchestration-enabled, Last modified) at fetch time and not on every render.

---

**Header / Filter Bar Validations**
| **Field** | **Type** | **Validation Rule** | **Error message** | **Notes** |
| :--- | :--- | :--- | :--- | :--- |
| Search | Text | Optional, max 100 chars | "Search query too long" | Matches across title, slug, PSP, currency |
| Status filter | Multi-select chip | Optional; values must be one of Active / Paused / Hidden / Unconfigured / Deprecated upstream | — | — |
| Provider filter | Multi-select chip | Optional; each provider must exist in catalog | "{provider} is no longer in catalog" | Stale chip auto-removed on next sync |
| Direction filter | Multi-select chip | Optional; one or both of Deposit / Withdrawal | — | Filters on the two backend booleans |
| Country filter | Searchable multi-select (full name) | Optional; each country must be Active in country catalog | "{country} is no longer available" | Full names, not ISO codes |
| Orchestration filter | Toggle | Optional; enabled / disabled / any | — | — |

**Catalog Payload Contract (backend → admin)**
| **Field** | **Type** | **Validation Rule** | **Error message** | **Notes** |
| :--- | :--- | :--- | :--- | :--- |
| `slug` | String | Required, unique, snake_case, 1-64 chars | "Slug missing or invalid" | Catalog-owned; primary key |
| `title` | String | Required, 1-100 chars | "Title required" | Catalog-owned; display name |
| `paysystem` | String | Required, must match a known PSP | "Unknown PSP `{paysystem}`" | Catalog-owned; drives section grouping |
| `currencies` | Array of ISO-4217 strings | Required, ≥1 entry, each 3-letter ISO code | "At least one currency required" | Catalog-owned |
| `deposit_allowed` | Boolean | Required | — | Catalog-owned |
| `withdrawal_allowed` | Boolean | Required | — | Catalog-owned |
| `test_mode` | Boolean | Required | — | Catalog-owned; surfaced on detail page (not on list row in v1) |
| `licensed_countries` | Array of full country names | Optional, each in country catalog | "{country} not in catalog" | Catalog-owned; caps the operator-editable country list |
| `updated_at` | ISO 8601 timestamp | Required | "Invalid updated_at" | Drives "Last modified" |
| `updated_by` | Email string | Optional | — | Empty when the change came from backend, not an operator |

**Row-Level Computed Signals**
| **Field** | **Type** | **Validation Rule** | **Error message** | **Notes** |
| :--- | :--- | :--- | :--- | :--- |
| Configuration state | Derived | Required, one of Active / Paused / Hidden / Unconfigured / Deprecated upstream | — | Derived from operator-saved status + catalog presence |
| Orchestration-enabled badge | Derived boolean | Optional; shown only when method's `orchestration.enabled === true` | — | Computed at fetch time |
| Last modified | Derived | Required (always shown) | — | Relative time — prefer `updated_by` if present, else "system" |

# User Flows

## Main Flows

### Land on the Overview and find a method
1. Backoffice user opens the Payment Methods Admin
2. The system loads the Overview Dashboard as the default screen
3. Backoffice user sees the methods grouped under PSP sections, alphabetical by provider
4. Backoffice user types "praxis" into the search box; the list narrows to the Praxis section
5. Backoffice user clicks the row for `praxis_hpf` (Visa/MC) and is taken to the method's detail page on the General tab

### Configure a newly-integrated method (Unconfigured → live)
1. Backoffice user sees a banner "3 methods need configuration" at the top of the Overview
2. Backoffice user clicks the banner; the list filters to Unconfigured rows
3. Backoffice user clicks the row for the new method
4. Backoffice user reviews the catalog-owned fields (slug, title, PSP, currencies, deposit / withdrawal flags) on the General tab
5. Backoffice user sets country whitelist, schedule, limits, and (optionally) orchestration
6. Backoffice user clicks Save; the system flips the row's status from Unconfigured to Active and the method becomes visible in the cashier

### Filter by PSP, status, and country
1. Backoffice user opens the Overview
2. Backoffice user clicks the Provider filter chip and selects "Praxis" and "Rillpay"
3. Backoffice user clicks the Status filter chip and selects "Active"
4. Backoffice user types "Germany" into the country filter and selects it
5. The list narrows to active methods from Praxis or Rillpay licensed for Germany
6. Backoffice user clicks "Clear all" to reset

### Recognise and inspect a deprecated method
1. Backoffice user sees a row with a red "Deprecated upstream — purges in 12 days" pill
2. Backoffice user clicks the row; method detail opens in read-only review mode
3. Backoffice user inspects the archived config to confirm there is nothing salvageable
4. Backoffice user takes no action; the system auto-purges the row on day 30

## Side Flows

* **Webhook connection drops:** the "Last synced" timestamp turns amber and a tooltip explains; the Resync button becomes the recommended action; previously fetched list is rendered from cache
* **Manual Resync clicked while sync is healthy:** the button shows a spinner for the duration of the round-trip; toast confirms "Up to date" with no row changes
* **Catalog fetch fails entirely on first load:** empty-state banner with Resync action; no list rendered
* **Backend renames a slug:** the system treats it as a new method (Unconfigured) plus a deprecation of the old slug; operator must reconfigure (out-of-band migration if data should carry over)
* **Backend changes `deposit_allowed` from true to false on a live method:** the system flips the row's Deposit indicator and reflects it in the cashier on next render; operator is not notified explicitly in v1
* **Catalog drops `currencies` to empty:** the row shows a red warning chip "No currencies declared"; method is treated as Unconfigured-blocking and hidden in cashier
* **Method is Unconfigured + filter "Status = Active" is on:** Unconfigured methods are excluded from results; banner still shows the unconfigured count above the filtered list
* **Operator opens Overview while signed in on another tab and the other tab edits a method:** localStorage broadcast / next webhook event refreshes the row inline; no full-page reload
* **More than 200 methods in catalog:** list virtualises; section headers remain sticky while scrolling within a provider
* **Empty filter result inside a non-empty section:** the section header still renders with "0 matching" instead of being hidden
* **Network blocks localStorage (private mode):** filter state is held in memory for the session only; UX is otherwise unchanged

---

### [REQUIRES PM INPUT]

* **Webhook contract** — confirm payload format, retry semantics, and authentication for the backend→admin push channel; do we receive whole-catalog snapshots or per-method deltas?
* **30-day archive owner** — is the deprecated-method archive stored in this admin or in the backend? Where does the 30-day purge run?
* **Last-modified metadata** — confirm whether the backend supplies `updated_by` for catalog-owned changes (likely "system") versus operator edits (an email), and whether the field is always present
* **`licensed_countries` capability cap** — confirm whether the backend's `licensed_countries` array hard-caps the operator's editable country list (i.e. operator can only enable a subset) or is advisory only
* **Slug rename strategy** — if a PSP renames an integration upstream, do we have a migration path to carry operator config across, or is it always treated as deprecation + new method?
