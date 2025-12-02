# Schedule for RIALTO data harvesting and publishing

## Author data
1. The rialto-orgs app runs an ETL process every Saturday at 1:00AM. This pulls the latest data from Profiles, FOLIO, and the Person API. 
2. The rialto-orgs app exports author data every Sunday at 1:00AM. This results in `authors.csv` and `authors_active.csv` files being put in the `/rialto-data` shared mount, to be available to the rialto-airflow harvest and publish_orcid_to_reports DAGs. 

## Publications data (for Publications and Open Access dashboards in Tableau)
1. The rialto-airflow harvest DAG runs weekly on Sunday at midnight. It currently takes at least 40 hours for the harvest DAG to complete. 
2. The `publish_to_reports` DAG runs weekly on Wednesday at midnight. This DAG re-populates the tables in the `rialto_reports` database. 
3. Tableau creates an "extract" from the `rialto_reports` database tables [DAILY? At what time?] and uses this for the dashboards. 

Data downloads in the RIALTO web app are created on the fly and thus will have the latest data from the rialto_reports database. 

## ORCID adoption data
1. The `publish_orcid_to_reports` DAG runs weekly on Sunday at midnight. It adds the latest statistics to the `orcid_integration_stats` table in the `rialto_reports` database and adds author ORCID data to the `author_orcids` table. 
2. Tableau creates an "extract" from the `rialto_reports` database table [DAILY? At what time?] and uses this for the dashboards.


