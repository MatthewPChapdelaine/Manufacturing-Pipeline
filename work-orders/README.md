# Work orders

Create one folder per requested part/order, using the permanent ID and a short name (for example `MP-0001_sensor-bracket`). Move the folder through the numbered lifecycle as it advances. A folder may remain on hold in its current stage; record why and who owns the next action.

## Lifecycle folders

- `01-intake/` — request details, original CAD, and initial requirements.
- `02-engineering-review/` — design review, risk notes, and supplier questions.
- `03-released/` — controlled, read-only quote/order file package and release manifest.
- `04-quoting/` — RFQs, supplier replies, and quote comparison.
- `05-approved/` — approval record and purchasing-system reference.
- `06-production/` — supplier acknowledgment, change notes, and production updates.
- `07-receiving/` — delivery evidence, inspection, defects, and disposition.
- `08-closed/` — completed closeout and retained final record.

Use the templates in `../templates/`. Keep sensitive files in an appropriately access-controlled location rather than this repository. The numbered folders describe the process; they do not grant approval or authorize purchase.
