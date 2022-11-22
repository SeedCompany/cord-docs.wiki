### Delete Engagement
Use includes removing language from a cluster
```gql
mutation {
  deleteEngagement(id:"kz6XzVKBIit")
}
```
### Get User
```gql
query getUser {
  user(id: "") {
    id
    email {
      value
    }
    displayFirstName {
      value
    } 
    displayLastName {
      value
    }
    realFirstName {
      value
    }
    realLastName {
      value
    }
  }
}
```
### Update User
```gql
mutation updateUser {
  updateUser(input: { user: { id: "" email: "" } }) {
    user {
      id
      email {
        value
      }
     displayFirstName {
        value
      }
      displayLastName {
        value
      }
    }
  }
}
```
### Update User Mutation
```gql
mutation UpdateUserMutation($updateUserInput: UpdateUserInput!) {
  updateUser(input: $updateUserInput) {
    user {
      id
      roles {
        value
      }
    }
  }
}
```
with these query variables
```json
{
  "updateUserInput": {
    "user": {
      "id": "",
      "roles": [
        "",
        ""
      ]
    }
  }
}
```