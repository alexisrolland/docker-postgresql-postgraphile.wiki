# Table of Content
* [Introduction](#introduction)
* [Requirements](#requirements)
  * [Install Docker and Docker Compose on Linux](#install-docker-and-docker-compose-on-linux)
  * [Install Docker on Windows Pro](#install-docker-on-windows-pro)
  * [Install Docker on Windows Home](#install-docker-on-windows-home)
* [Database Docker Image](#database-docker-image)
  * [Create Database Scripts](#create-database-scripts)
  * [Create PostgreSQL Dockerfile](#create-postgresql-dockerfile)
* [Docker Configuration](#docker-compose-configuration)
  * [Create Docker Volume](#create-docker-volume)
  * [Create Docker Network](#create-docker-volume)
  * [Create Configuration File](#create-configuration-file)
  * [Create Docker Compose File](#create-docker-compose-file)
* [Run Containers](#run-containers)
* [Tests GraphQL API](#test-graphql-api)

# Introduction
The objective of this tutorial is to describe step by step how to create a GraphQL API using **Docker**, **PostgreSQL** and **Postgraphile**. It has been developed and tested on:
* Linux
* Windows Pro
* Windows Home

A the end of this tutorial, you will have a GraphQL API exposing data from a PostgreSQL database, both running locally on your machine in separate Docker containers.

![Architecture](https://github.com/alexisrolland/docker-postgresql-postgraphile/blob/master/doc/architecture.png)

# Requirements
Install Docker and Docker Compose on your machine if you don't already have it:
* [Install Docker and Docker Compose on Linux](#install-docker-and-docker-compose-on-linux)
* [Install Docker on Windows Pro](#install-docker-on-windows-pro)
* [Install Docker on Windows Home](#install-docker-on-windows-home)

## Install Docker and Docker Compose on Linux
### Docker
Add the Docker repository to your Linux repository. Execute the following commands in a terminal window.
```shell
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

Install Docker Community Edition.
```shellsession
$ sudo apt-get update
$ sudo apt-get install docker-ce
```

Add your user to the docker group to setup its permissions. **Make sure to restart your machine after executing this command.**
```shell
$ sudo usermod -a -G docker <username>
```

Test your Docker installation. Executing the following command will automatically download the `hello-world` Docker image if it does not exist and run it.
```shell
$ docker run hello-world
```

Remove the `hello-world` image once you're done.
```shell
$ docker image ls
$ docker rmi -f hello-world
```

### Docker Compose
Docker Compose helps you to run a network of several containers at once thanks to configuration files instead of providing all arguments in the command line interface. It makes it easier to manage your containers as command lines can become very long and unreadable due to the high number of arguments.

Execute the following command in a terminal window.
```shell
$ sudo apt install docker-compose
```

## Install Docker on Windows Pro
### Docker Desktop for Windows
Install Docker Community Edition for Windows from the following the URL: [Docker Desktop for Windows](https://hub.docker.com/editions/community/docker-ce-desktop-windows). Just follow the default installation settings. It comes automatically with Docker Compose.

## Install Docker on Windows Home
### Docker Toolbox for Windows
Install Docker Toolbox for Windows from the following the URL: [Docker Toolbox for Windows](https://docs.docker.com/toolbox/overview).  Just follow the default installation settings. It comes automatically with Docker Compose.

# Database Docker Image
## Create Database Scripts
The database will contain two tables:
* `parent_table`
* `child_table`

There is a relationship between `parent_table` and `child_table` as one parent record can have one or several children records. It is a "one-to-many" relationship (one parent, many children). The `parent_table_id` column in the `child_table` will be used as a foreign key of the `parent_table`.

![Data Model](https://github.com/alexisrolland/docker-postgresql-postgraphile/blob/master/doc/data_model.png)

In the project repository, create the folders and file `/docker-postgresql-postgraphile/db/init/00-database.sql`. It should contain the following script that will create the database when the container starts.
```sql
\connect my_database;

CREATE SCHEMA my_schema;
CREATE TABLE my_schema.parent_table (
    id SERIAL PRIMARY KEY,
    name TEXT,
    description TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

COMMENT ON TABLE my_schema.parent_table IS
'Provide a description for your parent table.';

CREATE TABLE my_schema.child_table (
    id SERIAL PRIMARY KEY,
    name TEXT,
    description TEXT,
    created_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    parent_table_id INTEGER NOT NULL REFERENCES my_schema.parent_table(id)
);

COMMENT ON TABLE my_schema.child_table IS
'Provide a description for your child table.';
```

Create the file `/docker-postgresql-postgraphile/db/init/01-data.sql`. It will be used to populate the database previously created when the container starts. Note that restarting the container several times will not recreate the database or reinsert the data. It is done only the first time when the database is initialized.
```sql
\connect my_database;

INSERT INTO my_schema.parent_table (name, description) VALUES
('Parent name 1', 'Parent description 1'),
('Parent name 2', 'Parent description 2'),
('Parent name 3', 'Parent description 3');

INSERT INTO my_schema.child_table (name, description, parent_table_id) VALUES
('Child name 1', 'Child description 1', 1),
('Child name 2', 'Child description 2', 2),
('Child name 3', 'Child description 3', 3);
```

## Create PostgreSQL Dockerfile
Create the file `/docker-postgresql-postgraphile/db/Dockerfile`. It contains the instructions to indicate which base Docker image to use and to copy the database initialization scripts inside the container.
```dockerfile
FROM postgres:alpine
COPY ./init/ /docker-entrypoint-initdb.d/
```

# Docker Configuration
## Create Docker Volume
Due to Docker compatibility issues on Windows machines, I recommend to manually create a Docker volume instead of directly mounting external folders in your Docker containers. This volume will be used to persist the data stored in the PostgreSQL database. Execute the following command.

```
$ docker volume create my-db-volume
```

## Create Docker Network
This custom network is used to connect the different containers between each others.
```
$ docker network create my-network
```

## Create Configuration File
Create a text file named .env at the root of the repository using the template below. This file is used by Docker Compose to load configuration parameters into environment variables. Make sure to update the postgres user password for both POSTGRES_PASSWORD and DATABASE_URL parameters..
```
# DB
# Parameters used by my-db container
POSTGRES_DB=my_database
POSTGRES_USER=postgres
POSTGRES_PASSWORD=change_me

# GRAPHQL
# Parameters used by my-graphql container
DATABASE_URL=postgres://postgres:change_me@db:5432/my_database
```

## Create Docker Compose File
Finally create the file `/docker-postgresql-postgraphile/docker-compose.yml`. It contains the configuration to use when starting the containers with Docker Compose.
```yml
version: '3'
services:

  db:
    container_name: my-db
    restart: always
    image: my-db
    build:
      context: ./db
    volumes:
      - my-db-volume:/var/lib/postgresql/data
    env_file:
        - ./.env
    networks:
      - default
    ports:
      - 5432:5432

  graphql:
    container_name: my-graphql
    restart: always
    image: graphile/postgraphile
    env_file:
      - ./.env
    depends_on:
      - db
    networks:
      - default
    ports:
      - 5433:5433
    command: ["postgraphile", "--connection", "${DATABASE_URL}", "--port", "5433", "--schema", "my_schema"]

networks:
  default:
    external:
      name: my-network

volumes:
  my-db-volume:
    external: true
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

# Run Containers
Finally, you can build your images and run your containers all at once using the following Docker Compose command from the root of the project (where you have the file `docker-compose.yml`):
```shell
$ cd docker-postgresql-postgraphile
$ docker-compose up
```

## Tips
You can run containers in the background as daemon with the command:
```shell
$ cd docker-postgresql-postgraphile
$ docker-compose up -d
```

To re-initialize the database, you would have to run the following commands. Make sure you kill the existing running containers.
```shell
$ cd docker-postgresql-postgraphile

# Stop running containers
$ docker-compose down

# Delete and recreate volume
$ docker volume rm my-db-volume
$ docker volume create my-db-volume

# Delete database image to force rebuild
$ docker rmi my-db

# Run containers (will automatically rebuild the image)
$ docker-compose up
```

You can also containers one by one by specifying their names.
```shell
$ docker-compose up db
$ docker-compose up graphql
```

# Tests GraphQL API