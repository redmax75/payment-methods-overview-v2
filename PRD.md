# Payment Methods Overview Dashboard

# Overview
The Overview Dashboard is the landing screen of the Payment Methods Admin. It lists every payment method that the platform has integrated, grouped by PSP, and acts as the single entry point that a backoffice user opens to find, review, and step into the configuration of any individual method.

# Design
[Image Placeholder]
[Figma Link]
**Prototype:** [payment-methods-overview-v2.vercel.app](https://payment-methods-overview-v2.vercel.app)

> **Note on segments:** This screen inherits the global rule used across the Payment Methods Admin — every segment shown anywhere in the admin (filters, tooltips, derived labels) is read live from the central Segmentation Engine. The Overview itself does not display segments.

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
* Backoffice users should see filter chips for **Status**, **PSP**, **Direction**, and **Country**, visually communicating that filtering will exist; only the search box and the unconfigured-banner are wired up — the chip popovers are placeholders for a later iteration.
* Backoffice users should be able to click a single **Clear all** action to reset the search box.

**What each row shows**
* Backoffice users should see, on every row: the method's **display title**, **internal name**, **PSP** (also used as the section header), **supported currencies** shown as small chips, **Deposits enabled**, **Withdrawals enabled**, **status pill**, and **last modified** (a relative time, e.g. "2h ago").
* The system should not show column-header sort arrows.
* The system should not offer bulk actions — no row checkboxes, no bulk-action bar.

**Open banking — nested banks**
* Backoffice users should see open-banking methods carry an expandable list of the individual **banks** available under them; the method row shows a chevron and a bank-count chip (e.g. "7 BANKS").
* Backoffice users should be able to expand a method row to reveal one indented row per bank, each showing the bank's name, supported currencies, deposit and withdrawal indicators, status pill, and last-modified time.
* The system should auto-expand a method when a search query matches one of its bank names.
* Backoffice users should be able to click a bank row to open the parent method's detail page.

**Permissions**
* The system should treat every authenticated admin user as a single editor role, with no view-only role and no audit log.

**Empty and error states**
* Backoffice users should see a "Waiting on backend integrations" empty hero when the catalog returns zero methods.
* Backoffice users should see a red banner at the top of the page when the catalog cannot be reached; the last cached version of the list should still be rendered below the banner, and the Resync button should be highlighted.

---

**Search and filter bar — field rules** *(only the Search row and the Status chip — driven by the unconfigured banner — are wired up today; the rest is the future contract)*
| **Field** | **Type** | **Validation Rule** | **Error message** | **Notes** |
| :--- | :--- | :--- | :--- | :--- |
| Search | Text | Optional, up to 100 characters | "Search query too long" | Matches against title, internal name, PSP, and currency |
| Status filter | Multi-select chip | Optional; values limited to Active / Paused / Hidden / Unconfigured | — | Currently driven only by the "needs configuration" banner |
| PSP filter | Multi-select chip | Optional; each selected PSP must still exist in the catalog | "{provider} is no longer in catalog" | Placeholder |
| Direction filter | Multi-select chip | Optional; any combination of Deposits / Withdrawals | — | Placeholder |
| Country filter | Searchable multi-select (full country name) | Optional; each country must be active in the country catalog | "{country} is no longer available" | Placeholder — full names, not 2-letter codes |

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
* **Backend flips "Deposits enabled" from true to false on a live method:** the system updates the row's deposit indicator and reflects the change in the cashier on the next render; no explicit notification is sent to the operator.
* **Backend reports an empty currency list for a method:** the row shows a red warning chip reading "No currencies declared"; the system treats the method as Unconfigured-equivalent and keeps it hidden in the cashier.
* **A method is Unconfigured and the operator has the Status filter set to "Active":** Unconfigured methods are excluded from the filtered results, but the top-of-page banner still shows the unconfigured count.
* **Operator edits a method in another browser tab while the Overview is open:** the row refreshes inline on the next automatic update; no full-page reload is needed.
