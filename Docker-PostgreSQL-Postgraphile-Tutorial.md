The objective of this tutorial is to describe step by step how to create a GraphQL API using **Docker**, **PostgreSQL** and **Postgraphile**. It has been developed and tested on a virtual machine running **Linux Ubuntu 18.04 LTS**.

A the end of this tutorial, you will have a GraphQL API exposing data from a PostgreSQL database, both running locally on your machine in separate Docker containers.

![Architecture](https://github.com/alexisrolland/docker-postgresql-postgraphile/blob/master/doc/architecture.png)

# Install Docker
Add the Docker repository to your Linux repository. Execute the following commands in a terminal window.
```
$ sudo apt-get update
$ sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
$ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

Install Docker Community Edition.
```
$ sudo apt-get update
$ sudo apt-get install docker-ce
```

Add your user to the `docker` group to setup permissions. **Make sure to restart your machine after executing this command.**
```
$ sudo usermod -a -G docker <username>
```

Test your Docker installation. Executing the following command will automatically download the `hello-world` Docker image if it does not exist and run it.
```
$ docker run hello-world
```

Remove the `hello-world` image once you're done.
```
$ docker image ls
$ docker rmi -f hello-world
```

# Run PostreSQL Docker image
The following command downloads a [PostgreSQL docker image](https://hub.docker.com/_/postgres/) based on Alpine. Alpine is a minimal Linux distribution widely used for containers.
```
$ docker pull postgres:alpine
```

Run a Docker container using the `postgres:alpine` image. In order to preserve the database and data created in the container, the image must be run with the following parameters:
```
$ docker run --name psql -v /home/user/project/postgresql/data:/var/lib/postgresql/data -e POSTGRES_PASSWORD=1234 -p 5432:5432 -d postgres:alpine
```

**Parameters description:**
<table>
<tr><th>Parameter</th><th>Description</th></tr>
<tr><td><b>--name</b></td><td>Name of the container. Value is <b>psql</b> in the example above but you can pick a name of your choice.</td></tr>
<tr><td><b>-v</td><td>Volume, mapping between the project folder on your host machine and the PostgreSQL folder in your container, in format <b>host_folder:container_folder</b>.<br><br>All the files generated in the <b>container_folder</b> will be copied in the <b>host_folder</b> so that you can preserve and retrieve your data when stopping/restarting the container.<br><br> Replace the host folder by the destination of your choice. If it does not exist it will be automatically created.</td></tr>
<tr><td><b>-e</td><td>Environment variables for the container. <b>POSTGRES_PASSWORD</b> sets the password of PostgreSQL superuser. Value is <b>1234</b> in the example above but you should pick a stronger password of your choice.</td></tr>
<tr><td><b>-p</td><td>Port, mapping between the port of your host machine and the port of your container, in format <b>host_port:container_port</b>.</td></tr>
<tr><td><b>-d</td><td>Run the container as a deamon.</td></tr>
<tr><td><b>postgres:alpine</b></td><td>Name of the Docker image to use to run the container.</td></tr>
</table>

# Create PostgreSQL database
The database will contain two tables:
* `parent_table`
* `child_table`

There is a relationship between `parent_table` and `child_table` as one parent record can have one or several children records. It is a "one-to-many" relationship (one parent, many children). The `parent_table_id` column in the `child_table` will be used as a foreign key of the `parent_table`.

![Data Model](https://github.com/alexisrolland/docker-postgresql-postgraphile/blob/master/doc/data_model.png)

## Install psql client
Install the `psql` client to connect to the container running PostgreSQL. This will allow us to execute SQL statements on the container.
```
$ sudo apt-get install postgresql-client
```

## Create database and tables
The following command opens a connection to the PostgreSQL container. When prompted for the password, type the value you used for the **POSTGRES_PASSWORD** parameter.
```
psql -h 0.0.0.0 -p 5432 -U postgres
```

**Parameters description:**
<table>
<tr><th>Parameter</th><th>Description</th></tr>
<tr><td><b>-h</b></td><td>Host, defaulted to <b>0.0.0.0</b> since the container runs on your local machine.</td></tr>
<tr><td><b>-p</td><td>Port, the port opened in the previous step is <b>5432</b> which is the default port for PostgreSQL.</td></tr>
<tr><td><b>-U</td><td>User, the database superuser is <b>postgres</b> by default.</td></tr>
</table>

Execute the following SQL statements to create the database and tables:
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

## Insert data
Execute the following SQL statements to populate the tables with some dummy data.
```sql
INSERT INTO your_schema.parent_table (name, description) VALUES
('Parent name 1', 'Parent description 1'),
('Parent name 2', 'Parent description 2'),
('Parent name 3', 'Parent description 3');

INSERT INTO your_schema.child_table (name, description, parent_table_id) VALUES
('Child name 1', 'Child description 1', 1),
('Child name 2', 'Child description 2', 2),
('Child name 3', 'Child description 3', 3);
```

Verify data was correctly inserted with the following SQL statement.
```sql
SELECT A.id, A.name, A.description, B.id, B.name, B.description
FROM your_schema.parent_table A
INNER JOIN your_schema.child_table B ON A.id=B.parent_table_id;
```

It should output the following data set.
```
 id |     name      |     description      | id |     name     |     description     
----+---------------+----------------------+----+--------------+---------------------
  1 | Parent name 1 | Parent description 1 |  1 | Child name 1 | Child description 1
  2 | Parent name 2 | Parent description 2 |  2 | Child name 2 | Child description 2
  3 | Parent name 3 | Parent description 3 |  3 | Child name 3 | Child description 3
(3 rows)
```

Exit `psql` by typing the command `\q`.

# Run Postgraphile Docker image
The following command downloads a [Postgraphile docker image](https://hub.docker.com/r/graphile/postgraphile/).
```
$ docker pull graphile/postgraphile
```

In order to connect the Postgraphile container to the Postgres container, the `graphile/postgraphile` image must be run with the following parameters:
```
$ docker run --name pgql -p 5000:5000 -d graphile/postgraphile --connection postgres://postgres:1234@host:5432/your_database --schema your_schema --watch
```

**Parameters description:**
<table>
<tr><th>Parameter</th><th>Description</th></tr>
<tr><td><b>--name</b></td><td>Name of the container. Value is <b>pgql</b> in the example above but you can pick a name of your choice.</td></tr>
<tr><td><b>-p</td><td>Port, mapping between the port of your host machine and the port of your container, in format <b>host_port:container_port</b>. In the command above the ports are both set to 5000.</td></tr>
<tr><td><b>-d</b></td><td>Run the container as a deamon.</td></tr>
<tr><td><b>graphile/postgraphile</td><td>Name of the Docker image to use to run the container.</td></tr>
<tr><td><b>--connection</td><td>Connection string to the PostgreSQL container and database, in format <b>postgres://db_user:password@host:port/your_database</b>.
<br><br>In the command above the values are set as below:
<ul>
<li><b>db_user</b>: PostgreSQL superuser is <b>postgres</b>.</li>
<li><b>password</b>: The value you used for the <b>POSTGRES_PASSWORD</b> parameter when running the postgres container.</li>
<li><b>host</b>: IP address of your local machine where the postgres container is running. You can find it by typing <b>ifconfig</b> in a terminal window.</li>
<li><b>port</b>: Port opened on the postgres container. The port opened in the previous step is 5432 which is the default port for PostgreSQL.</li>
<li><b>your_database</b>: Name of the PostgreSQL database.</li>
</ul></td></tr>
<tr><td><b>--schema</b></td><td>Name of the schema in the PostgeSQL database.</td></tr>
<tr><td><b>--watch</b></td><td>The watch flag automatically detects changes done to the database and reload the GraphiQL interface accordingly.</td></tr>
</table>

# Test GraphQL API
Navigate to [http://0.0.0.0:5000/graphiql](http://0.0.0.0:5000/graphiql) to visualize the API **GraphiQL** documentation. From there you can execute queries and mutations such as the examples below. The API endpoint itself is [http://0.0.0.0:5000/graphql](http://0.0.0.0:5000/graphql).

## Query
```
query {
  allParentTables {
    nodes {
      id
      name
      description
      childTablesByParentTableId {
        nodes {
          id
          name
          description
        }
      }
    }
  }
}
```
![Query](https://github.com/alexisrolland/docker-postgresql-postgraphile/blob/master/doc/query.png)

## Mutation
```
mutation {
  createParentTable(
    input: {
      parentTable: {
        name: "Parent name 4"
        description: "Parent description 4"
      }
    }
  ) {
    parentTable {
      id
      name
      description
    }
  }
}
```
![Mutation](https://github.com/alexisrolland/docker-postgresql-postgraphile/blob/master/doc/mutation.png)