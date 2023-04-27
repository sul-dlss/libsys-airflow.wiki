```mermaid
---
title: Database Model for Data Loading Management App Plugin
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
        string file_pattern
        string remote_path
        integer processing_delay_in_days
        boolean active
        string airflow_job_url_if_possible
    }
    FILE {
        string vendor_interface_id FK
        string filename
        datetime vendor_timestamp
        integer filesize
        enum status
    }
    DATALOAD {
        string vendor_interface_id FK
        string file_id FK
        datetime created
        string airflow_job_run_url_if_possible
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
    VENDOR ||--|{ VENDOR-INTERFACE : ""
    VENDOR ||--|| folio_organization : "gets info from"
    VENDOR-INTERFACE ||--|{ folio_org_interface : "gets info from"
    VENDOR-INTERFACE ||--|{ FILE : ""
    FILE ||--|| DATALOAD : ""
    folio_organization ||--|{ folio_org_interface : ""
```