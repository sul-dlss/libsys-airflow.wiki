```mermaid
---
title: Database Model for Vendor Load (Flask Plugin)
---
erDiagram
    VENDOR {
        string display_name
        string folio_organization_uuid
        string vendor_code_from_folio 
        string acquisitions_unit_from_folio
        boolean has_active_vendor_interfaces
    }
    VENDOR-INTERFACE {
        string vendor FK
        string display_name
        string folio_interface_uuid
        string folio_data_import_profile_uuid
        string folio_data_import_profile_name
        string file_pattern
        string remote_path
        integer processing_delay_in_days
        string processing_dag
        boolean active
    }
    FILE {
        string vendor_interface_id FK
        string vendor_filename
        datetime vendor_timestamp
        integer filesize
        enum status
    }
    FILE-PART {
        string file_id FK
        string file_name
        integer filesize
        enum status
    }
    DATALOAD {
        string vendor_interface_id FK
        string file_part FK
        datetime created
        string dag_run_id
        enum status
        datetime run_timestamp
        string additional_info 
    }
    folio_organization {
        string whatever_FOLIO_stores
        string interfaces FK
    }
    folio_org_interface {
        string whatever_FOLIO_stores
    }
    folio_data_import_profile {
        string whatever_FOLIO_stores
    }
    VENDOR ||--|{ VENDOR-INTERFACE : ""
    VENDOR ||--|| folio_organization : "gets info from"
    VENDOR-INTERFACE ||--|{ folio_org_interface : "gets info from"
    VENDOR-INTERFACE ||--|{ folio_data_import_profile : "gets info from"
    VENDOR-INTERFACE ||--|{ FILE : ""
    FILE ||--|{ FILE-PART : ""
    FILE-PART ||--|| DATALOAD : ""
    folio_organization ||--o{ folio_org_interface : ""
```