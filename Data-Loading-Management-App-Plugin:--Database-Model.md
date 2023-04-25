```mermaid
---
title: Database Model for Data Loading Management App Plugin
---
erDiagram
    organization }|--|{ interface : places
    job_run }|--|| interface : uses
    job_run }|--|| job_status : has 
    job_run }|--|{file : has
```