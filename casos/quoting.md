[← Profile](../README.md) · [Español](cotizaciones.md) · [Interactive demo](https://heberyesid.github.io/HeberYesid/)

# Sales quoting · From spreadsheet to partial deliveries

**Commercial prototype for a company integration · React, TypeScript, SQLite and Cloudflare D1**

I designed a quoting workflow for teams that copy the same information between spreadsheets, quotes and orders. A reviewer confirms the quote before issuing documents. When the catalog changes, the confirmed price stays with the order. Each delivery updates the remaining quantity.

## Try it with fictional data

| Step | Expected result |
| --- | --- |
| Open the demo | Item `0042` is ready to quote at COP 18,000 per unit. |
| Approve the quote for 10 units | The approved total is COP 180,000. |
| Deliver 6 units | 4 units remain. |
| Try to deliver 5 more | The demo rejects the delivery. The balance stays at 4. |
| Change the catalog price to COP 20,000 | The approved total stays at COP 180,000. |
| Deliver the remaining 4 units | The remaining quantity reaches zero. |

![Demo showing the new COP 20,000 catalog price, the original COP 180,000 approved total and four units remaining](../assets/quoting-demo.png)

## Implementation

```mermaid
flowchart LR
  A[Spreadsheet import] --> B[React review]
  B --> C[Shared TypeScript rules]
  C --> D[Human approval]
  D --> E[PDF and Word]
  D --> F[Accepted order]
  F --> G[Partial deliveries]
  C --> H[(Local SQLite)]
  C --> I[(D1 in a Worker)]
```

The local API and the Worker share business rules. The public demo runs in the browser and starts with a fictional item already imported. Spreadsheet import, document generation and the messaging integration belong to the prototype. The demo resets when reloaded.

[Discuss a project on LinkedIn](https://www.linkedin.com/in/heberyesid/)
