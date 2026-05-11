# Payment Methods Admin v2 — Overview Dashboard wireframe

Entry-point screen for the Payment Methods Admin. Lists every method onboarded by the backend catalog, grouped by PSP provider, with status, slug, currencies, deposit / withdrawal flags, last-modified, and an Orchestration-enabled badge per row. Click a row to open the per-method configuration screen.

## Sibling apps

- **Method Config**: <https://payment-methods-admin-v2.vercel.app/> — the per-method config screen (5 tabs: General · Schedule · Routing Rules · Limits · Orchestration)
- **Cashier Simulator**: planned

## Stack

Single static `index.html`, vanilla JS, no build step. Deployed via Vercel auto-deploy on push to `main`.

## PRD

See [PRD.md](./PRD.md) for the locked spec (requirements, validation tables, user flows, side flows).
