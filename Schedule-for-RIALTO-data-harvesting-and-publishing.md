## Author data
1. The rialto-orgs app runs an ETL process every Saturday at 1:00AM. This pulls the latest data from Profiles, FOLIO, and the Person API. 
2. The rialto-orgs app exports author data every Sunday at 1:00AM. This results in `authors.csv` and `authors_active.csv` files being put in the `/rialto-data` shared mount, to be available to the rialto-airflow `harvest` and `publish_orcid_to_reports` DAGs. 

## Publications data (for Publications and Open Access dashboards in Tableau)
1. The rialto-airflow harvest DAG runs weekly on Sunday at midnight. It currently takes at least 40 hours for the harvest DAG to complete. 
2. The `publish_to_reports` DAG runs weekly on Wednesday at midnight. This DAG re-populates the tables in the `rialto_reports` database. It also generates new CSV files to be made available as downloads in the RIALTO web app. 
3. Tableau creates an "extract" from the `rialto_reports` database tables, which runs daily at 2:00am Pacific, and uses this for the dashboards. 

## ORCID adoption data
1. The `publish_orcid_to_reports` DAG runs weekly on Sunday at midnight. It adds the latest statistics to the `orcid_integration_stats` table in the `rialto_reports` database and adds author ORCID data to the `author_orcids` table. 
2. Tableau creates an "extract" from the `rialto_reports` database table, which runs daily at 2:00am Pacific, and uses this for the dashboards.


