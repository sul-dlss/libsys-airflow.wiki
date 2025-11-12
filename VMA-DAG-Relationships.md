## Monitoring/Fetch Records
```mermaid
graph TD;
    VMA[VMA UI] -- VendorInterfaces --> data_fetcher_scheduler[data_fetcher_scheduler DAG];
    data_fetcher_scheduler[data_fetcher_scheduler DAG] -- Triggers multiple DAGs daily --> data_fetcher[data_fetcher DAG];
    data_fetcher[data_fetcher DAG] -- Downloads files from vendor -->  A@{ shape: lin-cyl, label: "Airflow filesystem" };
    data_fetcher[data_fetcher DAG] -- Adds VendorFile rows --> B@{ shape: cyl, label: "VMA Database" };
    data_fetcher[data_fetcher DAG] -- Creates or updates Connection for vendor interface -->  C@{ shape: cyl, label: "Airflow Database" };

```
## Processing/sending to Data Import
```mermaid
graph TD;
     B@{ shape: cyl, label: "VMA Database" } -- VendorFiles and VendorInterfaces --> folio_processing_scheduler[folio_processing_scheduler DAG];
     folio_processing_scheduler[folio_processing_scheduler DAG] -- Triggers multiple DAGs hourly --> default_data_processor[default_data_processor DAG];
     A@{ shape: lin-cyl, label: "Airflow filesystem" } -- File is read from filesystem --> default_data_processor[default_data_processor DAG];
     default_data_processor[default_data_processor DAG] <-- Creates a Data Import Job with File --> FOLIO;
     default_data_processor[default_data_processor DAG] -- Updates VendorFile --> B@{ shape: cyl, label: "VMA Database" };
```