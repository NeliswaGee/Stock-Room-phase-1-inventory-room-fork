Design Document - Company-Scoped Stock System

1. Purpose
Design for a multi-company stock system where each company sees only its own data, and every stock movement is permanent and auditable.

2. Company-Scoped Schema
Every table includes `company_id`. All queries filter by `WHERE company_id = :current_company_id`.

Main Tables

*companies*
One row per business using the system. Fields: `id, name, created_at`

*sites*
A physical branch or warehouse belonging to a company. Fields: `id, company_id, name`

*locations*
A shelf, bin, or zone inside a site. Fields: `id, company_id, site_id, name, code`

*staff*
Users who can move stock. Fields: `id, company_id, name, role, email`

*items*
Products that can be stocked. Fields: `id, company_id, sku, name, unit, is_active`

*movements*
The immutable ledger. Fields: `id, company_id, item_id, from_location_id, to_location_id, quantity, movement_type, staff_id, created_at, previous_hash, hash, note`

3. Immutable Movement Ledger

*Append-Only*
Only `INSERT` is allowed on `movements`. `UPDATE` and `DELETE` are not allowed. Enforced by database permissions and triggers.

*Corrections*
Mistakes are not edited. A new correcting movement is added with type `ADJUSTMENT` or `REVERSAL`.

*Movement Types*
`RECEIVE`, `TRANSFER`, `ISSUE`, `ADJUSTMENT`, `REVERSAL`, `COUNT`

*Hash Chain*
Each movement stores `previous_hash` as the hash of the previous movement for that company, and `hash` as the hash of all fields plus `previous_hash`. If an old row is changed, the chain breaks.

*Current Stock Calculation*
Stock is not stored as an editable number. Stock is calculated as `SUM(quantity in) - SUM(quantity out)` from the ledger.

*Example Flow*
Receive 10 x Item A at Location 1 - Movement #1, hash: abc...
Transfer 4 x Item A to Location 2 - Movement #2, previous_hash: abc..., hash: def...

4. Security and Rules
- All API queries filter by `company_id` from the logged-in user
- Staff can only create movements, not delete them
- Only Admin can create sites, locations, and items
- All movements require `staff_id`, `item_id`, `company_id`, and timestamp

5. Not Allowed
- No editing or deleting movements
- No direct update to stock levels
- No cross-company reads
