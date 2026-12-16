# Product Data prototype

Open `index.html` in a browser (or serve this folder with a local static web server). The product selector and dashboard use the static, user-provided CSV subset in `products-data.js`; no backend or live integrations are connected.

## Data mapping

- **Product and domain:** source columns `Product` and `Domain`.
- **Clients:** BU amounts and PTF amounts come from their detailed columns; totals and counts use the CSV total/count columns. Lists are ranked by amount, with zero values retained. Team-level detail is not present.
- **Prices:** Revenue uses `TOTAL BU`; Costs, Staffing, and Mark-Up use their corresponding source columns. Internal Costs and Structure Costs sum their component columns, showing a partial sum when any component is missing.
- **Audience and feedback:** Monthly audience uses `audience nov`; CSAT, incident count, and fans use the corresponding source columns. Fans coverage is calculated as `fans ÷ monthly audience`.
- **Cost / User:** calculated as `TOTAL BU ÷ (audience nov × 12)`. Target Coverage, confidence, daily/quarterly audience, connected BU, demands, ticket metrics, voters, Jira velocity, and epics are not in the CSV and remain marked as unavailable.

Empty cells, dashes, and spreadsheet error values are unavailable, not zero. Explicit zero values are retained. The CSV contains duplicate headers; `products-data.js` records the selected source-column indices and duplicate-column notes.
