# Payment Methods Overview Dashboard

# Overview
The Overview Dashboard is the landing screen of the Payment Methods Admin. It lists every payment method that the platform has integrated, grouped by PSP, and acts as the single entry point that a backoffice user opens to find, review, and step into the configuration of any individual method.

# Design
[Image Placeholder]
[Figma Link]
[Prototype Link — https://payment-methods-overview-v2.vercel.app]

> **Note on segments:** This screen inherits the global rule used across the Payment Methods Admin — every segment shown anywhere in the admin (filters, tooltips, derived labels) is read live from the central Segmentation Engine. The Overview itself does not display segments in v1.

> **Note on display title and icons:** A method's **display title, display icon, and trust icon** are not managed in this admin. They are owned by a separate **Payments CMS area** that holds the curated list of payments, where naming and imagery are edited. The Overview reads these values from the CMS and shows them read-only.

# Requirements

**Page anatomy**
* Backoffice users should see the Overview Dashboard as the default screen when entering the Payment Methods Admin.
* Backoffice users should see all integrated methods grouped under collapsible **PSP sections**, ordered alphabetically by PSP name.
* Backoffice users should see a header strip containing a global search box, filter chips, a total count of methods, and a "Last synced" indicator.
* Backoffice users should be able to click any method row to open that method's detail screen on the General tab.
* The system should not offer a "Create new method" action on this screen — new methods only appear here after the engineering team integrates them on the backend.

**How methods reach this screen (catalog sync)**
* The system should receive method updates automatically from the backend catalog and apply additions, edits, and removals to the list without requiring the operator to refresh.
* The system should show a "Last synced HH:MM" indicator in the header and turn it amber when the automatic update channel is unhealthy.
* Backoffice users should be able to click a manual **Resync** button as a fallback when they suspect the list is out of date.

**Unconfigured methods (new from the backend, never saved by an operator)**
* The system should mark every newly integrated method that has never been saved by an operator with an amber **"Unconfigured"** pill.
* The system should keep Unconfigured methods **hidden from the cashier** until an operator opens the detail page and saves the General tab at least once.
* Backoffice users should see a banner at the top of the page reading "X methods need configuration" whenever at least one Unconfigured method exists; clicking the banner should filter the list down to those methods.

**Methods that disappear from the backend catalog**
* The system should remove a method from the Overview as soon as the backend reports it is no longer integrated, and the cashier should stop offering it on the next render.

**Deposit vs. withdrawal indicators**
* Backoffice users should see two independent indicators on every row: **Deposits enabled** and **Withdrawals enabled**, each rendered as a check mark or a cross.

**Search and filters**
* Backoffice users should be able to type into a single search box that matches against the method's display title, internal name, PSP, and supported currency codes.
* Backoffice users should see filter chips for **Status**, **PSP**, **Direction**, **Country**, and **Orchestration**, visually communicating that filtering will exist; in v1 only the search box and the unconfigured-banner are wired up — the chip popovers are placeholders for v2.
* Backoffice users should be able to click a single **Clear all** action to reset the search box.

**What each row shows**
* Backoffice users should see, on every row: the method's **display title**, **internal name**, **PSP** (also used as the section header), **supported currencies** shown as small chips, **Deposits enabled**, **Withdrawals enabled**, **status pill**, an **Orchestration-enabled badge** when applicable, and **last modified** (a relative time, e.g. "2h ago").
* The system should not show column-header sort arrows in v1.
* The system should not offer bulk actions in v1 — no row checkboxes, no bulk-action bar.

**Permissions**
* The system should treat every authenticated admin user as a single editor role in v1, with no view-only role and no audit log.

**Empty and error states**
* Backoffice users should see a "Waiting on backend integrations" empty hero when the catalog returns zero methods.
* Backoffice users should see a red banner at the top of the page when the catalog cannot be reached; the last cached version of the list should still be rendered below the banner, and the Resync button should be highlighted.

---

**Search and filter bar — field rules** *(in v1 only the Search row and the Status chip — driven by the unconfigured banner — are wired up; the rest is the v2 contract)*
| **Field** | **Type** | **Validation Rule** | **Error message** | **Notes** |
| :--- | :--- | :--- | :--- | :--- |
| Search | Text | Optional, up to 100 characters | "Search query too long" | Matches against title, internal name, PSP, and currency |
| Status filter | Multi-select chip | Optional; values limited to Active / Paused / Hidden / Unconfigured | — | v1 driver: the "needs configuration" banner |
| PSP filter | Multi-select chip | Optional; each selected PSP must still exist in the catalog | "{provider} is no longer in catalog" | v2 |
| Direction filter | Multi-select chip | Optional; any combination of Deposits / Withdrawals | — | v2 |
| Country filter | Searchable multi-select (full country name) | Optional; each country must be active in the country catalog | "{country} is no longer available" | v2 — full names, not 2-letter codes |
| Orchestration filter | Toggle | Optional; one of Enabled / Disabled / Any | — | v2 |

**Information read from upstream systems (read-only inside this admin)**
| **Field** | **Type** | **Validation Rule** | **Error message** | **Notes** |
| :--- | :--- | :--- | :--- | :--- |
| Internal name | Text | Required; unique across the catalog; 1-64 characters | "Internal name missing or invalid" | From: Backend catalog. Used by the system to identify the method everywhere |
| Display title | Text | Required; 1-100 characters | "Display title required" | From: Payments CMS. Operators and players see the CMS-curated title |
| Display icon | Image | Optional | — | From: Payments CMS. Shown on the row when present |
| Trust icon | Image | Optional | — | From: Payments CMS. Shown alongside the method name where applicable |
| PSP | Predefined list | Required; must match a known PSP | "Unknown PSP `{name}`" | From: Backend catalog. Drives the section a method appears in |
| Supported currencies | List of 3-letter codes | Required; at least one entry | "At least one currency required" | From: Backend catalog. Shown as small chips on the row |
| Deposits enabled | Yes / No | Required | — | From: Backend catalog. Indicator on the row |
| Withdrawals enabled | Yes / No | Required | — | From: Backend catalog. Indicator on the row |
| Last updated | Timestamp | Required | "Invalid last-updated value" | From: Backend catalog. Drives the "last modified" column |

# User Flows

## Main Flows

### Land on the Overview and find a method
1. Backoffice user opens the Payment Methods Admin
2. The system loads the Overview Dashboard as the default screen
3. Backoffice user sees the methods grouped under PSP sections, ordered alphabetically by PSP
4. Backoffice user types "praxis" into the search box; the list narrows to the Praxis section
5. Backoffice user clicks the Visa / MC row inside Praxis and is taken to that method's detail page on the General tab

### Configure a newly integrated method (Unconfigured → live)
1. Backoffice user sees a banner reading "3 methods need configuration" at the top of the Overview
2. Backoffice user clicks the banner; the list filters to the Unconfigured rows
3. Backoffice user clicks a row to open the new method's detail page
4. Backoffice user reviews the catalog-owned fields (internal name, display title, PSP, currencies, deposit and withdrawal flags) on the General tab
5. Backoffice user sets country availability, schedule, limits, and (optionally) orchestration
6. Backoffice user clicks Save; the system flips the row's status from Unconfigured to Active and the method becomes visible in the cashier

## Side Flows

* **Automatic update channel goes down:** the "Last synced" indicator turns amber, a tooltip explains, the Resync button becomes the recommended action, and the previously fetched list stays on screen.
* **Operator clicks Resync while the channel is healthy:** the button shows a spinner for the round-trip and a toast confirms "Up to date" with no row changes.
* **Catalog cannot be reached on first load:** the empty-state banner is shown with a Resync button and no list is rendered.
* **Backend flips "Deposits enabled" from true to false on a live method:** the system updates the row's deposit indicator and reflects the change in the cashier on the next render; no explicit notification is sent to the operator in v1.
* **Backend reports an empty currency list for a method:** the row shows a red warning chip reading "No currencies declared"; the system treats the method as Unconfigured-equivalent and keeps it hidden in the cashier.
* **A method is Unconfigured and the operator has the Status filter set to "Active":** Unconfigured methods are excluded from the filtered results, but the top-of-page banner still shows the unconfigured count.
* **Operator edits a method in another browser tab while the Overview is open:** the row refreshes inline on the next automatic update; no full-page reload is needed.

# Appendix

## Decisions Log

1. **Method creation lives on the backend, not in this admin** — the Overview never offers a "Create new method" action; methods appear only after the engineering team integrates them.
   *Rationale: removing the action prevents operators from creating orphan rows that the cashier cannot route to, since a working integration is a prerequisite.*
2. **Single editor role in v1** — every authenticated admin user can edit; there is no separate view-only role and no audit log.
   *Rationale: keeps v1 lean; an audit trail is a known follow-up but not blocking for the first rollout.*
3. **Methods that disappear from the backend simply disappear from the Overview** — there is no soft-archive, no read-only review mode, and no 30-day grace window inside this admin; the cashier removes the method immediately on backend deletion.
   *Rationale: the original 30-day archive added meaningful complexity (countdown pill, read-only mode, auto-purge job, ownership question) for a use case operators can resolve by asking engineering. Cut for MVP.*
4. **Two independent indicators for deposits and withdrawals** — the row always shows them as two separate check / cross indicators, never as a single combined label.
   *Rationale: a method can support one direction and not the other, and combining them hides that.*
5. **The Overview is read-only at the row level** — no bulk actions, no column-sort arrows in v1; the operator opens one method at a time.
6. **Filter chips for PSP, Direction, Country, and Orchestration are placeholders in v1** — they are visually present but the popovers are not wired up; only the search box and the unconfigured-banner narrow the list this iteration.
   *Rationale: locks the visual layout of the filter bar ahead of the popover work, so adding the popovers in v2 is purely a behaviour change.*
7. **No persisted search / filter state in v1** — the search box and any active filters reset on every visit; nothing is saved per user or per browser.
   *Rationale: removes a side-flow about private browsing and an engineering surface for negligible operator value at MVP.*
8. **Display title, display icon, and trust icon come from the Payments CMS** — they are not edited in this admin; the Overview only displays them.
   *Rationale: keeps presentation curation in one place and avoids duplicating an editor here.*
9. **Country availability is fully operator-curated in MVP — no backend compliance cap** — the payment manager picks countries freely from the global country catalog; the system does not enforce a PSP-licensed-countries list.
   *Rationale: cuts MVP complexity (no upstream cap to read, validate, or visualise). The accepted worst case is that a player picks a method in a country where the PSP does not process — the PSP's hosted page rejects the transaction there. The payment manager is responsible for keeping the country list compliant.*

## Out of Scope

* Bulk row actions (checkboxes, bulk-action bar) — reserved for a later iteration.
* Column-header sort controls — reserved for a later iteration.
* A view-only role and a formal audit log — reserved for a later iteration.
* Filter popovers for PSP, Direction, Country, and Orchestration — wired up in v2 alongside the live filter logic.
* A migration path when a backend method is renamed — handled outside this admin in v1; a renamed method always appears as new + the previous one disappears.
* A soft-archive / read-only review mode for methods removed upstream — methods that disappear from the catalog simply disappear from the list.
* "Last modified by {email}" attribution on the row — re-introduce alongside the proper audit log.
* Persisting search and filter state per user / per browser — reserved for a later iteration.
* Surfacing the sandbox / test flag — handled on the per-method detail page, not on this screen.
* Backend-enforced compliance cap on the country list — out of MVP; the payment manager curates the country list and accepts that an out-of-region player will be rejected by the PSP's hosted page.
* Editing display title, display icon, or trust icon inside this admin — done in the Payments CMS.
* The Cashier Simulator and the per-method admin screens — covered by their own PRDs.

---

### [REQUIRES PM INPUT]

* **Automatic update channel contract** — confirm the format the backend sends, the retry behaviour, and how the admin authenticates against it; does the admin receive whole-catalog snapshots or per-method changes?
* **Payments CMS contract** — confirm where this admin reads display title, display icon, and trust icon from, and whether the CMS publishes its own update channel.
* **Slug rename strategy** — when a PSP renames an integration upstream, is there a supported way to carry the operator's configuration across, or do we always treat it as deprecation plus a new method?
* **Non-uniform PSP hierarchies — design implications** — PSPs are not uniformly shaped: some (Rillpay) fan out into open banking + many banks, plus Google Pay, plus Apple Pay; others (Siquro, Hutch) may carry their own mix of cards / wallets / APMs / crypto; others have a single method with no sub-level. This raises four open questions that affect routing and UX:
    1. Should the per-method admin support nested sub-methods (per-bank limits, per-bank schedule), or is sub-method configuration purely a presentation concern handled by the CMS?
    2. Does the orchestration fallback chain target methods or sub-methods? E.g. "if Visa via Praxis fails, fall back to NatWest via Rillpay Open Banking" — real fallback or only "fall back to the parent open banking method"?
    3. How do affiliate-bypass routing rules address sub-methods — same rule applies to all banks under an open banking integration, or per-bank overrides?
    4. Do we need a single sub-methods abstraction that generalises beyond banks (wallets, APMs, crypto rails) so that the data model is uniform across PSPs?
