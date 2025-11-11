## Monitoring/Fetch Records
```mermaid
graph TD;
    VMA[VMA UI] -- VendorInterfaces --> data_fetcher_scheduler[data_fetcher_scheduler DAG];
    data_fetcher_scheduler[data_fetcher_scheduler DAG] -- Triggers multiple DAGs daily --> data_fetcher[data_fetcher DAG];
    data_fetcher[data_fetcher DAG] -- Downloads files from vendor -->  A@{ shape: lin-cyl, label: "Airflow filesystem" };
    data_fetcher[data_fetcher DAG] -- Adds VendorFile rows --> B@{ shape: cyl, label: "VMA Database" };

```

## Processing/sending to Data Import
```mermaid


```