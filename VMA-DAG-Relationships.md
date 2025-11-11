## Monitoring/Fetch Records
```mermaid
graph TD;
    VMA[VMA UI] -- VendorInterfaces --> data_fetcher_scheduler[data_fetcher_scheduler DAG];
    data_fetcher_scheduler[data_fetcher_scheduler DAG] -- Triggers multiple DAGs daily --> data_fetcher[data_fetcher DAG];
    data_fetcher[data_fetcher DAG] -- Downloads files from vendor -->  A@{ shape: lin-cyl, label: "Airflow filesystem" };
    data_fetcher[data_fetcher DAG] -- Adds VendorFile rows --> B@{ shape: cyl, label: "VMA Database" };

```
### data_fetcher_scheduler DAG
#### generate_dag_run_conf task
Sends a large list of vendor configurations to the `data_fetcher DAG`
```
[...{
"dataload_profile_uuid":"5d460f9d-7414-4695-9018-b7d4f49698e3"
"filename_regex":"^\d+\.(22musblo)\.(inv|\d+\.inv)\.mrc"
"remote_path":"marc"
"vendor_code":"HARRAS-SUL"
"vendor_interface_name":"Harrassowitz - Music score Approval orders"
"vendor_interface_uuid":"bd5bc8aa-e05b-4eb3-b28a-3df1894bac6d"
"vendor_uuid":"bfb3b363-3f0d-5f27-81df-3650cf825717"
}...]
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