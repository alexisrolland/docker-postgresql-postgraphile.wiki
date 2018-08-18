# Create Database Scripts
The database will contain two tables:
* `parent_table`
* `child_table`

There is a relationship between `parent_table` and `child_table` as one parent record can have one or several children records. It is a "one-to-many" relationship (one parent, many children). The `parent_table_id` column in the `child_table` will be used as a foreign key of the `parent_table`.

![Data Model](https://github.com/alexisrolland/docker-postgresql-postgraphile/blob/master/doc/data_model.png)

In the project repository, create the folders and file `/docker-postgresql-postgraphile/db/init/00-database.sql`. It should contain the following script that will create the database when the container starts.
```sql
CREATE DATABASE your_database;

\connect your_database;

CREATE SCHEMA your_schema;
CREATE TABLE your_schema.parent_table (
    id SERIAL PRIMARY KEY,
    name TEXT,
    description TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

COMMENT ON TABLE your_schema.parent_table IS
'Provide a description for your parent table.';

CREATE TABLE your_schema.child_table (
    id SERIAL PRIMARY KEY,
    name TEXT,
    description TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    parent_table_id INTEGER NOT NULL REFERENCES your_schema.parent_table(id)
);

COMMENT ON TABLE your_schema.child_table IS
'Provide a description for your child table.';
```

Create the file `/docker-postgresql-postgraphile/db/init/01-data.sql`. It will be used to populate the database previously created when the container starts. Note that restarting the container several times will not recreate the database or reinsert the data. It is done only the first time when the database is initialized.
```sql
\connect your_database;

INSERT INTO your_schema.parent_table (name, description) VALUES
('Parent name 1', 'Parent description 1'),
('Parent name 2', 'Parent description 2'),
('Parent name 3', 'Parent description 3');

INSERT INTO your_schema.child_table (name, description, parent_table_id) VALUES
('Child name 1', 'Child description 1', 1),
('Child name 2', 'Child description 2', 2),
('Child name 3', 'Child description 3', 3);
```

# Create PostgreSQL Dockerfile
Create the file `/docker-postgresql-postgraphile/db/Dockerfile`. It contains the instructions to indicate which base Docker image to use and to copy the database initialization scripts inside the container.
```dockerfile
FROM postgres:10.4-alpine
COPY ./init/ /docker-entrypoint-initdb.d/
```

# Create Docker Compose File
Finally create the file `/docker-postgresql-postgraphile/docker-compose.yml`. It contains the configuration to use when starting the containers with Docker Compose.
```yml
version: '3'
services:

  db:
    container_name: psql
    restart: always
    image: psql
    build:
      context: ./db
    volumes:
      - ./db/data/:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: 1234  # To be moved to environment file
      POSTGRES_DATABASE: your_database
    expose:
      - 5432
    ports:
      - 5432:5432
    networks:
      - psql-pgql

  graphql:
    container_name: pgql
    restart: always
    image: graphile/postgraphile
    depends_on:
      - db
    environment:
      DATABASE_URL: postgres://postgres:1234@db:5432/your_database # To be moved to environment file
    expose:
      - 5000
    ports:
      - 5000:5000
    command: ["postgraphile", "--connection", $DATABASE_URL, "--host", "0.0.0.0", "--port", "5000", "--schema", "your_schema"]
    links:
      - db
    networks:
      - psql-pgql

networks:
  psql-pgql:
```

### Parameters description
<table>
<tr><th>Parameter</th><th>Description</th></tr>
<tr><td><b>db & graphql</b></td><td>Names of the services run by Docker Compose.</td></tr>
<tr><td><b>container_name</b></td><td>Guess what? It's the container name!</td></tr>
<tr><td><b>image</b></td><td>Name of the image to use to run the container.</td></tr>
<tr><td><b>build</b></td><td>When a build context is provided, Docker Compose will build a custom image using the Dockerfile located in the context folder.</td></tr>
<tr><td><b>context</b></td><td>Indicates the folder where to find the Dockerfile to build the image.</td></tr>
<tr><td><b>volumes</td><td>Mapping between the project folder on your host machine and the PostgreSQL folder in your container, in format <b>host_folder:container_folder</b>.<br><br>All the files generated in the <b>container_folder</b> will be copied in the <b>host_folder</b> so that you can preserve and retrieve your data when stopping/restarting the container.<br><br> Replace the host folder by the destination of your choice. If it does not exist it will be automatically created.</td></tr>
<tr><td><b>environment</td><td>Environment variables for the container. <b>POSTGRES_PASSWORD</b> sets the password of PostgreSQL superuser. Value is <b>1234</b> in the example above but you should pick a stronger password of your choice. This variable should not be written in the docker-compose file but rather in a .env file which must not be committed in your Git repository.</td></tr>
<tr><td><b>expose</b></td><td>Port number of the container to be exposed to the outside.</td></tr>
<tr><td><b>ports</td><td>Port, mapping between the port of your host machine and the port of your container, in format <b>host_port:container_port</b>.</td></tr>
<tr><td><b>networks</td><td>Networks are used to group and connect containers as part of a same network.</td></tr>
<tr><td><b>command</td><td>Command to be executed after the container starts. Each argument must be provided in a separate list item.</td></tr>
</table>

# Run Your Containers
Finally, you can build your images and run your containers all at once using the following Docker Compose command from the root of the project (where you have `docker-compose.yml`):
```shell
$ cd docker-postgresql-postgraphile
$ docker-compose up
```

### Some more tips
If you have already built your images but want to force Docker Compose to rebuild them, you can do it with the following command.
```shell
$ docker-compose up --build
```

If you want to re-initialize the database, you would have to delete the files stored in your host machine as per the `volumes` configuration we indicated in the file `docker-compose.yml`.
```shell
$ cd docker-postgresql-postgraphile/db
$ sudo rm -R data
```

You can also run services independently by specifying their names.
```shell
$ docker-compose up db
$ docker-compose up graphql
```

# Next
Now your containers are running and you can test the GraphQL API.
* ### [Test GraphQL API](https://github.com/alexisrolland/docker-postgresql-postgraphile/wiki/Test-GraphQL-API)