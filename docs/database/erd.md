
# Invoice Management System — Entity Relationship Diagram

**Version:** 1.0  
**Status:** Initial database design

## 1. Overview

This diagram represents the proposed relational database structure for the
Invoice Management System MVP.

The system initially supports one organisation with multiple divisions,
customers, invoices, payments, assets and valuation records.

## 2. Entity Relationship Diagram

```mermaid
erDiagram
    ORGANIZATION_PROFILE ||--o{ DIVISION : contains
    DIVISION ||--o{ INVOICE : issues
    CUSTOMER ||--o{ INVOICE : receives
    USER ||--o{ INVOICE : creates
    USER ||--o{ INVOICE : issues

    INVOICE ||--|{ INVOICE_ITEM : contains
    TAX_CODE ||--o{ INVOICE_ITEM : applies_to
    INVOICE ||--o| INVOICE_ADJUSTMENT : has
    INVOICE ||--o{ PAYMENT : receives

    DIVISION ||--o{ ASSET : owns
    ASSET ||--o{ ASSET_PHOTO : has
    ASSET ||--o{ VALUATION : receives
    USER ||--o{ VALUATION : performs

    USER ||--o{ AUDIT_LOG : generates

    ORGANIZATION_PROFILE {
        uuid id PK
        varchar legal_name
        varchar trading_name
        varchar registration_number
        varchar vat_number
        text business_address
        varchar email
        varchar telephone
        varchar currency
    }

    USER {
        bigint id PK
        varchar username
        varchar email
        boolean is_active
    }

    DIVISION {
        uuid id PK
        uuid organization_id FK
        varchar name
        numeric default_markup_percentage
        boolean is_active
    }

    CUSTOMER {
        uuid id PK
        varchar name
        varchar email
        varchar telephone
        varchar vat_number
        text billing_address
        boolean is_active
    }

    INVOICE {
        uuid id PK
        uuid division_id FK
        uuid customer_id FK
        bigint created_by_id FK
        bigint issued_by_id FK
        varchar invoice_number UK
        date invoice_date
        date due_date
        varchar status
        numeric subtotal
        numeric line_markup_total
        numeric invoice_markup_amount
        numeric vat_total
        numeric grand_total
    }

    INVOICE_ITEM {
        uuid id PK
        uuid invoice_id FK
        uuid tax_code_id FK
        text description
        numeric quantity
        numeric unit_price
        numeric line_markup_percentage
        numeric line_markup_amount
        numeric invoice_markup_allocated
        numeric taxable_amount
        numeric vat_amount
        numeric line_total
    }

    INVOICE_ADJUSTMENT {
        uuid id PK
        uuid invoice_id FK
        varchar adjustment_type
        numeric percentage
        numeric amount
    }

    TAX_CODE {
        uuid id PK
        varchar code
        varchar name
        numeric rate
        varchar tax_type
        date effective_from
        date effective_to
        boolean is_active
    }

    PAYMENT {
        uuid id PK
        uuid invoice_id FK
        numeric amount
        date payment_date
        varchar payment_method
        varchar reference
        varchar status
    }

    ASSET {
        uuid id PK
        uuid division_id FK
        varchar name
        varchar category
        text description
        varchar registration_number
        varchar status
    }

    ASSET_PHOTO {
        uuid id PK
        uuid asset_id FK
        varchar file_path
        text description
        datetime uploaded_at
    }

    VALUATION {
        uuid id PK
        uuid asset_id FK
        bigint assessed_by_id FK
        numeric assessed_value
        varchar condition
        date valuation_date
        text assessment_notes
    }

    AUDIT_LOG {
        uuid id PK
        bigint user_id FK
        varchar action
        varchar entity_type
        uuid entity_id
        jsonb change_data
        datetime created_at
    }
```

## 3. Relationship notes

- One organisation can contain multiple divisions.
- One division can issue multiple invoices.
- One customer can receive multiple invoices.
- One invoice contains one or more invoice items.
- An invoice can have one invoice-level markup adjustment.
- Each invoice item can reference a tax code.
- One invoice can have multiple payments.
- One division can own multiple assets.
- One asset can have multiple photographs and valuations.
- Each valuation is performed by an authorised user.
- Audit records identify the user and the affected record.

## 4. Important design decisions

1. Use UUID primary keys for business records.
2. Use Django's authentication user model for system users.
3. Use PostgreSQL NUMERIC for financial values.
4. Preserve financial snapshots on issued invoices.
5. Retain historical valuation records.
6. Avoid deleting records with financial history.
7. Keep the initial organisation profile limited to one active organisation.
