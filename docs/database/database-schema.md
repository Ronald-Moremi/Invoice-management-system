
# Invoice Management System — Database Schema

**Version:** 1.0  
**Database:** PostgreSQL  
**Primary currency:** ZAR  
**Status:** Proposed MVP schema

## 1. Database conventions

- Primary keys: UUID for business entities.
- User primary keys: Django authentication model.
- Monetary values: NUMERIC(14,2).
- Percentages and tax rates: NUMERIC(7,4).
- Quantity: NUMERIC(14,4).
- Timestamps: TIMESTAMPTZ.
- Dates: DATE.
- Flexible audit information: JSONB.
- Foreign keys must enforce referential integrity.
- Financial records should be retained rather than physically deleted.

All monetary calculations must use Python Decimal and PostgreSQL NUMERIC.

---

## 2. Organization Profile

**Table:** organization_profile

Stores the organisation's official business information.

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| legal_name | VARCHAR(200) | Required |
| trading_name | VARCHAR(200) | Optional |
| registration_number | VARCHAR(100) | Optional |
| vat_number | VARCHAR(100) | Optional |
| business_address | TEXT | Required |
| email | VARCHAR(254) | Optional |
| telephone | VARCHAR(30) | Optional |
| currency | CHAR(3) | Default ZAR |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

Business rule: The MVP supports one organisation profile.

---

## 3. Division

**Table:** divisions

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| organization_id | UUID | FK → organization_profile |
| name | VARCHAR(150) | Required |
| description | TEXT | Optional |
| default_markup_percentage | NUMERIC(7,4) | Default 0 |
| is_active | BOOLEAN | Default true |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

Business rules:
- Division names should be unique within an organisation.
- Markup percentage cannot be negative.
- Deactivated divisions retain their historical invoices.

---

## 4. Customer

**Table:** customers

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| name | VARCHAR(200) | Required |
| contact_person | VARCHAR(150) | Optional |
| email | VARCHAR(254) | Optional |
| telephone | VARCHAR(30) | Optional |
| vat_number | VARCHAR(100) | Optional |
| billing_address | TEXT | Optional |
| postal_address | TEXT | Optional |
| is_active | BOOLEAN | Default true |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

Business rules:
- Customers may have multiple invoices.
- Customer deactivation must not delete invoice history.
- Invoice records must preserve the relevant customer details at issuance.

---

## 5. Tax Code

**Table:** tax_codes

Stores configurable VAT and other tax treatments.

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| code | VARCHAR(30) | Unique |
| name | VARCHAR(100) | Required |
| rate | NUMERIC(7,4) | Required |
| tax_type | VARCHAR(30) | Required |
| effective_from | DATE | Required |
| effective_to | DATE | Optional |
| is_active | BOOLEAN | Default true |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

Suggested tax types:
- STANDARD
- ZERO_RATED
- EXEMPT
- NON_TAXABLE

Business rules:
- Tax rates must be non-negative.
- Effective dates determine which tax code applies.
- Historical invoices retain the tax rate applied at issuance.
- Tax codes must not be deleted if referenced by financial records.

---

## 6. Invoice

**Table:** invoices

Stores the invoice header and financial summary.

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| division_id | UUID | FK → divisions |
| customer_id | UUID | FK → customers |
| created_by_id | BIGINT | FK → Django User |
| issued_by_id | BIGINT | FK → Django User, nullable |
| invoice_number | VARCHAR(50) | Unique |
| invoice_date | DATE | Required |
| due_date | DATE | Required |
| status | VARCHAR(20) | Required |
| currency | CHAR(3) | Default ZAR |
| subtotal | NUMERIC(14,2) | Required |
| line_markup_total | NUMERIC(14,2) | Required |
| adjusted_subtotal | NUMERIC(14,2) | Required |
| invoice_markup_percentage | NUMERIC(7,4) | Required |
| invoice_markup_amount | NUMERIC(14,2) | Required |
| amount_before_tax | NUMERIC(14,2) | Required |
| vat_total | NUMERIC(14,2) | Required |
| grand_total | NUMERIC(14,2) | Required |
| customer_snapshot | JSONB | Required at issuance |
| division_snapshot | JSONB | Required at issuance |
| issued_at | TIMESTAMPTZ | Nullable |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

Suggested statuses:
- DRAFT
- ISSUED
- PARTIALLY_PAID
- PAID
- OVERDUE
- VOID

Business rules:
- Invoice numbers must be unique.
- Issued invoices must not be silently overwritten.
- Financial snapshots must be retained.
- Invoice totals must be calculated by the application service.
- Invoice issuance must be handled within a database transaction.

---

## 7. Invoice Item

**Table:** invoice_items

Stores individual invoice line items.

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| invoice_id | UUID | FK → invoices |
| tax_code_id | UUID | FK → tax_codes, nullable |
| description | TEXT | Required |
| quantity | NUMERIC(14,4) | Required |
| unit_price | NUMERIC(14,2) | Required |
| base_amount | NUMERIC(14,2) | Required |
| line_markup_percentage | NUMERIC(7,4) | Required |
| line_markup_amount | NUMERIC(14,2) | Required |
| adjusted_line_amount | NUMERIC(14,2) | Required |
| invoice_markup_allocated | NUMERIC(14,2) | Required |
| taxable_amount | NUMERIC(14,2) | Required |
| tax_rate_snapshot | NUMERIC(7,4) | Required |
| tax_type_snapshot | VARCHAR(30) | Required |
| tax_amount | NUMERIC(14,2) | Required |
| tax_inclusive | BOOLEAN | Default false |
| line_total | NUMERIC(14,2) | Required |
| created_at | TIMESTAMPTZ | Required |

