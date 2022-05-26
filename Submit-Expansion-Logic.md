**Upload**

Once you've defined your expansion logic you need to upload it back to the commanding server and link it to the `activity_type` you wrote it for. Below you can use the GraphGL to upload the expansion logic. Use the GraphQL to upload the expansion logic file for the activity_type

```gql
mutation UploadExpansionLogic(
  $activityTypeName: String!
  $expansionLogic: String!
) {
  addCommandExpansionTypeScript(
    activityTypeName: $activityTypeName
    expansionLogic: $expansionLogic
  ) {
    id
  }
}
```

where `$activityTypeName` is the name of the activity type of the expansion and `$expansionLogic` is the typescript string of the expansion rule logic.

**Retrieve**

If you would like to retrieve an expansion logic for modification use this GraphQL API below:

```gql
query MyQuery {
  expansion_rule(where: {id: {_eq: "1"}}) {
    expansion_logic
    activity_type
    id
  }
}
```

Retrieve a specific activity_type's logic:

```gql
query MyQuery {
  expansion_rule(where: {activity_type: {_eq: "BakeBananaBread"}}) {
    expansion_logic
    activity_type
    id
  }
}
```

Continue to [Create an Expansion Set](https://github.com/NASA-AMMOS/aerie/wiki/Create-an-Expansion-Set)
