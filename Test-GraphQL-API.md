Navigate to [http://0.0.0.0:5000/graphiql](http://0.0.0.0:5000/graphiql) to visualize the API **GraphiQL** documentation. From there you can execute queries and mutations such as the examples below. The API endpoint itself is [http://0.0.0.0:5000/graphql](http://0.0.0.0:5000/graphql).

# Query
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

# Mutation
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