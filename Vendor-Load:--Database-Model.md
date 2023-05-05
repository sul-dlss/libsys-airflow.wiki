```mermaid
---
title: Database Model for Vendor Load (Flask Plugin)
---
erDiagram
    VENDORS {
        integer id
        string display_name
        string folio_organization_uuid
        string vendor_code_from_folio 
        string acquisitions_unit_from_folio
        boolean has_active_vendor_interfaces
    }
    VENDOR_INTERFACES {
        integer id
        integer vendor_id FK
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
    VENDOR_FILES {
        integer id
        integer vendor_interface_id FK
        datetime created
        datetime updated
        string vendor_filename
        integer filesize
        datetime vendor_timestamp
        datetime loaded_timestamp
        enum status
    }
    VENDOR_FILE_PARTS {
        integer id
        integer vendor_file_id FK
        datetime created
        datetime updated
        string file_name
        integer filesize
        datetime loaded
        enum status
    }
    VENDOR_DATALOADS {
        integer id
        integer vendor_interface_id FK
        integer vendor_file_part_id FK
        datetime created
        datetime updated
        datetime run_began
        datetime run_ended
        string dag_run_id
        enum status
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
    VENDORS ||--|{ VENDOR_INTERFACES : ""
    VENDORS ||--|| folio_organization : "gets info from"
    VENDOR_INTERFACES ||--|{ folio_org_interface : "gets info from"
    VENDOR_INTERFACES ||--|{ folio_data_import_profile : "gets info from"
    VENDOR_INTERFACES ||--|{ VENDOR_FILES : ""
    VENDOR_FILES ||--|{ VENDOR_FILE_PARTS : ""
    VENDOR_FILE_PARTS ||--|| VENDOR_DATALOADS : ""
    VENDOR_INTERFACES |{--|| VENDOR_DATALOADS : "used by"
    folio_organization ||--o{ folio_org_interface : ""
```