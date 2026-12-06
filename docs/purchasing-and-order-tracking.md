# Purchasing and order tracking

Purchase only against an approved, valid written quote. Confirm that the quote and purchase record agree on part revision, quantity, material, process, finish, price, shipping, tax, lead time, destination, and acceptance criteria.

## Before purchase

- [ ] Technical release and quote comparison are complete.
- [ ] Supplier deviations have been accepted or resolved.
- [ ] Budget owner and purchase authorization are recorded.
- [ ] Quote is valid through the planned order date.
- [ ] Delivery estimate includes production and transit assumptions.
- [ ] Order terms, cancellations, rework, and data-handling terms are understood.
- [ ] Supplier has confirmed the exact revision and file set.

Use `templates/purchase-approval.md` as the authorization record. Use a corporate purchasing system if required; this repository template is not a purchase order and does not authorize spending by itself. Do not store card, bank, or account credentials here.

## During production

Record supplier acknowledgment, planned ship date, tracking reference, and any change or nonconformance. Escalate a slip or proposed substitution before accepting it. Update `data/order-register.csv` when status or milestone dates change.
