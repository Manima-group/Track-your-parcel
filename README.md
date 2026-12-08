# Track Your Parcel – Parcel Tracker System Demo

A single-file, browser-only demo of a campus Parcel Tracker System for a university mail service (9 mailrooms, up to 1,500 recipients). Open `index.html` in any modern browser; no server, build step or internet connection is needed.

## What it shows

- **Sign-in and roles** – simulated Microsoft Entra ID SSO with four personas: Administrator, Mailroom staff, Driver and Recipient/requestor. Each role sees only its own views and mailrooms.
- **Request workflow** – submit, review, approve or reject, reschedule, assign to a driver, in progress, complete and close, for outbound shipments, internal transfers and desk deliveries.
- **OCR intake** – sample carrier labels or pasted label text are parsed for recipient, tracking number, carrier, sender and weight, with directory matching and confidence scores (photo upload is simulated).
- **Barcodes and labels** – Code 128 and QR codes generated in-page, 4×6 label preview and ZPL output for Zebra printers; scanner lookup by reference, tracking number or pickup code.
- **Audit trail** – every movement, custody transfer, pickup, delivery and collection with timestamps, signatures and CSV export.
- **Driver and dispatch** – assignment board, driver lanes, scan-to-pick-up, e-signature and photo proof of delivery, failed attempts, custom driver messages.
- **Notifications** – email, SMS, Teams and push log with a configurable event × channel matrix.
- **Dashboards and reports** – live mailroom board, KPIs, daily volume, mailroom productivity and driver performance.
- **Administration** – Entra ID user sync, licence meter, mailrooms, notification rules, integrations and EU hosting details.
- **Real-time** – a live simulation switch and cross-tab updates.

## Notes

- Data is sample data stored in the browser's `localStorage` (key `ptdemo.v1`). Use *Administration → Demo data → Reset* to start over.
- OCR, SSO, email/SMS delivery and hosting are simulated for demonstration only.
