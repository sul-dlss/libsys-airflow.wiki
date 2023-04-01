## High-level Data Loading Pipeline 

```mermaid
flowchart LR
vendorApp([Vendor Management App]) -.- daily(Daily DAG queries Vendor App)
daily(Daily DAG queries Vendor App) --> DynamicDAG1(Gobi YANKEE DAG Run) -.-> FOLIO{{Okapi API}}
daily(Daily DAG queries Vendor App) --> DynamicDAG2(Gobi YANKEE_APPR DAG Run)  -.-> FOLIO{{Okapi API}}
daily(Daily DAG queries Vendor App) --> DynamicDAG3(Gobi YANKEE_EBOOK DAG Run) -.-> FOLIO{{Okapi API}}
daily(Daily DAG queries Vendor App) --> DynamicDAG4(Harrassowitz HARRAS_E DAG Run) -.-> FOLIO{{Okapi API}}
daily(Daily DAG queries Vendor App) --> DynamicDAG5(Harrassowitz HARRAS_ESUB DAG Run) -.-> FOLIO{{Okapi API}}
daily(Daily DAG queries Vendor App) --> DynamicDAG6(Caslini CASALINI_EDAG DAG Run) -.-> FOLIO{{Okapi API}}
daily(Daily DAG queries Vendor App) --> DynamicDAG7(Caslini CAS_ILIBRI DAG Run) -.-> FOLIO{{Okapi API}}
daily(Daily DAG queries Vendor App) --> DynamicDAG8(Amalivre AMALIV_E DAG Run) -.-> FOLIO{{Okapi API}}
```

