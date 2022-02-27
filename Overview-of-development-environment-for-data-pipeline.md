Development environment for the Data Pipeline consists of the following components:
* Airflow Instance: This local instance of airflow contains all the orchestration logic deinfed as DAGS
* MongoDB Instance: Sample data from AWS document DB is populated in Mongo DB and is made available in development environment
* Test data set in BigQuery: A test project is maintained in Google BigQuery to save processed data as part of development environment. Tests include validation of processed data under this test project.
