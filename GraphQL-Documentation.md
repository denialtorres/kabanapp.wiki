# Introduction
To test the GraphQL queries/mutations go to https://demoapp-daniel.fun/graphiql

Don't Forget to include the bearer token in the `Headers` 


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

