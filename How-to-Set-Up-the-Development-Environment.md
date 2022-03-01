1. Install Docker and Docker Compose.
2. Clone the repo if not already and do a git pull.
3. Open a terminal window and cd into the project directory and check out the branch **CS520**.
4. Do a `docker-compose up -d` from the root directory of the project.
5. Wait for a couple of minutes for all the instances to fire up. Do a `docker ps` to check if all containers are running.
6. From the same terminal window, do `sh startup.sh` to initialize the database.