# Payment Methods Overview Dashboard — PRD Appendix

> Companion to `PRD.md`. This holds the **Decisions Log**, **Out of Scope**, and **[REQUIRES PM INPUT]** sections that used to sit at the bottom of `PRD.md`. They were split out so `PRD.md` can be copy-pasted straight into Confluence without the working notes. Keep this file as the running reference — record new decisions and open questions here.

## Decisions Log

1. **Method creation lives on the backend, not in this admin** — the Overview never offers a "Create new method" action; methods appear only after the engineering team integrates them.
   *Rationale: removing the action prevents operators from creating orphan rows that the cashier cannot route to, since a working integration is a prerequisite.*
2. **Single editor role** — every authenticated admin user can edit; there is no separate view-only role and no audit log.
   *Rationale: keeps the first cut lean; an audit trail is a known follow-up but not blocking for the first rollout.*
3. **Methods that disappear from the backend simply disappear from the Overview** — there is no soft-archive, no read-only review mode, and no 30-day grace window inside this admin; the cashier removes the method immediately on backend deletion.
   *Rationale: a soft-archive would add meaningful complexity (countdown pill, read-only mode, auto-purge job, ownership question) for a use case operators can resolve by asking engineering.*
4. **Two independent indicators for deposits and withdrawals** — the row always shows them as two separate check / cross indicators, never as a single combined label.
   *Rationale: a method can support one direction and not the other, and combining them hides that.*
5. **The Overview is read-only at the row level** — no bulk actions, no column-sort arrows; the operator opens one method at a time.
6. **Filter chips for PSP, Direction, Country, and Orchestration are placeholders** — they are visually present but the popovers are not wired up; only the search box and the unconfigured-banner narrow the list.
   *Rationale: locks the visual layout of the filter bar ahead of the popover work, so adding the popovers later is purely a behaviour change.*
7. **No persisted search / filter state** — the search box and any active filters reset on every visit; nothing is saved per user or per browser.
   *Rationale: removes a side-flow about private browsing and an engineering surface for negligible operator value.*
8. **Display title, display icon, and trust icon come from the Payments CMS** — they are not edited in this admin; the Overview only displays them.
   *Rationale: keeps presentation curation in one place and avoids duplicating an editor here.*
9. **Country availability is fully operator-curated — no backend compliance cap** — the payment manager picks countries freely from the global country catalog; the system does not enforce a PSP-licensed-countries list.
   *Rationale: cuts complexity (no upstream cap to read, validate, or visualise). The accepted worst case is that a player picks a method in a country where the PSP does not process — the PSP's hosted page rejects the transaction there. The payment manager is responsible for keeping the country list compliant.*
10. **Open-banking methods nest their banks as a third level** — an open-banking method row expands to show one indented row per bank; the parent carries a chevron and a bank-count chip.
    *Rationale: banks are real, separately-statused sub-methods operators need to see; nesting keeps them discoverable without flattening the PSP → method grouping. Per-bank configuration is a separate open question (see [REQUIRES PM INPUT]).*

## Out of Scope

* Bulk row actions (checkboxes, bulk-action bar) — reserved for a later iteration.
* Column-header sort controls — reserved for a later iteration.
* A view-only role and a formal audit log — reserved for a later iteration.
* Filter popovers for PSP, Direction, and Country — wired up later alongside the live filter logic.
* A migration path when a backend method is renamed — handled outside this admin; a renamed method always appears as new + the previous one disappears.
* A soft-archive / read-only review mode for methods removed upstream — methods that disappear from the catalog simply disappear from the list.
* "Last modified by {email}" attribution on the row — re-introduce alongside the proper audit log.
* Persisting search and filter state per user / per browser — reserved for a later iteration.
* Surfacing the sandbox / test flag — handled on the per-method detail page, not on this screen.
* Backend-enforced compliance cap on the country list — the payment manager curates the country list and accepts that an out-of-region player will be rejected by the PSP's hosted page.
* Editing display title, display icon, or trust icon inside this admin — done in the Payments CMS.
* Per-bank detail / configuration pages — a bank row opens the parent method; a dedicated per-bank screen is a later iteration.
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
