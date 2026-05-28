In the first version of rialto-airflow we were pulling all publications from all platforms and working with the complete set of JSON metadata every week. This meant that a new database was created from scratch every week. In addition to putting a strain on our use of platform APIs, this meant we had to repeat some of the same work every week, and it was difficult to do routine backups of the database (since the name was always changing).

In June 2026 we moved to "incremental" harvesting which ensures that we query for new records from platforms where possible, when the `harvest_incremental` DAG runs. But since not all platforms pulling updated records, we wanted an option to trigger a full reharvest of all the metadata. This is achieved by using the Full Harvest when manually starting a harvest_incremental DAG run in the Airflow user interface.

<img alt="Screenshot 2026-05-28 at 1 16 19 PM" src="https://github.com/user-attachments/assets/4859e0e7-6f12-4ac9-aae5-acb30d81848f" />
