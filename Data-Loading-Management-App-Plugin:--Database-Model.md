```mermaid
---
title: Database Model for Data Loading Management App Plugin
---
erDiagram
    vendor ||--|| FOLIO_Organization : corresponds_to
    FOLIO_Organization ||--|{ FOLIO_Org_Interface : has_one_or_more
    vendor ||--|{ FOLIO_Org_Interface : knows_about
    vendor ||--|{ job_run : has
    job_run ||--|| FOLIO_Org_Interface : gets_credentials_from
    job_run }|--|| job_status : has 
    job_run ||--|{ file : has
```