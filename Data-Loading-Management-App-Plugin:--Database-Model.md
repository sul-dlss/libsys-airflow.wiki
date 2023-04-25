```mermaid
---
title: Database Model for Data Loading Management App Plugin
---
erDiagram
    vendor ||--|| folio_organization : corresponds_to
    folio_organization ||--|{ folio_interface : uses
    vendor ||--|{ folio_interface : uses
    job_run ||--|| folio_interface : uses
    job_run }|--|| job_status : has 
    job_run ||--|{file : has
```