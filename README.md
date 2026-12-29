# NYC 311 desk

An off-white newsprint broadsheet on two years of NYC 311 service requests. Masthead with the
volume line, a tab strip for the period (all 24 months / 2023 / 2024) and borough chips, four
KPI columns (total requests, busiest month, top complaint, daily average) each with its own
coloured top rule, then four panels: requests by month (peak month in black), one line per
borough across the record, the top ten complaint types as horizontal bars with values at the
end, and a borough ledger with inline sparklines, load bars and a status chip. Deep links
`?p=&b=`.

## Data

- **Source:** NYC Open Data, "311 Service Requests from 2010 to Present" (dataset `erm2-nwe9`) —
  <https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9>
- **Licence:** public domain under NYC Open Data's terms of use.
- **Retrieved:** 28 December 2026, one aggregation query per month (24 queries), grouped by borough
  and complaint type. `raw/agg.json` holds those counts; it is not committed in this repository.
- **Scope:** 2023-01 to 2024-12, the 12 most common complaint types across the five boroughs;
  6,682,341 requests in total before filtering.

## Build

`index.html` is the published output: a single file with the data embedded, no network at view time.
The generator and the verification script that produced it are not in this repository, so the page
cannot be rebuilt and the assertion count recorded when it was built cannot be reproduced here.
