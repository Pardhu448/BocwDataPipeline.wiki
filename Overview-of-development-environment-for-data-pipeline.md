Development environment for the Data Pipeline consists of the following components:

* _Airflow Instance:_ This local instance of airflow contains all the orchestration logic deinfed as DAGS
* _MongoDB Instance:_ Sample data from AWS document DB is populated in Mongo DB and is made available in development environment
* _Test data set in BigQuery:_ A test project is maintained in Google BigQuery to save processed data as part of development environment. Tests include validation of processed data under this test project.
