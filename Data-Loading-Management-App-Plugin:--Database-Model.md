```mermaid
---
title: Database Model for Data Loading Management App Plugin
---
erDiagram
    vendor ||--|| folio_organization : corresponds_to
    FOLIO_organization ||--|{ FOLIO_interface : uses
    vendor ||--|{ FOLIO_interface : uses
    vendor ||--|{ job_run : uses
    job_run ||--|| FOLIO_interface : uses
    job_run }|--|| job_status : has 
    job_run ||--|{ file : has
```