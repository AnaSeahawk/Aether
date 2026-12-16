# charitydata.ca (Canadian charity T3010 figures)

- Public, no sign-in. Pages load their data by JavaScript, so curl and headless `--dump-dom` return only "Loading…"; read it in the built-in browser pane.
- Route: https://www.charitydata.ca/charity/<slug>/<BN>/ (e.g. li-the-leadership-institute/885450205RR0001). Wait for the sections to fill, then `get_page_text`. "Historic Data" tabs give T3010 lines by year (Revenue 4700, sales 4640, receipted gifts 4500, expenditures 5100, staff 300/370).
- Columns are labelled by year only; fiscal end dates are not shown.
- The CRA listing (apps.cra-arc.gc.ca/ebci/hacc/srch/pub/) is the official fallback, also JavaScript-only.
- Read-only work: a Haiku helper is enough.
