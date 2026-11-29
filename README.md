# BILLORA AI

**One platform. Every business.** A premium universal billing and business-management starter for retail, restaurants, services and more.

## Current starter features
- Responsive dashboard with warm ivory, lavender and violet visual system; optional dark theme.
- Invoice builder with line items, payment method, GST rate, CGST/SGST calculation and print-to-PDF.
- Product catalogue, customer directory and business profile.
- Local business snapshots and a basic rule-based assistant.
- Browser-local persistence and installable PWA shell.

## Run locally
Open `index.html` in a browser, or serve the folder with any static web server.

## Deploy
GitHub Pages: Repository → Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

## Important current limitations
This is Phase 1 UI and local-first prototype. Data is stored in the current browser only. It is **not yet cloud-synced**, does not yet have authentication, secure multi-business access, live AI, barcode/KOT workflows, or production GST compliance. Do not use it as a production tax/accounting system until those phases are implemented and tested.

## Roadmap
1. Firebase Authentication + Firestore with tenant isolation and security rules.
2. Cloud invoices, products, customers, staff roles and cross-device sync.
3. GST invoice numbering, state-aware CGST/SGST/IGST, HSN/SAC and business details.
4. Restaurant POS, tables, kitchen tickets and retail barcode workflows.
5. Secure AI provider integration through a server-side function.
6. Android packaging with Capacitor and release testing.
