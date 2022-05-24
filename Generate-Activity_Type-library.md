In order to write an author expansion logic, you will need to know which `activity_types` to use. These `activity_types` are defined in the mission model.

Upon the selection of an `activity_type`, the command expansion service will generate a typescript library file containing all parameters that can be used when developing your logic. Below is the GraphQL request used to retrieve the library. The library is base64 encoded so the user will have to decode it before saving it to a file. 

1. Run the graphQL query below

```gql
query activityTypescript {
  getActivityTypeScript(
    activityTypeName: "BakeBananaBread"
    missionModelId: "1"
  ) {
    typescript
  }
}
```

2. Decode the base64 string here https://www.base64decode.org/
3. Save to a file <activity_type_library>.ts ex. BakeBananaBread_library.ts

Continue to [Setup IDE and Writing Expansion Logic](https://github.com/NASA-AMMOS/aerie/wiki/Setup-IDE-and-Writting--Expansion-Logic)
 