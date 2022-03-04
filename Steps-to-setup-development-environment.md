a) Create folders for DB and intermedaite mongo data dump:
   1. Command: `mkdir data/bocw-mongodb`
   2. we need to delete and recreate this DB folder each time we spin airflow for development(may be can fix it later)

b) Build custom Airflow image:
   1. Install Mongo-Tools to be able to dump data from MongoDB server 
   2. Reassign UID inside airflow to that of Host to fix permission issues in Airflow to access shared Volumes
   3. Command: `docker build --build-arg DOCKER_UID=$(id -u) --rm -t custom-airflow .` 

c) Build and connect Custom Airflow, MongoDB and Mongo Seed DB ():
   1. We use custom Airflow image built in the previous step to build and run our Tasks/Dags
   2. MongoDB is used as a proxy to AWS Document DB for development environment
   3. MongoDBInit DB is used to load test data into MongoDB 
   4. Command: `docker-compose up -d` 

d) Register Admin user roles in Airflow:
   1. `docker exec airflow airflow users create --username admin --password admin --role Admin --firstname user1 --lastname user1 --email admin@email.com`

e) Go to 'localhost:8080' on browser to see Airflow login page. Enter username and password as admin

f) To run tasks in BoCW_Pipeline_Dev dag, enable it and click on 'Trigger Dag' in 'Actions'. This triggers downlowding data from MongoDB and load it into BigQuery data set 


