# Bengaluru Civic Waste Dashboard

A dependency-free analytics portfolio demo that compares waste complaint volume and closure rates by ward. Download [index.html](./index.html) and open it in a browser. No server or installation is required.

**Data:** The counts are synthetic and the ward names are fictional. They are not Bengaluru or BBMP figures. No personal records are included.

Each row is a ward and report-month cohort. The closed count represents that cohort at a fixed snapshot. The overall closure rate is total closed divided by total reported, not the average of ward rates.

| Filter | Reported | Closed | Closure rate |
| --- | ---: | ---: | ---: |
| All wards | 120 | 85 | 70.8% |
| Demo Ward A | 72 | 54 | 75.0% |
| Demo Ward B | 48 | 31 | 64.6% |

Next: document a reusable CSV schema, reproduce the measures in SQL, and add an Excel and Power BI workflow. These steps are not implemented yet.

This starter was developed with AI assistance for the portfolio.
