In order to author expansion logic, you will need to know which `activity_types` you will like to write logic for. These `activity_types` are defined in the mission model.

Upon the selection of an `activity_type`, the command expansion service will generate a typescript library file containing all parameters that can be used when developing your logic. Below is the graphQL request used to retrieve the library. The library is base64 encoded so the user will have to decode it before saving it to a file. 

1. Run the graphQL query below

```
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