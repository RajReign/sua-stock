# Stock sheet source

These files build the weekly school stock sheets published from this repository. The weekly run uses
`refresh_all.py`, which builds and locks every school's sheet and replaces the school pages only if every
school succeeds. The passwords file is private, lives in Aman's Drive and is never committed here.

- `build_sheet.py`: one school's sheet from Zoho stock, open sales orders and open purchase orders, plus the
  Payments tab from that school's payments file. Every sheet shows the garments held and their value at the
  sheet prices. Two optional inputs, kept outside this repository, add more: the delivery log (`taken.json`)
  shows when each style was last delivered, and the term calendar (`calendar.json`) puts a line about the
  coming term date at the top. Without them the sheet shows neither.
- `payments.py`: each school's open invoices, credits and the How to pay details, from Xero only (D-100). The
  weekly run saves each Xero reply as `{"page_size": N, "response": <reply>}`; any doubt stops the whole run.
- `lock_sheet.py`: wraps a built sheet in its password screen.
- `unlock_sheet.py`: turns a published page back into its built sheet, for a fix that needs no new Zoho data.
- `template.html`, `logo-ink.svg`: the sheet's page and logo.

## Your stock tab

Each sheet has a Your stock tab where the school shop records what is on its own shelf, beside what SUA holds
and what is on order. A count leaves the page by email only (subject "Stock count: <School>, counted <date>"),
and a shop can instead email its own stock list (subject "Stock list: <School>"). The tab never changes an
order, an invoice or SUA's stock figures. One more optional input, kept outside this repository, fills the tab in:
`counts.json`, the shops' counts on record, passed as the last argument of `refresh_all.py`. Without it every
school's tab opens blank.
