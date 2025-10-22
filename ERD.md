# Entity Relationship Diagram (ERD) Documentation

## Overview

This document provides a comprehensive Entity Relationship Diagram (ERD) documentation for the Asset Management System (AMS) database. The database contains **107 tables** organized into **12 major business domains** to support comprehensive asset lifecycle management, from acquisition to disposal.

### Database Statistics
- **Total Tables**: 107
- **Business Domains**: 12
- **Primary Focus**: Asset lifecycle management, financial tracking, and operational workflows

## Table of Contents

1. [Core Master Data](#1-core-master-data)
2. [Asset Management Core](#2-asset-management-core)
3. [Fixed Assets](#3-fixed-assets)
4. [Non-Fixed Assets](#4-non-fixed-assets)
5. [Asset Under Construction (AUC)](#5-asset-under-construction-auc)
6. [Asset Counting & Inspection](#6-asset-counting--inspection)
7. [Asset Lifecycle](#7-asset-lifecycle)
8. [Projects & WBS](#8-projects--wbs)
9. [Contracts & Leasing](#9-contracts--leasing)
10. [BAST & Invoicing](#10-bast--invoicing)
11. [Approval Workflows](#11-approval-workflows)
12. [System & Audit](#12-system--audit)
13. [Appendix](#13-appendix)

---

## 1. Core Master Data

**Domain Description**: Foundation data entities that support the entire system, including organizational structure, user management, and basic reference data.

### ERD Diagram

```mermaid
erDiagram
    companies {
        bigint id PK
        character code
        varchar initial
        varchar name
        varchar phone
        varchar fax
        varchar address
        text logo
        varchar status
        varchar data_status
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
    }
    
    currencies {
        bigint id PK
        bigint company_id FK
        varchar name
        varchar status
        varchar data_status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    departments {
        bigint id PK
        bigint company_id FK
        varchar name
        text description
        varchar status
        varchar data_status
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
    }
    
    employees {
        bigint id PK
        bigint department_id FK
        varchar name
        varchar email
        varchar phone
        varchar address
        character position_code
        varchar position_name
        text signature
        smallint leave_status
        timestamp leave_start_date
        timestamp leave_end_date
        text profile_url
        bigint report_to FK
        bigint personal_assign_id FK
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    users {
        bigint id PK
        bigint employee_id FK
        varchar name
        varchar email
        varchar email_verified_at
        varchar password
        bigint role_id FK
        varchar status
        timestamp last_logged_in
        varchar remember_token
        varchar refresh_token
        timestamp refresh_token_expires_at
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    roles {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar name
        varchar guard_name
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    
    permissions {
        bigint id PK
        varchar name
        varchar guard_name
        timestamp created_at
        timestamp updated_at
    }
    
    employee_has_companies {
        bigint id PK
        bigint employee_id FK
        bigint company_id FK
        varchar status
    }
    
    model_has_roles {
        bigint role_id FK
        varchar model_type
        bigint model_id
    }
    
    model_has_permissions {
        bigint permission_id FK
        varchar model_type
        bigint model_id
    }
    
    role_has_permissions {
        bigint permission_id FK
        bigint role_id FK
    }
    
    menus {
        bigint id PK
        bigint company_id FK
        bigint menu_parent FK
        varchar name
        varchar permission
        varchar url
        integer sort_no
        varchar status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    vendors {
        bigint id PK
        bigint company_id FK
        bigint vendor_mapping_id
        varchar vendor_code
        varchar vendor_name
        text vendor_address
        varchar vendor_type
        smallint terms_of_payment
        varchar bank_code
        varchar bank_name
        varchar bank_account_no
        varchar telephone
        varchar email
        varchar npwp
        boolean is_vat
        numeric percentage
        varchar bank_branch
        varchar bank_customer_name
        varchar mapping
        varchar remapping
        varchar wht_id
        timestamp deleted_at
        timestamp created_at
        timestamp updated_at
    }

    companies ||--o{ currencies : "has"
    companies ||--o{ departments : "has"
    companies ||--o{ users : "belongs_to"
    companies ||--o{ roles : "has"
    companies ||--o{ menus : "has"
    companies ||--o{ vendors : "has"
    departments ||--o{ employees : "has"
    employees ||--o{ users : "has"
    employees ||--o{ employee_has_companies : "belongs_to"
    companies ||--o{ employee_has_companies : "has"
    roles ||--o{ users : "assigned_to"
    roles ||--o{ model_has_roles : "has"
    permissions ||--o{ model_has_permissions : "has"
    permissions ||--o{ role_has_permissions : "has"
    roles ||--o{ role_has_permissions : "has"
    menus ||--o{ menus : "parent_of"
```

### Key Relationships
- **Companies** are the top-level organizational entities
- **Departments** belong to companies and contain employees
- **Employees** can belong to multiple companies through `employee_has_companies`
- **Users** are linked to employees and have roles with permissions
- **Vendors** are company-specific suppliers

---

## 2. Asset Management Core

**Domain Description**: Core asset classification and location management entities that define the structure for all assets in the system.

### ERD Diagram

```mermaid
erDiagram
    asset_classes {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar name
        text description
        varchar status
        varchar data_status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    asset_categories {
        bigint id PK
        bigint company_id FK
        bigint asset_class_id FK
        varchar code
        varchar name
        text description
        varchar status
        varchar data_status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    asset_locations {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar name
        text description
        varchar status
        varchar data_status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    asset_rooms {
        bigint id PK
        bigint company_id FK
        bigint asset_location_id FK
        varchar code
        varchar name
        text description
        varchar status
        varchar data_status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    general_ledgers {
        bigint id PK
        bigint company_id FK
        varchar gl_code
        varchar gl_name
        varchar gl_account
        boolean is_expense
        varchar account_group
        timestamp deleted_at
        timestamp created_at
        timestamp updated_at
    }
    
    exchange_rates {
        bigint id PK
        bigint base_currency_id FK
        bigint target_currency_id FK
        numeric rate
        date rate_date
        bigint company_id FK
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    companies ||--o{ asset_classes : "has"
    companies ||--o{ asset_categories : "has"
    companies ||--o{ asset_locations : "has"
    companies ||--o{ asset_rooms : "has"
    companies ||--o{ general_ledgers : "has"
    companies ||--o{ exchange_rates : "has"
    asset_classes ||--o{ asset_categories : "contains"
    asset_locations ||--o{ asset_rooms : "contains"
    currencies ||--o{ exchange_rates : "base_currency"
    currencies ||--o{ exchange_rates : "target_currency"
```

### Key Relationships
- **Asset Classes** define high-level asset categories
- **Asset Categories** are sub-classifications within asset classes
- **Asset Locations** and **Asset Rooms** provide hierarchical location management
- **General Ledgers** define accounting structure
- **Exchange Rates** manage currency conversions

---

## 3. Fixed Assets

**Domain Description**: Complete fixed asset lifecycle management including acquisition, depreciation, maintenance, and disposal processes.

### ERD Diagram

```mermaid
erDiagram
    fixed_assets {
        bigint id PK
        varchar code UK
        varchar serial_number
        text description
        bigint currency_id FK
        bigint company_id FK
        bigint asset_class_id FK
        bigint asset_location_id FK
        bigint department_id FK
        bigint asset_room_id FK
        integer qty
        varchar uom
        varchar bum
        varchar condition
        varchar latitude
        varchar longitude
        date deactivate_on
        bigint responsible_employee_id FK
        varchar project_completion_number
        bigint asset_project_id FK
        varchar status
        varchar data_status
        varchar document_status
        varchar settlement_status
        date settlement_date
        text rejection_reason
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        date completion_date
        varchar file
        varchar file_path
        varchar operational_status
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        varchar sap_code
        bigint wbs_master_id FK
        date capitalization_date
        varchar asset_room_name
        bigint asset_category_id FK
        integer qty_origin
    }
    
    fixed_asset_depreciations {
        bigint id PK
        varchar fixed_asset_code FK
        bigint currency_id FK
        numeric acquisition_value
        date acquisition_date
        numeric salvage_value
        date depreciation_calculation_start_date
        integer useful_life
        integer useful_life_period
        integer useful_life_remaining
        integer useful_life_tax
        integer useful_life_period_tax
        integer useful_life_remaining_tax
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    fixed_asset_depreciation_summaries {
        bigint id PK
        varchar code
        varchar fixed_asset_code FK
        bigint currency_id FK
        numeric acquisition_value
        numeric total_accumulation_sl_value
        numeric total_net_book_sl_value
        numeric total_accumulation_dd_value
        numeric total_net_book_dd_value
        numeric depreciation_sl_value
        numeric depreciation_dd_value
        integer depleted
        integer remaining
        numeric total_accumulation_sl_value_tax
        numeric total_net_book_sl_value_tax
        numeric depreciation_sl_value_tax
        numeric total_accumulation_dd_value_tax
        numeric total_net_book_dd_value_tax
        numeric depreciation_dd_value_tax
        integer depleted_tax
        integer remaining_tax
        varchar status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        varchar status_tax
    }
    
    fixed_asset_depreciation_details {
        bigint id PK
        varchar fixed_asset_code FK
        bigint fixed_asset_depreciation_summary_id FK
        varchar year
        date date
        varchar depreciation_method
        numeric depreciation_value
        numeric accumulation_value
        numeric net_book_value
        numeric depreciation_value_tax
        numeric accumulation_value_tax
        numeric net_book_value_tax
        varchar status
        timestamp created_at
        timestamp updated_at
        varchar status_tax
    }
    
    fixed_asset_purchases {
        bigint id PK
        varchar fixed_asset_code FK
        varchar po_number
        varchar invoice_number
        varchar gl_number
        varchar contract_number
        varchar bast_number
        varchar vendor_code
        varchar vendor_name
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    fixed_asset_maintenances {
        bigint id PK
        varchar fixed_asset_code FK
        integer period_value
        varchar period_unit
        integer specific_date
        date last_maintenance_date
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    fixed_asset_tags {
        bigint id PK
        varchar asset_code
        date tag_date
        bigint tag_by FK
        varchar tag_img
        varchar tag_img_path
        bigint print_count
        varchar asset_type
        varchar status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    fixed_asset_logs {
        bigint id PK
        varchar fixed_asset_code FK
        varchar ref_table
        varchar ref_code
        varchar activity_type
        text description
        bigint created_by FK
        timestamp created_at
        timestamp updated_at
    }

    fixed_assets ||--o{ fixed_asset_depreciations : "has"
    fixed_assets ||--o{ fixed_asset_depreciation_summaries : "has"
    fixed_assets ||--o{ fixed_asset_depreciation_details : "has"
    fixed_assets ||--o{ fixed_asset_purchases : "has"
    fixed_assets ||--o{ fixed_asset_maintenances : "has"
    fixed_assets ||--o{ fixed_asset_tags : "has"
    fixed_assets ||--o{ fixed_asset_logs : "has"
    fixed_asset_depreciation_summaries ||--o{ fixed_asset_depreciation_details : "contains"
    asset_classes ||--o{ fixed_assets : "classifies"
    asset_categories ||--o{ fixed_assets : "categorizes"
    asset_locations ||--o{ fixed_assets : "located_at"
    asset_rooms ||--o{ fixed_assets : "stored_in"
    departments ||--o{ fixed_assets : "owns"
    employees ||--o{ fixed_assets : "responsible_for"
    currencies ||--o{ fixed_assets : "valued_in"
    currencies ||--o{ fixed_asset_depreciations : "valued_in"
    currencies ||--o{ fixed_asset_depreciation_summaries : "valued_in"
```

### Key Relationships
- **Fixed Assets** are the central entity with comprehensive lifecycle tracking
- **Depreciation** calculations support both straight-line and declining balance methods
- **Maintenance** scheduling and tracking capabilities
- **Purchase** information linked to procurement processes
- **Tags** for physical asset identification
- **Logs** for complete audit trail

---

## 4. Non-Fixed Assets

**Domain Description**: Management of non-fixed assets with similar lifecycle processes but different accounting treatment and shorter useful lives.

### ERD Diagram

```mermaid
erDiagram
    non_fixed_assets {
        bigint id PK
        varchar code UK
        varchar serial_number
        text description
        bigint company_id FK
        bigint currency_id FK
        bigint asset_class_id FK
        bigint asset_location_id FK
        bigint department_id FK
        bigint asset_room_id FK
        integer qty
        varchar uom
        varchar bum
        varchar condition
        varchar latitude
        varchar longitude
        date deactivate_on
        bigint responsible_employee_id FK
        bigint asset_project_id FK
        varchar status
        varchar data_status
        varchar file
        varchar file_path
        varchar operational_status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        bigint wbs_master_id FK
        varchar asset_room_name
        bigint asset_category_id FK
        integer qty_origin
        date capitalization_date
    }
    
    non_fixed_asset_depreciations {
        bigint id PK
        varchar non_fixed_asset_code FK
        numeric acquisition_value
        date acquisition_date
        numeric salvage_value
        date depreciation_calculation_start_date
        integer useful_life
        integer useful_life_period
        integer useful_life_remaining
        integer useful_life_tax
        integer useful_life_period_tax
        integer useful_life_remaining_tax
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    non_fixed_asset_depreciation_summaries {
        bigint id PK
        varchar code
        varchar non_fixed_asset_code FK
        bigint currency_id FK
        numeric acquisition_value
        numeric total_accumulation_sl_value
        numeric total_net_book_sl_value
        numeric total_accumulation_dd_value
        numeric total_net_book_dd_value
        numeric depreciation_sl_value
        numeric depreciation_dd_value
        integer depleted
        integer remaining
        numeric total_accumulation_sl_value_tax
        numeric total_net_book_sl_value_tax
        numeric depreciation_sl_value_tax
        numeric total_accumulation_dd_value_tax
        numeric total_net_book_dd_value_tax
        numeric depreciation_dd_value_tax
        integer depleted_tax
        integer remaining_tax
        varchar status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        varchar status_tax
    }
    
    non_fixed_asset_depreciation_details {
        bigint id PK
        varchar non_fixed_asset_code FK
        bigint non_fixed_asset_depreciation_summary_id FK
        varchar year
        date date
        varchar depreciation_method
        numeric depreciation_value
        numeric accumulation_value
        numeric net_book_value
        numeric depreciation_value_tax
        numeric accumulation_value_tax
        numeric net_book_value_tax
        varchar status
        timestamp created_at
        timestamp updated_at
        varchar status_tax
    }
    
    non_fixed_asset_purchases {
        bigint id PK
        varchar non_fixed_asset_code FK
        varchar invoice_number
        varchar gl_number
        varchar po_number
        varchar contract_number
        varchar bast_number
        varchar vendor_code
        varchar vendor_name
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    non_fixed_asset_maintenances {
        bigint id PK
        varchar non_fixed_asset_code FK
        integer period_value
        varchar period_unit
        integer specific_date
        date last_maintenance_date
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    non_fixed_asset_logs {
        bigint id PK
        varchar non_fixed_asset_code FK
        varchar ref_table
        varchar ref_code
        varchar activity_type
        text description
        bigint created_by FK
        timestamp created_at
        timestamp updated_at
    }

    non_fixed_assets ||--o{ non_fixed_asset_depreciations : "has"
    non_fixed_assets ||--o{ non_fixed_asset_depreciation_summaries : "has"
    non_fixed_assets ||--o{ non_fixed_asset_depreciation_details : "has"
    non_fixed_assets ||--o{ non_fixed_asset_purchases : "has"
    non_fixed_assets ||--o{ non_fixed_asset_maintenances : "has"
    non_fixed_assets ||--o{ non_fixed_asset_logs : "has"
    non_fixed_asset_depreciation_summaries ||--o{ non_fixed_asset_depreciation_details : "contains"
    asset_classes ||--o{ non_fixed_assets : "classifies"
    asset_categories ||--o{ non_fixed_assets : "categorizes"
    asset_locations ||--o{ non_fixed_assets : "located_at"
    asset_rooms ||--o{ non_fixed_assets : "stored_in"
    departments ||--o{ non_fixed_assets : "owns"
    employees ||--o{ non_fixed_assets : "responsible_for"
    currencies ||--o{ non_fixed_assets : "valued_in"
    currencies ||--o{ non_fixed_asset_depreciation_summaries : "valued_in"
```

### Key Relationships
- **Non-Fixed Assets** follow similar structure to fixed assets but with different accounting treatment
- **Depreciation** calculations for shorter useful lives
- **Maintenance** and **Purchase** tracking similar to fixed assets
- **Logs** for complete audit trail

---

## 5. Asset Under Construction (AUC)

**Domain Description**: Management of assets under construction, including project tracking, capitalization processes, and settlement workflows.

### ERD Diagram

```mermaid
erDiagram
    auc_masters {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar name
        bigint asset_class_id FK
        timestamp created_at
        timestamp updated_at
        bigint created_by FK
        bigint updated_by FK
        varchar type
        bigint currency_id FK
        varchar sap_auc_code
        varchar vendor_or_contractor_name
        bigint wbs_master_id FK
        bigint asset_category_id FK
    }
    
    auc_capitalizations {
        bigint id PK
        bigint company_id FK
        date settlement_date
        bigint asset_project_id FK
        bigint capitalized_to FK
        date capitalized_date
        bigint currency_id FK
        numeric total_amount
        varchar data_status
        date posting_date
        varchar status
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
        bigint wbs_master_id FK
        bigint location_id FK
        bigint asset_class_id FK
    }
    
    auc_capitalization_details {
        bigint id PK
        bigint auc_capitalization_id FK
        varchar wbs_no
        varchar company_code
        varchar bast_no
        varchar stock_code
        text description
        varchar uom
        integer qty
        numeric total_value
        varchar cost_center_no
        varchar gl_number
        bigint local_currency_1_id FK
        numeric local_currency_1_amount
        bigint local_currency_2_id FK
        numeric local_currency_2_amount
        date translation_date
        timestamp created_at
        timestamp updated_at
    }

    companies ||--o{ auc_masters : "has"
    companies ||--o{ auc_capitalizations : "has"
    auc_capitalizations ||--o{ auc_capitalization_details : "contains"
    asset_classes ||--o{ auc_masters : "classifies"
    asset_categories ||--o{ auc_masters : "categorizes"
    asset_classes ||--o{ auc_capitalizations : "classifies"
    currencies ||--o{ auc_masters : "valued_in"
    currencies ||--o{ auc_capitalizations : "valued_in"
    currencies ||--o{ auc_capitalization_details : "local_currency_1"
    currencies ||--o{ auc_capitalization_details : "local_currency_2"
```

### Key Relationships
- **AUC Masters** define construction projects
- **AUC Capitalizations** track settlement and capitalization processes
- **AUC Capitalization Details** provide line-item breakdown of capitalized costs
- Integration with **WBS Masters** for project structure
- Multi-currency support for international projects

---

## 6. Asset Counting & Inspection

**Domain Description**: Physical asset counting, inspection scheduling, and maintenance request management processes.

### ERD Diagram

```mermaid
erDiagram
    asset_counts {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar name
        date count_date
        varchar status
        varchar data_status
        bigint location_id FK
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    action_plans {
        bigint id PK
        bigint asset_count_id FK
        varchar asset_code
        varchar asset_type
        varchar action_type
        text description
        varchar status
        varchar data_status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    inspection_schedules {
        bigint id PK
        varchar code
        varchar name
        date date
        date reminder
        varchar status
        varchar data_status
        bigint company_id FK
        bigint location_id FK
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    inspection_schedule_mails {
        bigint id PK
        varchar email
        varchar name
        bigint schedule_id FK
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    nfam_inspection_schedules {
        bigint id PK
        varchar code
        varchar name
        date date
        date reminder
        varchar status
        varchar data_status
        bigint company_id FK
        bigint location_id FK
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    nfam_inspection_schedule_mails {
        bigint id PK
        varchar email
        varchar name
        bigint schedule_id FK
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    companies ||--o{ asset_counts : "has"
    companies ||--o{ inspection_schedules : "has"
    companies ||--o{ nfam_inspection_schedules : "has"
    asset_counts ||--o{ action_plans : "has"
    inspection_schedules ||--o{ inspection_schedule_mails : "notifies"
    nfam_inspection_schedules ||--o{ nfam_inspection_schedule_mails : "notifies"
    asset_locations ||--o{ asset_counts : "counted_at"
    asset_locations ||--o{ inspection_schedules : "inspected_at"
    asset_locations ||--o{ nfam_inspection_schedules : "inspected_at"
```

### Key Relationships
- **Asset Counts** organize physical counting activities
- **Action Plans** track follow-up actions from counting discrepancies
- **Inspection Schedules** manage planned inspections for both fixed and non-fixed assets
- **Email notifications** for inspection reminders
- Location-based counting and inspection processes

---

## 7. Asset Lifecycle

**Domain Description**: Complete asset lifecycle management including transfers, retirements, sales, scrapping, and missing asset processes.

### ERD Diagram

```mermaid
erDiagram
    asset_transfers {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar asset_code
        varchar asset_type
        date transfer_date
        bigint location_origin_id FK
        bigint location_destination_id FK
        bigint room_origin_id FK
        bigint room_destination_id FK
        bigint department_origin_id FK
        bigint department_destination_id FK
        integer quantity_origin
        integer quantity_destination
        varchar uom_origin
        varchar uom_destination
        text rejection_reason
        varchar status
        varchar data_status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        varchar room_destination_name
    }
    
    asset_retirements {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar asset_code
        varchar asset_type
        date retirement_date
        varchar retirement_type
        text reason
        numeric retirement_value
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    asset_sales {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar asset_code
        varchar asset_type
        date sale_date
        varchar buyer_name
        varchar buyer_address
        numeric sale_price
        numeric book_value
        numeric gain_loss
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    asset_scraps {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar asset_code
        varchar asset_type
        date scrap_date
        text reason
        numeric scrap_value
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    asset_missings {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar asset_code
        varchar asset_type
        date missing_date
        text description
        varchar status
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    disposals {
        bigint id PK
        varchar asset_code
        varchar asset_type
        varchar type
        timestamp date
        text description
        bigint pic_id FK
        numeric cost
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
    }

    companies ||--o{ asset_transfers : "has"
    companies ||--o{ asset_retirements : "has"
    companies ||--o{ asset_sales : "has"
    companies ||--o{ asset_scraps : "has"
    companies ||--o{ asset_missings : "has"
    companies ||--o{ disposals : "has"
    asset_locations ||--o{ asset_transfers : "origin"
    asset_locations ||--o{ asset_transfers : "destination"
    asset_rooms ||--o{ asset_transfers : "origin_room"
    asset_rooms ||--o{ asset_transfers : "destination_room"
    departments ||--o{ asset_transfers : "origin_dept"
    departments ||--o{ asset_transfers : "destination_dept"
    employees ||--o{ disposals : "pic"
```

### Key Relationships
- **Asset Transfers** handle location and department changes
- **Asset Retirements** manage end-of-life processes
- **Asset Sales** track disposal through sale
- **Asset Scraps** handle disposal without value recovery
- **Asset Missings** track lost or stolen assets
- **Disposals** provide general disposal tracking
- Complete audit trail for all lifecycle events

---

## 8. Projects & WBS

**Domain Description**: Project management and Work Breakdown Structure (WBS) integration for asset-related projects and capital investments.

### ERD Diagram

```mermaid
erDiagram
    asset_projects {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar name
        text description
        date start_date
        date end_date
        varchar status
        varchar data_status
        bigint responsible_employee_id FK
        numeric budget_amount
        bigint currency_id FK
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    wbs_masters {
        bigint id PK
        bigint company_id FK
        varchar code
        varchar name
        text description
        date start_date
        date finish_date
        bigint responsible_employee_id FK
        numeric budget_amount
        bigint currency_id FK
        varchar settlement_wbs_types
        bigint department_id FK
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
        varchar status
    }
    
    wbs_assignments {
        bigint id PK
        bigint asset_project_id FK
        bigint wbs_master_id FK
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
    }

    companies ||--o{ asset_projects : "has"
    companies ||--o{ wbs_masters : "has"
    asset_projects ||--o{ wbs_assignments : "assigned_to"
    wbs_masters ||--o{ wbs_assignments : "assigned_from"
    employees ||--o{ asset_projects : "responsible_for"
    employees ||--o{ wbs_masters : "responsible_for"
    departments ||--o{ wbs_masters : "belongs_to"
    currencies ||--o{ asset_projects : "budget_in"
    currencies ||--o{ wbs_masters : "budget_in"
```

### Key Relationships
- **Asset Projects** manage capital investment projects
- **WBS Masters** define work breakdown structures
- **WBS Assignments** link projects to WBS elements
- Integration with **Fixed Assets** and **Non-Fixed Assets** for project-based asset creation
- Budget tracking and project management capabilities

---

## 9. Contracts & Leasing

**Domain Description**: Contract management, lease calculations, and Right-of-Use (ROU) asset depreciation for lease accounting compliance.

### ERD Diagram

```mermaid
erDiagram
    contracts {
        bigint id PK
        varchar number
        varchar name
        varchar counter_party
        varchar type
        date start_period
        date end_period
        integer month
        integer year
        bigint amount
        double_precision investment
        bigint currency_id FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        varchar general_ledger
        bigint general_ledger_id FK
        bigint counter_party_id FK
    }
    
    lease_calculations {
        bigint id PK
        bigint contract_id FK
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    lease_calculation_details {
        bigint id PK
        bigint lease_calculation_id FK
        integer month
        date date
        double_precision monthly_lease_payment
        double_precision lease_liability
        double_precision interest
    }
    
    rou_depreciations {
        bigint id PK
        bigint contract_id FK
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    rou_depreciation_details {
        bigint id PK
        bigint rou_depreciation_id FK
        integer month
        date date
        double_precision rou_asset
        double_precision depreciation_value
        double_precision accumulated_depreciation
        double_precision net_book_value
    }
    
    base_amount_determinations {
        bigint id PK
        bigint contract_id FK
        bigint total_cost
        bigint cost_per_month
        bigint cost_per_year
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    base_amount_determination_details {
        bigint id PK
        bigint base_amount_determination_id FK
        varchar number
        varchar item
        double_precision investment
        bigint nominal
        date date_start
        date date_end
        integer exchange_rate
    }
    
    calculate_present_values {
        bigint id PK
        bigint contract_id FK
        bigint present_value
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    contracts ||--o{ lease_calculations : "has"
    contracts ||--o{ rou_depreciations : "has"
    contracts ||--o{ base_amount_determinations : "has"
    contracts ||--o{ calculate_present_values : "has"
    lease_calculations ||--o{ lease_calculation_details : "contains"
    rou_depreciations ||--o{ rou_depreciation_details : "contains"
    base_amount_determinations ||--o{ base_amount_determination_details : "contains"
    currencies ||--o{ contracts : "valued_in"
```

### Key Relationships
- **Contracts** are the central entity for lease and service agreements
- **Lease Calculations** handle IFRS 16 compliance for lease accounting
- **ROU Depreciations** manage right-of-use asset depreciation
- **Base Amount Determinations** calculate lease liability components
- **Present Value Calculations** for lease liability valuation
- Multi-currency support for international contracts

---

## 10. BAST & Invoicing

**Domain Description**: Berita Acara Serah Terima (BAST) management, invoice processing, and financial settlement workflows.

### ERD Diagram

```mermaid
erDiagram
    basts {
        bigint id PK
        bigint department_id FK
        bigint company_id FK
        bigint currency_id FK
        varchar bast_no
        varchar contract_no
        varchar migo_or_ses
        varchar good_or_services
        boolean have_invoice
        bigint invoice_id FK
        numeric grand_total
        date posting_date
        varchar vendor_code
        varchar supplier_id
        varchar supplier_name
        varchar approved_by
        varchar status_name
        varchar approval_status_id
        varchar approval_status_name
        json approval_status
        timestamp created_at
        timestamp updated_at
    }
    
    bast_details {
        bigint id PK
        bigint bast_id FK
        bigint wbs_master_id FK
        varchar gl_no
        varchar contract_sap
        varchar po_no
        varchar doc_no
        varchar cost_center_no
        varchar delivery_note
        varchar bill_of_leading
        varchar airway_bill
        text all_docs
        text bast_file
        text good_receipt_note
        text timesheet_file
        text summary_reimburse_file
        text proforma_invoice_file
        text delivery_order_file
        text bill_of_leading_file
        text airway_bill_file
        text pib_file
        text po_file
        text contract_file
        text others_file
        text monthly_report_file
        text physical_picture
        text hand_over_document
        text bast_history_report_file
        numeric currency_rate
        smallint is_asset
        varchar requested_by
        timestamp requested_at
        varchar checked_by
        timestamp checked_at
        varchar delivered_by
        timestamp delivered_at
        varchar received_by
        timestamp received_at
        timestamp approved_at
        varchar vendor_type
        varchar created_by
        varchar updated_by
        boolean is_deleted
        timestamp deleted_at
        boolean is_po_onthespot
        boolean save_as_draft
        timestamp last_approval_date
        json vendor
        timestamp created_at
        timestamp updated_at
    }
    
    bast_line_items {
        bigint id PK
        bigint bast_id FK
        bigint bast_detail_id FK
        bigint wbs_master_id FK
        boolean is_reimbursement
        varchar stock_code
        varchar description
        json uom
        integer qty
        bigint currency_id FK
        numeric unit_price
        numeric total_value
        numeric unit_price_in_idr
        numeric total_value_idr
        varchar checking_status
        varchar reason
        varchar checking_by
        numeric currency_rate
        varchar locator
        date expired_date
        text product_warranty_file
        text physical_picture
        text comment
        varchar comment_by
        bigint department_id FK
        varchar item_po
        varchar gl_no
        varchar cost_center_no
        integer is_asset
        json stock_codes
        json gl
        json cost_center
        timestamp created_at
        timestamp updated_at
        varchar non_fixed_asset_code
    }
    
    invoices {
        bigint id PK
        bigint department_id FK
        varchar vendor_code
        bigint bast_id FK
        varchar invoice_number UK
        varchar contract_sap
        varchar contract_no
        varchar sap_invoice_miro
        bigint approval_status_id FK
        date invoice_date
        date due_date
        varchar supplier_name
        varchar vendor_type
        date payment_date
        bigint payment_update_by FK
        numeric grand_total
        numeric jumlah_dpp
        numeric jumlah_ppn
        numeric wht_amount
        numeric net_payment
        numeric total_value_idr
        numeric total_other_expense
        boolean is_have_taxslip
        varchar house_bank
        varchar account_id
        varchar payment_method
        varchar company_sub_id
        varchar po_no
        varchar migo_or_ses
        bigint currency_id FK
        varchar approval_status_name
        text notes
        text description_invoice
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    invoice_details {
        bigint id PK
        bigint invoice_id FK
        bigint department_id FK
        bigint currency_id FK
        bigint bast_id FK
        bigint company_id FK
        varchar company_code
        varchar subcompany_code
        varchar good_or_services
        varchar invoice_number
        varchar contract_sap
        varchar sap_invoice_miro
        date invoice_date
        varchar supplier_name
        varchar vendor_type
        varchar vendor_code
        varchar contract_no
        text all_docs
        text surat_jalan_file
        text purchase_order_file
        text confirmation_sheet_file
        text timesheet_file
        text others_doc_file
        text taxslip_file
        text payment_advice_file
        text ias_file
        text invoice_file
        text faktur_file
        text sk_pembebasan_file
        text cod_cor_dgt_file
        text other_invoice_file
        text invoice_history_report_file
        text contract_of_summary_expenditure_file
        json gl_no
        json wbs_no
        varchar cost_center_no
        numeric dpp
        numeric subtotal
        numeric jumlah_dpp
        numeric jumlah_ppn
        varchar vat_type
        numeric vat_amount
        numeric net_payment
        numeric wht_amount
        numeric grand_total
        numeric grand_total_idr
        numeric total_other_expense
        numeric total_value_idr
        numeric taxable_amount
        varchar faktur_no
        date faktur_date
        text faktur_address
        bigint approval_status_id FK
        varchar status_name
        timestamp last_approval_date
        varchar status
        varchar status_approval_tax
        date due_date
        date miro_date
        timestamp requested_at
        timestamp received_at
        timestamp delivered_at
        date payment_advice_date
        timestamp updated_taxslip_date
        date payment_date
        varchar requested_by
        varchar received_by
        varchar delivered_by
        varchar created_by
        varchar updated_by
        varchar payment_update_by
        varchar payment_advice_updated_by
        varchar updated_taxslip_by
        varchar expenditures_by
        boolean is_deleted
        boolean have_invoice
        boolean ias_submitted
        boolean is_have_taxslip
        boolean is_other_adjustment
        boolean save_as_draft
        boolean is_asset
        varchar house_bank
        varchar account_id
        varchar payment_method
        varchar sap_payment_f110
        varchar bank_clearing_f53
        varchar vat_id
        varchar wht_id
        varchar doc_no
        text description_invoice
        text notes
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    departments ||--o{ basts : "creates"
    departments ||--o{ invoices : "creates"
    companies ||--o{ basts : "belongs_to"
    companies ||--o{ invoice_details : "belongs_to"
    basts ||--o{ bast_details : "contains"
    basts ||--o{ bast_line_items : "contains"
    basts ||--o{ invoices : "generates"
    bast_details ||--o{ bast_line_items : "has"
    invoices ||--o{ invoice_details : "contains"
    currencies ||--o{ basts : "valued_in"
    currencies ||--o{ bast_line_items : "valued_in"
    currencies ||--o{ invoices : "valued_in"
    currencies ||--o{ invoice_details : "valued_in"
    wbs_masters ||--o{ bast_details : "assigned_to"
    wbs_masters ||--o{ bast_line_items : "assigned_to"
```

### Key Relationships
- **BAST** (Berita Acara Serah Terima) documents goods/services receipt
- **BAST Details** provide document attachments and approval workflows
- **BAST Line Items** contain detailed item information with pricing
- **Invoices** link to BAST for payment processing
- **Invoice Details** provide comprehensive invoice line items
- Multi-currency support and approval workflows

---

## 11. Approval Workflows

**Domain Description**: Comprehensive approval workflow management for all business processes including reviewers, approval chains, and status tracking.

### ERD Diagram

```mermaid
erDiagram
    reviewers {
        bigint id PK
        varchar ref
        bigint company_id FK
        bigint department_id FK
        integer sort_no
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    
    reviewer_details {
        bigint id PK
        bigint reviewer_id FK
        bigint employee_id FK
        bigint substitute_id FK
        varchar position
        bigint currency_id FK
        numeric start_amount
        numeric end_amount
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    
    maintenance_approvals {
        bigint id PK
        bigint maintenance_id FK
        bigint employee_id FK
        varchar title
        varchar subtitle
        varchar status
        timestamp date
        bigint reviewer_detail_id FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    maintenances {
        bigint id PK
        bigint asset_count_id FK
        text rejection_reason
        text reason_for_maintenance
        bigint category_id FK
        varchar description
        varchar pic
        varchar status
        varchar asset_code
        varchar asset_type
        varchar schedule_code
        varchar pic_role
        varchar data_status
        double_precision maintenance_value
        double_precision net_book_value
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }
    
    maintenance_files {
        bigint id PK
        bigint maintenance_id FK
        varchar file_name
        varchar path
        bigint created_by FK
        bigint updated_by FK
        bigint deleted_by FK
        timestamp created_at
        timestamp updated_at
        timestamp deleted_at
    }

    companies ||--o{ reviewers : "has"
    departments ||--o{ reviewers : "has"
    reviewers ||--o{ reviewer_details : "contains"
    employees ||--o{ reviewer_details : "assigned_to"
    employees ||--o{ reviewer_details : "substitute_for"
    currencies ||--o{ reviewer_details : "amount_in"
    maintenances ||--o{ maintenance_approvals : "requires"
    maintenances ||--o{ maintenance_files : "has"
    employees ||--o{ maintenance_approvals : "approves"
    reviewer_details ||--o{ maintenance_approvals : "reviewed_by"
```

### Key Relationships
- **Reviewers** define approval hierarchies by company and department
- **Reviewer Details** specify individual reviewers with amount thresholds
- **Maintenance Approvals** track approval workflow for maintenance requests
- **Maintenances** represent maintenance requests requiring approval
- **Maintenance Files** store supporting documentation
- Flexible approval chains with substitute reviewers

---

## 12. System & Audit

**Domain Description**: System-level entities for audit trails, logging, caching, job management, and security features.

### ERD Diagram

```mermaid
erDiagram
    audits {
        bigint id PK
        varchar user_type
        bigint user_id
        varchar event
        varchar auditable_type
        bigint auditable_id
        text old_values
        text new_values
        text url
        inet ip_address
        varchar user_agent
        varchar tags
        timestamp created_at
        timestamp updated_at
    }
    
    activity_logs {
        bigint id PK
        varchar log_name
        text description
        bigint subject_id FK
        varchar subject_type
        bigint causer_id FK
        varchar causer_type
        json properties
        timestamp created_at
        timestamp updated_at
    }
    
    blocked_ips {
        bigint id PK
        varchar ip_address UK
        bigint created_by FK
        bigint updated_by FK
        timestamp created_at
        timestamp updated_at
    }
    
    cache {
        varchar key PK
        text value
        integer expiration
    }
    
    cache_locks {
        varchar key PK
        varchar owner
        integer expiration
    }
    
    failed_jobs {
        bigint id PK
        varchar uuid UK
        text connection
        text queue
        text payload
        text exception
        timestamp failed_at
    }
    
    jobs {
        bigint id PK
        varchar queue
        text payload
        smallint attempts
        integer reserved_at
        integer available_at
        integer created_at
    }
    
    job_batches {
        varchar id PK
        varchar name
        integer total_jobs
        integer pending_jobs
        integer failed_jobs
        text failed_job_ids
        text options
        integer cancelled_at
        integer created_at
        integer finished_at
    }
    
    sessions {
        varchar id PK
        bigint user_id
        varchar ip_address
        text user_agent
        text payload
        integer last_activity
    }
    
    password_reset_tokens {
        varchar email PK
        varchar token
        timestamp created_at
    }
    
    personal_access_tokens {
        bigint id PK
        varchar tokenable_type
        bigint tokenable_id
        varchar name
        varchar token UK
        text abilities
        timestamp last_used_at
        timestamp expires_at
        timestamp created_at
        timestamp updated_at
    }
    
    migrations {
        integer id PK
        varchar migration
        integer batch
    }

    users ||--o{ audits : "performs"
    users ||--o{ activity_logs : "causes"
    users ||--o{ blocked_ips : "creates"
    users ||--o{ blocked_ips : "updates"
    users ||--o{ sessions : "has"
    users ||--o{ personal_access_tokens : "has"
```

### Key Relationships
- **Audits** provide comprehensive change tracking for all entities
- **Activity Logs** track user activities and system events
- **Blocked IPs** manage security restrictions
- **Cache** and **Cache Locks** handle application caching
- **Jobs** and **Failed Jobs** manage background processing
- **Sessions** track user authentication
- **Personal Access Tokens** for API authentication
- **Migrations** track database schema changes

---

## 13. Appendix

### Cross-Domain Relationships

The following key relationships span multiple domains:

1. **Company-Centric Architecture**: All major entities are scoped to companies
2. **User Management**: Employees and users are linked across all domains
3. **Currency Support**: Multi-currency support throughout financial entities
4. **Location Hierarchy**: Asset locations and rooms are used across asset domains
5. **WBS Integration**: Work breakdown structures link projects to assets
6. **Approval Workflows**: Consistent approval patterns across all business processes

### Common Patterns

1. **Audit Fields**: Most entities include `created_by`, `updated_by`, `deleted_by`, `created_at`, `updated_at`, `deleted_at`
2. **Soft Deletes**: Many entities support soft deletion with `deleted_at` timestamps
3. **Status Management**: Consistent status and data_status fields across entities
4. **Multi-Currency**: Currency support with exchange rate management
5. **Approval Workflows**: Standardized approval processes with reviewer hierarchies

### Table Index

**Core Master Data (12 tables)**
- companies, currencies, departments, employees, users, roles, permissions, employee_has_companies, model_has_roles, model_has_permissions, role_has_permissions, menus, vendors

**Asset Management Core (6 tables)**
- asset_classes, asset_categories, asset_locations, asset_rooms, general_ledgers, exchange_rates

**Fixed Assets (8 tables)**
- fixed_assets, fixed_asset_depreciations, fixed_asset_depreciation_summaries, fixed_asset_depreciation_details, fixed_asset_purchases, fixed_asset_maintenances, fixed_asset_tags, fixed_asset_logs

**Non-Fixed Assets (7 tables)**
- non_fixed_assets, non_fixed_asset_depreciations, non_fixed_asset_depreciation_summaries, non_fixed_asset_depreciation_details, non_fixed_asset_purchases, non_fixed_asset_maintenances, non_fixed_asset_logs

**Asset Under Construction (3 tables)**
- auc_masters, auc_capitalizations, auc_capitalization_details

**Asset Counting & Inspection (6 tables)**
- asset_counts, action_plans, inspection_schedules, inspection_schedule_mails, nfam_inspection_schedules, nfam_inspection_schedule_mails

**Asset Lifecycle (6 tables)**
- asset_transfers, asset_retirements, asset_sales, asset_scraps, asset_missings, disposals

**Projects & WBS (3 tables)**
- asset_projects, wbs_masters, wbs_assignments

**Contracts & Leasing (7 tables)**
- contracts, lease_calculations, lease_calculation_details, rou_depreciations, rou_depreciation_details, base_amount_determinations, base_amount_determination_details, calculate_present_values

**BAST & Invoicing (4 tables)**
- basts, bast_details, bast_line_items, invoices, invoice_details

**Approval Workflows (5 tables)**
- reviewers, reviewer_details, maintenance_approvals, maintenances, maintenance_files

**System & Audit (12 tables)**
- audits, activity_logs, blocked_ips, cache, cache_locks, failed_jobs, jobs, job_batches, sessions, password_reset_tokens, personal_access_tokens, migrations

**Total: 107 tables**

This comprehensive ERD documentation provides a complete view of the Asset Management System database structure, supporting all aspects of asset lifecycle management from acquisition to disposal, with robust financial tracking, approval workflows, and audit capabilities.
