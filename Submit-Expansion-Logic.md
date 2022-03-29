**Upload**

Once you've defined your expansion logic you need to upload it back to the commanding server and link it to the `activity_type` you wrote it for. At this time each `activity_type` can only have one expansion logic associated with it. Below you can use the GraphGl to upload the expansion logic. Remember that the logic file needs to be encoded as base64:


1. Convert your expansion logic to base64 using https://www.base64decode.org/
2. Use the GraphQL to upload the expansion logic file for the activity_type

```
mutation uploadExpansionLogic {
  addCommandExpansionTypeScript(
    activityTypeName: "BakeBananaBread"
    expansionLogic: "aGVsbG8gd29ybGQK"
  ) {
    id
  }
}
```

**Retrieve**

If you would like to retrieve an expansion logic for an activity type you can use this GraphQL api below:

```
query MyQuery {
  expansion_rule(where: {activity_type: {_eq: "BakeBananaBread"}}) {
    expansion_logic
    activity_type
    id
  }
}
```

Continue to [Create an Expansion Set](https://github.com/NASA-AMMOS/aerie/wiki/Create-an-Expansion-Set)
