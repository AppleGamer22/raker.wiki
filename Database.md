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
For further information, please refer to the [`mongoexport` documentation](https://www.mongodb.com/docs/database-tools/mongoexport/).

```
mongoexport --db raker -c histories --out histories.json
mongoexport --db raker -c users --out users.json
```

# Restoring
For further information, please refer to the [`mongoimport` documentation](https://www.mongodb.com/docs/database-tools/mongoimport/).

```
mongoimport --db raker -c histories --file histories.json
mongoimport --db raker -c users --file users.json
```