Business rules:
- Every invoice item belongs to one invoice.
- Line markup is calculated before invoice-level markup.
- Invoice-level markup is allocated proportionally across invoice items.
- Tax calculations use the item's tax treatment.
- The applied tax rate is retained as a snapshot.
- Quantity and unit price cannot be negative.

---

## 8. Invoice Adjustment

**Table:** invoice_adjustments

Stores invoice-level adjustments.

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| invoice_id | UUID | FK → invoices, unique |
| adjustment_type | VARCHAR(30) | Required |
| percentage | NUMERIC(7,4) | Required |
| amount | NUMERIC(14,2) | Required |
| created_at | TIMESTAMPTZ | Required |

Initial adjustment type:
- INVOICE_MARKUP

Business rules:
- The initial MVP supports one invoice-level markup per invoice.
- The percentage applies to the subtotal after line-item markups.
- The resulting amount is allocated across invoice items for tax calculation.
- Future adjustment types may be introduced through controlled extensions.

---

## 9. Payment

**Table:** payments

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| invoice_id | UUID | FK → invoices |
| amount | NUMERIC(14,2) | Required |
| payment_date | DATE | Required |
| payment_method | VARCHAR(30) | Required |
| reference | VARCHAR(100) | Optional |
| status | VARCHAR(20) | Required |
| notes | TEXT | Optional |
| recorded_by_id | BIGINT | FK → Django User |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

Suggested payment methods:
- EFT
- CASH
- CARD
- OTHER

Suggested statuses:
- RECORDED
- REVERSED

Business rules:
- One invoice can have multiple payments.
- Payments must be positive.
- Reversed payments remain in the historical record.
- Outstanding balance = invoice total minus valid recorded payments.

---

## 10. Asset

**Table:** assets

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| division_id | UUID | FK → divisions |
| name | VARCHAR(200) | Required |
| category | VARCHAR(100) | Required |
| description | TEXT | Optional |
| manufacturer | VARCHAR(100) | Optional |
| model | VARCHAR(100) | Optional |
| year | SMALLINT | Optional |
| registration_number | VARCHAR(50) | Optional |
| mileage | NUMERIC(14,2) | Optional |
| purchase_date | DATE | Optional |
| purchase_value | NUMERIC(14,2) | Optional |
| status | VARCHAR(30) | Required |
| created_at | TIMESTAMPTZ | Required |
| updated_at | TIMESTAMPTZ | Required |

Business rules:
- Assets belong to a division.
- Vehicle-specific fields are optional for non-vehicle assets.
- Assets can have multiple valuations.
- Asset deactivation must preserve valuation history.

---

## 11. Asset Photo

**Table:** asset_photos

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| asset_id | UUID | FK → assets |
| file_path | VARCHAR(500) | Required |
| description | TEXT | Optional |
| uploaded_by_id | BIGINT | FK → Django User |
| uploaded_at | TIMESTAMPTZ | Required |

Business rules:
- An asset may have multiple photographs.
- Store file references in the database, not image binary data.
- Restrict access to uploaded files.

---

## 12. Valuation

**Table:** valuations

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| asset_id | UUID | FK → assets |
| assessed_by_id | BIGINT | FK → Django User |
| assessed_value | NUMERIC(14,2) | Required |
| condition | VARCHAR(50) | Required |
| valuation_date | DATE | Required |
| mileage_at_valuation | NUMERIC(14,2) | Optional |
| assessment_notes | TEXT | Optional |
| created_at | TIMESTAMPTZ | Required |

Business rules:
- Only administrators may create or modify valuations initially.
- Each valuation is a historical assessment.
- A new assessment must create a new valuation record rather than overwrite an earlier valuation.
- Supporting photographs may be linked through asset_photos or a future valuation-specific attachment table.

---

## 13. Audit Log

**Table:** audit_logs

| Column | Data type | Rules |
|---|---|---|
| id | UUID | Primary key |
| user_id | BIGINT | FK → Django User, nullable |
| action | VARCHAR(100) | Required |
| entity_type | VARCHAR(100) | Required |
| entity_id | UUID | Required |
| change_data | JSONB | Optional |
| ip_address | INET | Optional |
| created_at | TIMESTAMPTZ | Required |

Business rules:
- Audit entries must be append-only for ordinary application users.
- Important record changes must identify the acting user.
- Audit entries should record relevant before-and-after values.
- Audit records must not be silently deleted.

---

## 14. Database integrity and indexing

Recommended constraints and indexes:

- Unique index on invoices.invoice_number.
- Unique index on tax_codes.code.
- Unique constraint on organization/division name.
- Index on invoices.customer_id.
- Index on invoices.division_id.
- Index on invoices.status.
- Index on invoices.invoice_date.
- Index on payments.invoice_id.
- Index on assets.division_id.
- Index on valuations.asset_id.
- Index on audit_logs.created_at.
- Check constraints for non-negative amounts and percentages where appropriate.

---

## 15. Implementation notes

This document describes the proposed logical and physical database design.

The actual PostgreSQL tables will be created through Django model definitions and migrations.

Do not manually create production tables before the Django models are reviewed.

Before implementation, verify:
- Invoice markup allocation and rounding.
- VAT-inclusive and VAT-exclusive calculations.
- Tax treatment of invoice-level markup.
- Invoice numbering and concurrency.
- Payment reversal rules.
- Issued invoice correction workflow.
