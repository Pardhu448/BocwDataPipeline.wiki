
### Steps for Initial setup:
a) Create folders for dev Mongo DB:(Optional)
   1. **Command:** `mkdir data/bocw-mongodb`

b) Build custom Airflow image:
   1. Install Mongo-Tools to be able to dump data from MongoDB server 
   2. Reassign UID inside airflow to that of Host to fix permission issues in Airflow to access shared Volumes
   3. **Command:** `docker build --build-arg DOCKER_UID=$(id -u) --rm -t custom-airflow .` 

c) Build and connect Custom Airflow, MongoDB and Mongo Seed DB (to load initial seed data into dev mongo DB):
   1. We use custom Airflow image built in the previous step to build and run our Tasks/Dags
   2. MongoDB is used as a proxy to AWS Document DB for development environment
   3. MongoDBInit DB is used to load test data into MongoDB 
   4. **Command:** `docker-compose up -d` 

d) Register Admin user roles in Airflow:
   1. `docker exec airflow airflow users create --username admin --password admin --role Admin --firstname user1 --lastname user1 --email admin@email.com`

e) Go to 'localhost:8080' on browser to see Airflow login page. Enter username and password as admin

f) Import airflow variables required for this project from here '/dags/airflowVariables.json'

g) To run tasks in BoCW_Pipeline_Dev dag, enable it and click on 'Trigger Dag' in 'Actions'. This triggers downlowding data from MongoDB and load it into BigQuery data set 

h) To stop the setup after initial devlopment, run `docker-compose down` in the root folder

### Steps invovled in subsequent runs (after initial setup is done once):
a) Spin up all the containers required: `docker-compose up`

b) In a new terminal, run command(this can be fixed to persist admin user later): `docker exec airflow airflow users create --username admin --password admin --role Admin --firstname user1 --lastname user1 --email admin@email.com`

c)Import airflow variables required for this project from here '/dags/airflowVariables.json'

d) Write new dags and test them by running on web UI
