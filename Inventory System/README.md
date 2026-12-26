# Stockroom inventory

A simple browser-based inventory starter shaped around the product-line and flavor list in the supplied workbook.

## Open it

Open `index.html` in a current browser. No installation or build step is needed.

## Included

- Seed catalog from the workbook: MAC 1500, AURVIN 1400, BLACK BATT, and XBLACK POD FORMULA.
- Brand categories with a flavor list for each brand.
- Add a brand and up to 20 flavors at once by entering one flavor per line, with one starting quantity applied to every line. Existing brands can receive more flavors, up to 20 total; the form shows when a brand already exists and how many flavor slots remain.
- Flavor search, price editing, count entry, and sale entry.
- A brand-based restock view with plus and minus controls for each flavor.
- Puhunan (unit cost) and usual selling price for every flavor.
- A saved sales activity view with customer names, payment status, quantities, totals, and brand filtering.
- Week-to-date and month-to-date sales, collected, and utang summaries.
- Downloadable weekly and monthly CSV reports that open in Excel. The export follows the selected brand filter and includes a summary, sale details, payment status, collected amount, and balance.
- An Utang view for outstanding sales with controls to update payment status.
- An editable owner display name in the header.
- Low stock alerts with a default threshold of 2 units.
- Responsive layout for desktop and mobile.
- Browser local storage so changes persist in that browser profile.

The workbook mostly records sold status and prices, rather than reliable current quantities. Seeded items therefore begin as **Needs count**. Count them physically before recording sales. Old sold statuses are not imported as current stock, and the workbook's historical totals are not treated as live sales data.

## Storage note

This starter is a static HTML/CSS/JavaScript app. Its data is stored only in the current browser profile, so it is not shared with another device or user and has no server backup. For a deployed multi-user version, move storage and authentication to Supabase/PostgreSQL and retain the same product and stock workflows.
