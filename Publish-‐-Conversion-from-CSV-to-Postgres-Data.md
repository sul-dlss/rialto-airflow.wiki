During the Q2-Q3 2025 workcycles, the team starting moving the publish data steps used to send data to the Tableau dashboards from CSV files uploaded to Google Drive into Postgres tables in a fixed database.

This process was done incrementally, with CSV files being ported over to Postgres tables.  Along the way, code was either changed or removed.  In some cases, it could be useful to refer back to the excised code.  Here are some pointers to do this:

- Removal of publications.csv writing code for the Publications dashboard: https://github.com/sul-dlss/rialto-airflow/pull/528
- Removal of entire publish-data-quality DAG and all of the CSV files that were produced for it: https://github.com/sul-dlss/rialto-airflow/pull/530