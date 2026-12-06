# Manufacturing Pipeline

A practical workspace for moving a part from design intake through supplier selection, production, inspection, and delivery. The initial workflow is focused on ordering 3D-printed parts for delivery to Rumford, Maine, using the supplier leads in [3D Print Shops to order parts from.md](./3D%20Print%20Shops%20to%20order%20parts%20from.md).

## Pipeline at a glance

1. **Intake** — capture the part, intended use, quantity, deadline, and acceptance criteria.
2. **Engineering review** — check the model, material, process, tolerances, orientation, and risks.
3. **Sourcing** — request comparable quotes and record supplier assumptions and lead times.
4. **Approval and purchase** — select a quote, approve the spend, and issue an order.
5. **Production and receipt** — track supplier milestones, shipping, and incoming inspection.
6. **Closeout** — record disposition, actual cost and lead time, and lessons for future orders.

## Repository map

| Path | Purpose |
| --- | --- |
| `config/` | Default pipeline settings, material guidance, and process capability notes |
| `data/` | Reusable supplier, quote, order, and inspection registers |
| `docs/` | Workflow, engineering, sourcing, quality, and records guidance |
| `suppliers/` | Supplier directory and lead-verification log |
| `templates/` | Copy-ready forms for each stage of an order |
| `work-orders/` | Per-part workspaces organized by lifecycle stage |

## Starting an order

1. Copy `templates/part-intake.md` into a new work-order folder, for example `work-orders/01-intake/MP-0001-part-name/`.
2. Add the source CAD, exported manufacturing files, drawings, and reference images to that work order. Keep the original CAD unchanged.
3. Complete the intake and engineering review before sharing files with suppliers.
4. Use `templates/quote-request.md` to request like-for-like quotes. Compare results in `data/quote-comparison.csv`.
5. Record the approved supplier, quote, purchase authorization, and promised dates in the work order.
6. On receipt, complete `templates/incoming-inspection.md`; close the order only after its disposition is recorded.

See [the workflow](docs/workflow.md) for stage gates and [work-orders/README.md](work-orders/README.md) for the suggested folder lifecycle.

## Important operating notes

- The initial supplier list is a set of **leads**, not endorsements. Capabilities, portal URLs, file limits, pricing, shipping, and current availability must be confirmed directly before use. The source note does not include clickable portal URLs.
- Do not upload proprietary, export-controlled, personal, or otherwise restricted designs until the supplier's data handling, confidentiality, and applicable compliance requirements have been reviewed.
- Treat dimensions, tolerances, material properties, and inspection requirements as part-specific engineering decisions. The values in the source note are discussion starting points, not universal specifications.
- Do not place an order from an unapproved or incomplete quote. Record the selected process, material, finish, quantity, shipping, taxes, and acceptance criteria.

## Recordkeeping

Use unique work-order IDs (`MP-0001`, `MP-0002`, …). Keep each order's files and decisions together, and avoid storing credentials, payment-card details, or unnecessary personal data in this repository. See [records and naming](docs/records-and-naming.md).

## Source

Supplier leads and the initial ordering context come from [3D Print Shops to order parts from.md](./3D%20Print%20Shops%20to%20order%20parts%20from.md). Confirm current facts before relying on them.
