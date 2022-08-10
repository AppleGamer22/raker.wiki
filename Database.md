# Docker Compose YAML
The following `docker-compose.yml` configuration configuration will create a MongoDB container that syncs the data to the host's `database` folder and is accessible via TCP port 27017.

```yml
version: "3"
services:
  database:
    container_name: database
    image: mongo:5.0.8
    volumes:
      - ./database/:/data/db
    ports:
      - 27017:27017
```

* If `docker compose up -d database` refuses to start due the `database` directory permissions, it may be the case that the directory ownership was changed on the guest. I managed to get around by running the following command:

```
sudo chown -R $USER:$USER database
```

* Acquiring a MongoDB shell:

```
docker exec -it database mongosh
```

# Backing-up
For further information, please refer to the [MongoDB Database Tools Documentation](https://www.mongodb.com/docs/database-tools/mongodump/).

* A JSON archive for each MongoDB collection:

```
mongoexport --db raker -c histories --out histories.json
mongoexport --db raker -c users --out users.json
```

* A binary archive for the entire database:

```
mongodump --archive="raker-db" --db=raker
```