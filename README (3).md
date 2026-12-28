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
  and complaint type. `raw/agg.json` holds those counts.
- **Scope:** 2023-01 to 2024-12, the 12 most common complaint types across the five boroughs;
  6,682,341 requests in total before filtering.

## Build

`python3 build.py` -> `index.html` (single file, data embedded, no network at view time).

## Checks run

`python3 test.py` recomputes from raw/agg.json for three states (all, 2024 only, Bronx+Queens):
the four KPI figures, the month-column count, every ledger row's requests and share, the
sparkline count, and that complaint labels are names rather than indices - plus overflow checks
at 1440x900 and 390x844. 54 assertions, 0 failures.
