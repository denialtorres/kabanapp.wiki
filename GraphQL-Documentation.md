# Introduction
To test the GraphQL queries/mutations go to https://demoapp-daniel.fun/graphiql

Don't Forget to include the bearer token in the `Headers` 

```
   {
    "authorization": "Bearer 5BCUMV7vuc_c-hQEZm4R42XEz9sM-CkLfgMyq-kBXq6SvhzyXeE_fo3o8dud"
  }
```

# Queries
## List Boards Query
```ruby
{
  boards {
    id
    name
  }
}
```

result:
![image](https://github.com/user-attachments/assets/a62a84b2-e5f9-44eb-8457-790eb1d8ab21)


## List a Single Board Query
```ruby
{
  board(id: 2) {
    id
    name
  }
}
```

result:
![image](https://github.com/user-attachments/assets/4dea4b4f-33b7-4ff5-92d7-b482309de004)

## Find a single card
```ruby
{
  card(id: 4) {
    name
    assignees {
      id
      email
    }
  }
}
```

result:

![image](https://github.com/user-attachments/assets/838da7d1-1675-4b34-9d8b-b98dfd7bbf29)


## List Cards Query
```ruby
 {
  cards {
    nodes {
      id
      name
    }
    pageInfo {
      endCursor
    }
  }
}
```

result
![image](https://github.com/user-attachments/assets/f71e16de-491c-4a9f-9bc9-a9a1fe09f4aa)


Next page
```ruby
{
  cards(after:"MTA") {
    nodes {
      id
      name
    }
    pageInfo {
      endCursor
    }
  }
}
```

<img width="860" alt="Screenshot 2025-04-06 at 3 08 23 PM" src="https://github.com/user-attachments/assets/58494956-ed38-40da-84fd-1058f48127bb" />


Previous Page

```ruby
{
  cards(before:"MTA") {
    nodes {
      id
      name
    }
    pageInfo {
      endCursor
    }
  }
}
```

<img width="1011" alt="Screenshot 2025-04-06 at 3 09 34 PM" src="https://github.com/user-attachments/assets/853a6cf6-b01e-4e45-89f8-c30b578126bd" />

# Mutations

## Mutation for Create a Board 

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

## Mutation for Create a Card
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

## Mutation to assign a card 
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

## Mutation to unassign a card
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

## Update a Card Mutation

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

## Remove a Card mutation
```ruby
mutation {
  removeCard(input: {id: "1"}) {
    id
  }
}
```

![image](https://github.com/user-attachments/assets/c1809a30-42de-4184-939e-361a28eabf01)

