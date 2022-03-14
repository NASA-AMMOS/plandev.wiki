**Upload**

Once you've defined your expansion logic you need to upload it back to the commanding server and link it to the activity_type you wrote it for. At this time each activity_type can only have one expansion logic associated with it. Below you can use the graphGl to upload the expansion logic. Remember that logic file needs to be encoded in base64:


1. Convert you expansion logic to base64 using https://www.base64decode.org/
2. Use the graphQL to upload the expansion logic file for the activity_type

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

