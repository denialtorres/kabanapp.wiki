# Introduction
To test the GraphQL queries/mutations go to https://demoapp-daniel.fun/graphiql

Don't Forget to include the bearer token in the `Headers` 

```
   {
    "authorization": "Bearer 5BCUMV7vuc_c-hQEZm4R42XEz9sM-CkLfgMyq-kBXq6SvhzyXeE_fo3o8dud"
  }
```


# Mutation for Create a Board 

```ruby 
mutation{
 addBoard(input: {name:"Second Board"})
   {
    id
    name
    }
}

```

result 

![Screenshot 2025-04-06 at 11 59 58 a m](https://github.com/user-attachments/assets/a6e3d65a-7ece-486a-af1e-3a03cd91dc4b)

# Mutation for Create a Card
```ruby
mutation {
  addCard(
    input: {name: "First Card Created from graphqp", description: "this is the description", boardId: "2", status: TO_DO}
  ) {
    id
    name
    description
    status
  }
}
```

result 

![image](https://github.com/user-attachments/assets/e4064718-f31a-4a86-b774-f68bd78a3f2f)

# Mutation to assign a card 
```ruby
mutation {
  assignCard(input: {cardId: "1", userId: "4"}) {
    card {
      id
      name
      assignees {
        id
        email
      }
    }
  }
}
```
 
result:
![image](https://github.com/user-attachments/assets/07b2fd84-d3d1-40e9-bb05-c602284fbdf4)

# Mutation to unassign a card
```ruby
mutation {
  unassignCard(input: {cardId: "1", userId: "4"}) {
    card {
      id
      name
      assignees {
        id
        email
      }
    }
  }
}
```

result:
![image](https://github.com/user-attachments/assets/4184494d-9535-4fc1-8961-1f68a5eec0e3)

# Update a Card Mutation

```ruby
mutation {
  updateCard(
    input: {id: "1", description: "update from graphql", status: IN_PROGRESS}
  ) {
    description
    status
  }
}
```

result:
![image](https://github.com/user-attachments/assets/aab057bb-a477-42fa-963c-4600fdba8109)

# Remove a Card mutation
```ruby
mutation {
  removeCard(input: {id: "1"}) {
    id
  }
}
```

![image](https://github.com/user-attachments/assets/c1809a30-42de-4184-939e-361a28eabf01)

