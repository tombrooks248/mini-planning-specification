# mini-planning-specification

Dataset specifications for the mini planning data pipeline.

This repo defines what datasets exist and where to collect them from. The `specification/dataset.csv` file is read at DAG parse time by the airflow-dags repo to dynamically generate collection pipelines.

## Adding a new dataset

Add a row to `specification/dataset.csv` with:
- `dataset` — unique identifier for the dataset
- `collection` — which collection group it belongs to
- `name` — human-readable name
- `description` — what the dataset contains
- `source_url` — public URL to fetch the data from

Push to `main` and the next time Airflow parses DAGs, a new pipeline will appear.
