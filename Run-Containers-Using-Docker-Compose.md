# Create Database Scripts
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
```
FROM postgres:10.4-alpine
COPY ./init/ /docker-entrypoint-initdb.d/
```

# Create Docker Compose File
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

# Next
Now your containers are running and you can test the GraphQL API.
* ### [Test GraphQL API](https://github.com/alexisrolland/docker-postgresql-postgraphile/wiki/Test-GraphQL-API)