In order to write an author expansion logic, you will need to know which `activity_types` to use. These `activity_types` are defined in the mission model.

Upon the selection of an `activity_type`, the command expansion service will generate a typescript library file containing all parameters that can be used when developing your logic. Below is the GraphQL request used to retrieve the library.

1. Run the graphQL query below

```gql
query GetActivityTypescript(
  $activityTypeName: String!
  $missionModelId: Int!
) {
  getActivityTypeScript(
    activityTypeName: $activityTypeName
    missionModelId: $missionModelId
  ) {
    typescript
  }
}
```

2. Save to a file <activity_type_library>.ts ex. BakeBananaBread_library.ts

Continue to [Setup IDE and Writing Expansion Logic](https://github.com/NASA-AMMOS/aerie/wiki/Setup-IDE-and-Writting--Expansion-Logic)
 