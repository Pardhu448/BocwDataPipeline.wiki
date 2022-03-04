# Build custom Airflow image:
   1. Install Mongo-Tools to be able to dump data from MongoDB server 
   2. Reassign UID inside airflow to that of Host to fix permission issues in Airflow to access shared Volumes
   3. Command in shell at Root git folder: `docker build --build-arg DOCKER_UID=$(id -u) --rm -t custom-airflow .` 
