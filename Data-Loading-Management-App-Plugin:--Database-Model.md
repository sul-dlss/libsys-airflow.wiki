```mermaid
---
title: Database Model for Data Loading Management App Plugin
---
erDiagram
    vendor ||--|| FOLIO_Organization : corresponds_to
    FOLIO_Organization ||--|{ FOLIO_Org_Interface : uses
    vendor ||--|{ FOLIO_Org_Interface : uses
    vendor ||--|{ job_run : uses
    job_run ||--|| FOLIO_Org_Interface : uses
    job_run }|--|| job_status : has 
    job_run ||--|{ file : has
```