This document describes how to add mission-specific metadata (aka annotations) to activity directives. There are 6 different types of metadata which are summarized in the table below.

| Type          | Schema                                             | Display                   |
| ------------- | -------------------------------------------------- | ------------------------- |
| `string`      | `{ "type": "string" }`                             | Single line text field    |
| `long_string` | `{ "type": "long_string" }`                        | Textarea                  |
| `boolean`     | `{ "type": "boolean" }`                            | Checkbox                  |
| `number`      | `{ "type": "number" }`                             | Single line numeric field |
| `enum`        | `{ "enumerates": [], "type": "enum" }`             | Single select dropdown    |
| `string`      | `{ "enumerates": [], "type": "enum_multiselect" }` | Multi select dropdown     |

## GraphQL Mutation

To add mission-specific metadata schema definitions you need to use the GraphQL API. Here is an example that adds 

```gql
mutation CreateActivityDirectiveMetadataSchemas($schemas: [activity_directive_metadata_schema_insert_input!]!) {
  insert_activity_directive_metadata_schema(objects: $schemas) {
   	affected_rows
    returning {
      created_at
      key
      schema
      updated_at
    }
  }
}
```