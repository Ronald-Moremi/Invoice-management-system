
# Invoice Management System — Database Design Decisions

**Document Version:** 1.0  
**Date:** 1 December 2026  
**Status:** Approved design direction

## 1. Purpose

This document records the main database design decisions for the
Invoice Management System.

It explains the reasoning behind the proposed database structure
and establishes principles that must be followed during implementation.

## 2. Database technology

**Selected database:** PostgreSQL

Reasons:
- Strong relational database capabilities.
- Reliable transaction management.
- Support for foreign keys and database constraints.
- NUMERIC data types for accurate financial calculations.
- JSONB support for structured audit information.
- Suitable for a modular business management application.

## 3. Primary key strategy

Business entities will use UUID primary keys.

Examples:
- Customers
- Divisions
- Invoices
- Invoice items
- Payments
- Assets
- Valuations

Django authentication user IDs will use the configured user model's
primary key type.

Reason:
UUIDs provide stable identifiers for business records and avoid
exposing sequential record IDs in external references.

## 4. Financial data accuracy

Financial calculations must never rely on binary floating-point values.

The implementation will use:
- Python Decimal for application calculations.
- PostgreSQL NUMERIC for database storage.
- Explicit monetary rounding rules.

This is essential for invoice totals, markups, payments and VAT.

## 5. Markup calculation strategy

The system supports two markup levels:

1. Line-item markup.
2. Invoice-level markup.

The confirmed calculation sequence is:

1. Calculate each line item's original amount.
2. Apply the line-item markup.
3. Calculate the adjusted invoice subtotal.
4. Apply invoice-level markup to the adjusted subtotal.
5. Allocate invoice-level markup proportionally across invoice lines.
6. Calculate VAT according to each line's tax treatment.
7. Calculate the final invoice total.

Issued invoices must retain the original amounts and applied
markup values.

## 6. Tax calculation strategy

Tax rates must be configurable through the Tax Code table.

The system must support:
- Taxable items.
- Zero-rated items.
- Exempt items.
- Non-taxable items.
- VAT-inclusive pricing.
- VAT-exclusive pricing.
- Effective dates for tax rates.

The tax rate and tax treatment used must be preserved on issued
invoices.

The system must not assume every invoice line has identical
tax treatment.

## 7. Invoice integrity

Invoice numbers must be unique.

Draft invoices may be edited by authorised users.

Issued invoices must preserve their historical financial information.

Corrections to issued invoices must follow a controlled and
auditable process.

Invoice issuance must use a database transaction to prevent
partially saved financial records.

## 8. Payment management

Payments are stored separately from invoices.

This allows:
- Multiple payments against one invoice.
- Outstanding balance calculations.
- Payment history.
- Payment reversals without deleting historical records.

Payment status must be considered when determining invoice
payment status.

## 9. Asset valuation history

An asset can have multiple valuations over time.

A new valuation must create a new record.

Previous valuation records must remain available for historical
comparison and audit purposes.

Initial valuation permissions are restricted to administrators.

## 10. Auditability

Important business actions must generate audit records.

The audit trail should identify:
- The user performing the action.
- The affected record.
- The action performed.
- The date and time.
- Relevant before-and-after changes.

Audit records must be protected against ordinary user modification.

## 11. Modular architecture

The database design will be implemented through separate Django
applications.

Each application will manage its own business responsibilities.

The initial modules include:
- Accounts
- Organization
- Divisions
- Customers
- Invoicing
- Payments
- Taxation
- Assets
- Valuations
- Reporting
- Audit

## 12. Future expansion

The initial release supports one organisation and ZAR.

The architecture should allow future expansion into:
- Multiple organisations.
- Additional currencies.
- Additional asset categories.
- External integrations.
- Advanced financial reporting.
- Accounting functionality.

These features will not be implemented prematurely.

## 13. Implementation rule

Django models and migrations will be the source of truth for
creating and updating the database structure.

The ERD and database schema documentation must be updated whenever
approved structural changes are made.

Database changes must be reviewed and tested before deployment.
