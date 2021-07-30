* [Aerie graphql api environment](#aerie-graphql-api-environment)
  * [Interface overview](#interface-overview)
  * [Ghraphql query components](#graphql-query-components)
  * [Methods of querying aerie api](#methods-of-querying-aerie-api)
* [Aerie queries](#aerie-queries)
  * [Query schema for plan](#query-schema-for-plan)
  * [Query schema for simulation](#query-schema-for-simulation)
  * [Mutation schema](#mutation-schema)
  * [Typical usages](#typical-usages)
* [Aerie graphql schema](#aerie-graphql-schema)

## Purpose
This document describes the Aerie GraphQL API, software interface provided by the Aerie 0.7.2 release.

## Terminology and Notation
No special notation is used in this document. See Appendix A for complete GraphQL Scheme definition.

# Aerie GraphQL API Environment
GraphQL is not a programming language capable of arbitrary computation, but is instead a language used to query application servers that have capabilities defined by the GraphQL specification. Clients use the GraphQL query language to make requests to a GraphQL service.

## Interface Overview
The three key GraphQL terms are;

* **Schema**: a type system which defines the data graph. The schema is the data sub-space over which queries can be defined.
* **Query**: a JSON-like read-only operation to retrieve data from a GraphQL service.
* **Mutation**: An explicit operation to effect server side data mutation.

A REST API architecture defines a particular URL endpoint for each "resources". In contrast, GraphQL's conceptual model is an entity graph. As a result, entities in GraphQL are not identified by URL endpoints and GraphQL is not a REST architecture API. Instead, a GraphQL server operates on a single endpoint, and all GraphQL requests for a given service are directed at this endpoint. Queries are constructed using the query language and then submitted as part of a HTTP request (either GET or POST).

The schema (graph) defines nodes and how they connect/relate to one another. A client composes a query specifying the fields to retrieve (or mutation for fields to create/update). A client develops their query/mutation with reference to the exposed GraphQL schema. As a result, a client develops custom queries/mutations targeted to its own use cases to fetch only the needed data from the API. In many cases this may reduce latency and increase performance by limiting client side data manipulation/filtering. For example, with a REST API there may be significant client side overhead and request latency when querying for an entire plan and then filtering the plan for the specific information of concern (and the work of adding filter fields as parameters to the end point). In contrast the GraphQL API allows the client to request only the fields of the plan data structure needed to satisfy the clients use case.

The Aerie GraphQL API is versioned with Aerie releases. However, a GraphQL based API gives greater flexibility to clients and Aerie when evolving the API. Adding fields and data to the schema does not affect existing queries. A client must specify the fields that make up their query. The addition of fields to the graph simply play no part in the client’s composed query. As a result, additions to the API do not require updates on the client side. However, clients do need to deal with schema changes when fields are removed or type definitions are evolved. Furthermore, GraphQL makes possible per field visibility for auditing the frequency and combinations with which certain fields are referenced by a client’s queries and mutations. This provides Aerie development verifiable evidence for the frequency of use and thus more informed decision process when deprecating or updating fields in the schema.

## GraphQL Query Components

A round trip usage of the API consists of the following three steps:

1. Composing a request (query or mutation)
2. Submitting the request via GET or POST
3. Receiving the result as JSON

### GET request
When making an HTTP GET request, the GraphQL query should be specified in the "query" query string. For example, if an application executes the following GraphQL query to retrieve all the id for all activity plans:
```graphql
{
  plans { id }
}
```

This request could be sent via an HTTP GET like so:
```
https://<your_domain>:27184?query={plans{id}}
```
Query variables can be sent as a JSON-encoded string in an additional query parameter called `variables`. If the query contains several named operations, an `operationName` query parameter can be used to control which one should be executed.

### POST request
A standard GraphQL HTTP POST request should use the `application/json` content type, and include a JSON-encoded body of the following form:

```json
{
  "query":  "...",
  "operationName":  "...",
  "variables": { "myVariable":  "someValue", ... }
}
```

`operationName` and `variables` are optional fields. The `operationName` field is only required if multiple operations are present in the query.

### Response
Regardless of the method by which the query and variables are sent, the response is returned in the body of the request in JSON format. A query’s results may include some data and some errors, and those are returned in a JSON object of the form:
```json
{
  "data": { ... },
  "errors": [ ... ]
}
```

If there were no errors returned, the `"errors"` field is not be present on the response. If no data is returned, the `"data"` field is only be included if the error occurred during execution.

## Methods of Querying Aerie API
Since a GraphQL API has more underlying structure than a REST API, there are a range of methods by which a client application may choose to interact with the API. A simple usage could use the `curl` command line tool, whereas a full featured web application may integrate a more powerful client library like [Apollo Client](https://www.apollographql.com/docs/react/) or [Relay](https://relay.dev/) which automatically handle query building, batching and caching.

### Command Line
One may build and send a query or mutation via any means that enable an HTTP POST or GET request to be made against the API. For example, this can be done from the command line with `curl` like so:

```bash
curl -g 'https://aerie-develop.jpl.nasa.gov:27184?query={plans{id}}'
-H 'Accept-Encoding: gzip, deflate, br'
-H 'Authorization: SSO_COOKIE_VALUE_HERE'
-H 'Content-Type: application/json'
-H 'Accept: application/json'
-H 'Connection: keep-alive'
-H 'DNT: 1'
-H 'Origin: https://aerie-develop.jpl.nasa.gov:27184'
--data-binary '{"query":"{plans{id}}"}'
--compressed
```

With a JSON formatted result returned as such:
```json
{ "data": 
  { "plans": [
    { "id":  "5f763f2b513fec1988930f03" }, 
    { "id":  "5f7f5d0218c85a5533f1dc4b" }
    ] 
  } 
}
```
### GraphQL Playground
The GraphQL API is described by a schema which describes the data graph. One can view the schema of the installed version of Aerie at https://<your_domain>:27184. The GraphQL playground allows one to compose and test queries. The playground also provides the functionality to export the composed query as a fully formed `curl`  command string.

#### Playground Authentication

In order to use queries in the playground, first you need to authenticate against CAM to get an authorization token. In the `QUERY VARIABLES` section of the playground, first define your JPL username and password:

```json
{
  "username": "YOUR_JPL_USERNAME",
  "password": "YOUR_JPL_PASSOWRD"
}
```

Then you can use the following query to obtain your `ssoCookieValue`:

```gql
mutation Login($username: String!, $password: String!) {
  login(username: $username, password: $password) {
    ssoCookieValue
  }
}
```

Next, take the `ssoCookieValue` to the `HTTP HEADERS` section and add it in the `authorization` header:

```json
{
  "authorization": "SSO_COOKIE_VALUE_HERE"
}
``` 

You should now be able to make queries using the playground. For example try querying for all the adaptation names:

```gql
query Adaptations {
  adaptations {
    name
  }
}
```

Note your CAM server configuration determines how long your token is valid. If your session expires you will have to re-authenticate and put your new token in the `authorization` header.

### Browser Developer Console
Requests can also be tested from the browser. Navigating to https://<your_domain>:27184, open a developer console, and paste in:
```javascript
fetch('', {
  method:  'POST',
  headers: {
    'Authorization': 'SSO_COOKIE_VALUE_HERE',
    'Content-Type':  'application/json',
    'Accept':  'application/json',
  },
  body: JSON.stringify({query:  "{plans{id}}"})
})
.then(r => r.json())
.then(data => console.log('data returned:', data));
```
The data returned is logged in the console as:
```json
{
"data": {
  "plans": [
    {"id":  "5f763f2b513fec1988930f03"},
    {"id":  "5f7f5d0218c85a5533f1dc4b"}
  ]}
}
```
This JavaScript can then be used as a hard-coded query within a client tool/script. For more complex and dynamic interactions with the Aerie API it is recommended to use a GraphQL client library.

### GraphQL Client Libraries
When developing a full featured application that requires integration with the Aerie API it is advisable that the tool make use of one of the many powerful GraphQL client libraries like Apollo Client or Relay. These libraries provide an application functionality to manage both local and remote data, automatically handle batching, and caching.

In general, it will take more time to set up a GraphQL client. However, when building an Aerie integrated application, a client library offers significant time savings as the features of the application grow. One might choose to begin using HTTP requests as the underlying transport layer and later switch to a client library as the application becomes more complex.

GraphQL clients exist for the following programming languages;
-   C# / .NET
-   Clojurescript
-   Elm
-   Flutter
-   Go
-   Java / Android
-   JavaScript
-   Julia
-   Kotlin
-   Swift / Objective-C iOS
-   Python
-   R

A full description of these clients is found at [https://graphql.org/code/#graphql-clients](https://graphql.org/code/#graphql-clients)

# Aerie Queries
It is important to understand the significance and power of a data graph based API. The following queries are examples of what Aerie refer to as ‘canonical queries’ because they map to commonly discussed use cases and data structures for subsystems within a mission.

The GraphQL syntax is simple and a small primer sufficient to work with the following section’s is found at https://graphql.org/learn/schema/

## Query Schema for Plan
```graphql
type AerieQuery {
  plan(id: [ID!]!): [Plan]!
  plans: [Plan]!
}
```

**Plan Schema**
```graphql
type Plan implements Node {
  activities: Activities!
  adaptation: Adaptation!
  constraints: Constraints!
  duration: ElapsedTime!
  endTimestamp: Time!
  id: ID!
  name: String!
  resource(name: String!): Resource
  resources: [Resource]!
  startTimestamp: Time!
}
```

**Activity Schema**
```graphql
type Activities {
  all: [Activity!]!
  byId(id: [ID!]!): [Activity]!
  roots: [Activity!]!
}
type Activity implements Node {
  arguments: [ActivityArgument!]!
  children: [Activity!]
  id: ID!
  parent: Activity
  type: ActivityType!
  window: Window!
}
type ActivityArgument {
  name: String!
  value: MissionValue
}

```
**Window Schema**
```graphql
type Window {
  duration: ElapsedTime!
  endAt: ElapsedTime!
  startAt: ElapsedTime!
}

```

**Adaptation's Schema**
```graphql
type Adaptation implements Node {
  activityType(name: [String!]!): [ActivityType]!
  activityTypes: [ActivityType!]!
  defaultConstraints: [ProvidedConstraint!]!
  id: ID!
  name: String!
  resourceType(name: [String!]!): [ResourceType]!
  resourceTypes: [ResourceType!]!
  version: String!
}
```

**Activity type's Schema**
```graphql
type ActivityType {
  name: String!
  parameter(name: [String!]!): [ActivityArgumentType]!
  parameters: [ActivityArgumentType!]!
  validateParameters(
    parameters: [ActivityInstanceParameterInput!]!
  ): ValidationResponse
}

type ActivityArgumentType {
  default: MissionValue
  name: String!
  schema: MissionValueSchema!
}
```

## Query Schema for Simulation
```graphql
type  Query {
  simulate(planId: String!, samplingPeriod: Float!): SimulationResponse
}
```

**Resource Schema**
```graphql
type Resource {
  all: [SimulationResultValue!]!
  name: String!
  samples(startTime: ElapsedTime!, duration: ElapsedTime!): [SimulationResultValue!]!
}
type SimulationResultValue {
  x: Float!
  y: MissionValue!
}

```

## Mutation Schema

### Mutation schema for creating an activity instances
```graphql
type Mutation{
  scheduleActivity(
    planId: ID!
    startTime: ElapsedTime!
    type: String!
    arguments: [ActivityArgumentInput!]!
  ): ScheduleActivityResult
}
```

### Mutation schema for creating an adaptation
```graphql
type Mutation{
  defineAdaptation(
    name: String!
    version: String!
    jar: Blob!
  ): DefineAdaptationResult
}
```

### Mutation schema for creating a plan
```graphql
type Mutation{
  createPlan(
    adaptationId: ID!
    name: String!
    startTime: Time!
    duration: ElapsedTime!
  ): CreatePlanResult
}
```

### Mutation schema for rescheduling an activity
```graphql
type Mutation{
  rescheduleActivity(planId: ID!, activityId: ID!, startTime: ElapsedTime!): RescheduleActivityResult
}
```

### Mutation schema for deleting an activity, all activities,  adaptation and plan
```graphql
type Mutation {
  removeActivity(planId: ID!, activityId: [ID!]!): [RemoveActivityResult]!
  removeAllActivities(planId: ID!): RemoveAllActivitiesResult
  deleteAdaptation(adaptationId: [ID!]!): [DeleteAdaptationResult]!
  deletePlan(planId: [ID!]!): [DeletePlanResult]!
}
```

### Mutation schema for creating a mission model associated constraint(s)
```graphql
type Mutation {
  updateAdaptationConstraints(adaptationId: ID!, constraints: [ConstraintInput!]!): [UpdateAdaptationConstraintResult]!
}
```

### Mutation schema for creating a plan associated constraint(s)
```graphql
type Mutation {
  updatePlanConstraints(planId: ID!, constraints: [ConstraintInput!]!): [UpdatePlanConstraintResult]!
}
```

## Typical Usages

When writing a GraphQL query, refer to the schema for all valid fields that one can specify in a particular query.

### Query all plans
Returns metadata for all Plans
```graphql
query {
  plans{
    id
    name
    startTimestamp
    endTimestamp
    adaptation {
      id
    }
  }
}
```

### Query a single plan
Using the id you got from "Query all plans" to obtain information for a single plan. 

Returns metadata of a single Plan
```graphql
query {
  plan(id: ["5f492c60ae0dec17320e5bed"]) {	
    id
    name
    startTimestamp
    endTimestamp
    adaptation {
      id
    }
  }
}
```

### Query all activity instances from a plan
You can either use "query plan" for all activities from a single plan or use "query plans" for all activities from all the plans

Returns activity instances metadata and parameter list
```graphql
query {
  plan(id: ["5f492c60ae0dec17320e5bed"]) {	
    activities {
      all {
        id
        parent {
          id
        }
        children {
          id
        }
        type {
          name
          parameters {
            default
            name
            schema
          }
        }
        arguments {
          name
          value
        }
        window {
          startAt
          endAt
          duration
        }
      }
    }
  }
}
```

### Query adaptation from a plan
Returns metadata of an adaptation from a particular plan
```graphql
query {
  plan(id: ["5f492c60ae0dec17320e5bed"]) {	
    adaptation {
      id
      name
      version
    }
  }
}
```

### Query activity types within an adaptation from a plan
Returns a list of activity types. For each activity type, name and parameter list are given
```graphql
query {
  plan(id: "5f492c60ae0dec17320e5bed") {	
    adaptation {
      activityTypes {
        name
        parameters {
          name
          default
          schema
        }
        parameter(name: ["label"]) {
          name
          default
          schema
        }
      }
    }
  }
}
```

### Query for resource within an adaptation
```gql
query Resource {
  resource(adaptationId: "ADAPTATION_ID_HERE", name: "RESOURCE_NAME_HERE") {
     name
  }
}
```

### Getting all file paths from the merlin file store
```graphql
query {
  files
}
```

### Creating a activity instances
```graphql
mutation scheduleActivity {
  scheduleActivity(
    planId: "60d61ab4da55e268ffc1d2be", 
    startTime: 10000,
    type: "parent",
    arguments: [{name: "label", value: "newvalue3"}]
  ) {
    __typename
    ... on v2_Activity {
      id,
      type {
        name
        parameters {
          name
          schema
          default
        }
      },
      arguments {
      	name,
        value
      },
      window {
        startAt
      }
    }
    ... on v2_MalformedActivity {
      malformedActivityMessage
    }
    ... on v2_NoSuchPlan {
      noPlanMessage
    }
  }
}
```

### Creating a adaptation
Note: The type "Blob" is a scalar in the schema. It is up to the server data source to interpret the file properly and forward the request to the services. References: [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/File) and [Apollo GraphQL Docs](https://www.apollographql.com/docs/apollo-server/data/file-uploads/). Also it is recommended to test this mutation with Altair rather than the built in play ground because of its support for file uploading.
```graphql
mutation DefineAdaptation($adaptationFile: Blob!) {
  defineAdaptation(name: "Test5", version: "0.7.2", jar: $adaptationFile)
    {
    __typename
    ... on Adaptation {
      id,
      name,
      version,
    }
    ... on InvalidAdaptationJar {
      invalidJarMessage
    }
  }
}
```

### Creating a plan
```graphql
mutation createPlan {
  createPlan(adaptationId: "60b69a710b86fa76c83f7378" 
    name: "Merge Plan"
  	startTime: "2019-215T00:00:00"
    duration: 10000000
  ) {
    __typename
    ... on Plan {
      id,
      duration,
      startTimestamp,
      endTimestamp
    }
    ... on MalformedPlan {
      malformedPlanMessages
    }
    ... on NoSuchAdaptation {
      noAdaptationMessage
    }
  }
}
```

### Deleting an activity
```graphql
mutation removeActivity {
  removeActivity(planId: "60d61ab4da55e268ffc1d2be"
    activityId: ["60f046a4c11b512fac276a56" "60f046a4c11b512fac276a56"]
  ) {
    __typename
    ... on Plan {
      id,
      duration,
      adaptationId,
      activities {
        roots {
          id
        }
      }
    }
    ... on NoSuchActivity {
      noActivityMessage
    }
  }
}
```

### Deleting an adaptation
```graphql
mutation DeleteAdaptations {
  deleteAdaptation(adaptationId: ["60f06c11c11b512fac276a57" "60f06c11c11b512fac276a57"]) {
    __typename
    ... on AerieQuery {
      adaptations {
        id
        name
      }
    }
    ... on v2_NoSuchAdaptation {
      noAdaptationMessage
    }
  }
}
```

### Deleting a plan
```graphql
mutation deletePlan {
  deletePlan(planId: ["60eed835c11b512fac276a4b" "60eed835c11b512fac276a4b" "60d2100ada55e268ffc1d246"]) {
    __typename
    ... on AerieQuery {
      plans {
        id
        startTimestamp
      }
    }
    ... on NoSuchPlan {
      noPlanMessage
    }
  }
}
```

### Rescheduling an activity
```graphql
mutation rescheduleActivity {
  rescheduleActivity(planId: "60d61ab4da55e268ffc1d2be"
    activityId: "60f046a4c11b512fac276a56"
    startTime: 2000
  ) {
    __typename
    ... on Activity {
      id,
      type {
        name
        parameters {
          name
          schema
          default
        }
      },
      arguments {
      	name,
        value
      },
      window {
        startAt
      }
    }
    ... on NoSuchActivity {
      noActivityMessage
    }
  }
}
```

### Creating a constraint(s) for a mission model
```graphql
mutation UpdateAdaptationConstraints {
  updateAdaptationConstraints(adaptationId: "60d0a0abda55e268ffc1d21b", 
    constraints: [
      {
        name: "sourceLessThan132Adaptation"
    	specification: "{\"type\":\"LessThan\",\"left\":{\"type\":\"RealResource\",\"name\":\"/source\"},\"right\":{\"type\":\"RealValue\",\"value\":132}}"
    	verboseSummary: "verbose"
    	briefSummary: "brief"
      }
    ]
  ) {
     __typename
    ... on Adaptation {
      defaultConstraints {
        name
        verboseSummary
        briefSummary
        specification
      }
    }
    ... on NoSuchAdaptation {
      noAdaptationMessage
    }
    ... on MalformedConstraint {
      malformedConstraintMessage
    }
  }
}
```

### Deleting a file from the merlin file store
```graphql
mutation {
  deleteFile(path: "test_file") {
    message
    success
  }
}
```

# Aerie Domain-Model GraphQL Schema

```graphql
schema { query: AerieQuery, mutation: AerieMutation, }
type AerieQuery
type AerieMutation
scalar Blob
scalar ConstraintSpecification
scalar ElapsedTime
scalar MissionValue
scalar MissionValueSchema
scalar Time

interface Node {
  id: ID!
}

extend type AerieMutation {
  createPlan(
    adaptationId: ID!
    name: String!
    startTime: Time!
    duration: ElapsedTime!
  ): CreatePlanResult
  defineAdaptation(
    name: String!
    version: String!
    jar: Blob!
  ): DefineAdaptationResult
  deleteAdaptation(adaptationId: [ID!]!): [DeleteAdaptationResult]!
  deleteAdaptationConstraints(adaptationId: ID!, names: [String!]!): [DeleteAdaptationConstraintResult]!
  deletePlan(planId: [ID!]!): [DeletePlanResult]!
  deletePlanConstraints(planId: ID!, names: [String!]!): [DeletePlanConstraintResult]!
  login(username: String!, password: String!): LoginResponse
  removeActivity(planId: ID!, activityId: [ID!]!): [RemoveActivityResult]!
  removeAllActivities(planId: ID!): RemoveAllActivitiesResult
  rescheduleActivity(planId: ID!, activityId: ID!, startTime: ElapsedTime!): RescheduleActivityResult
  resetActivityArgument(planId: ID!, activityId: ID!, argumentName: [String!]!): [ResetActivityArgumentResult]!
  scheduleActivity(
    planId: ID!
    startTime: ElapsedTime!
    type: String!
    arguments: [ActivityArgumentInput!]!
  ): ScheduleActivityResult
  setActivityArgument(planId: ID!, activityId: ID!, argument: [ActivityArgumentInput!]!): [SetActivityArgumentResult]!
  updateAdaptationConstraints(adaptationId: ID!, constraints: [ConstraintInput!]!): [UpdateAdaptationConstraintResult]!
  updatePlanConstraints(planId: ID!, constraints: [ConstraintInput!]!): [UpdatePlanConstraintResult]!
}

extend type AerieQuery {
  adaptation(id: [ID!]!): [Adaptation]!
  adaptations: [Adaptation!]!
  plan(id: [ID!]!): [Plan]!
  plans: [Plan]!
  resource(adaptationId: String!, name: String!): Resource
}

type LoginResponse {
  message: String!
  ssoCookieName: String
  ssoCookieValue: String
  success: Boolean!
}

type Adaptation implements Node {
  activityType(name: [String!]!): [ActivityType]!
  activityTypes: [ActivityType!]!
  defaultConstraints: [ProvidedConstraint!]!
  id: ID!
  name: String!
  resourceType(name: [String!]!): [ResourceType]!
  resourceTypes: [ResourceType!]!
  version: String!
}

type Plan implements Node {
  activities: Activities!
  adaptation: Adaptation!
  constraints: Constraints!
  duration: ElapsedTime!
  endTimestamp: Time!
  id: ID!
  name: String!
  resource(name: String!): Resource
  resources: [Resource]!
  startTimestamp: Time!
}

type Activities {
  all: [Activity!]!
  byId(id: [ID!]!): [Activity]!
  roots: [Activity!]!
}

type Activity implements Node {
  arguments: [ActivityArgument!]!
  children: [Activity!]
  id: ID!
  parent: Activity
  type: ActivityType!
  window: Window!
}

type ActivityArgument {
  name: String!
  value: MissionValue
}

type ActivityType {
  name: String!
  parameter(name: [String!]!): [ActivityArgumentType]!
  parameters: [ActivityArgumentType!]!
  validateParameters(
    parameters: [ActivityInstanceParameterInput!]!
  ): ValidationResponse
}

type ActivityArgumentType {
  default: MissionValue
  name: String!
  schema: MissionValueSchema!
}

type Window {
  duration: ElapsedTime!
  endAt: ElapsedTime!
  startAt: ElapsedTime!
}

type Resource {
  all: [SimulationResultValue!]!
  name: String!
  samples(startTime: ElapsedTime!, duration: ElapsedTime!): [SimulationResultValue!]!
}

type ResourceType {
  name: String!
  schema: MissionValueSchema!
}

type SimulationResultValue {
  x: Float!
  y: MissionValue!
}

type ValidationResponse {
  errors: [String!]
  success: Boolean!
}

type Constraints {
  all: [Constraint!]!
  byId(name: [ID!]!): [Constraint]!
  violated: [Constraint!]!
}

type Constraint {
  briefSummary: String!
  name: String!
  specification: ConstraintSpecification!
  verboseSummary: String!
  violations: [ConstraintViolation!]!
}

type ConstraintViolation {
  activities: [Activity!]!
  resources: [String!]!
  windows: [Window!]!
}

type ProvidedConstraint {
  briefSummary: String!
  name: String!
  specification: ConstraintSpecification!
  verboseSummary: String!
}

type InvalidAdaptationJar {
  invalidJarMessage: String!
}

type NoSuchActivity {
  noActivityMessage: String!
}

type NoSuchActivityArgument {
  noActivityArgumentMessage: String!
}

type NoSuchAdaptation {
  noAdaptationMessage: String!
}

type NoSuchPlan {
  noPlanMessage: String!
}

type NoSuchConstraint {
  noConstraintMessage: String!
}

type MalformedActivity {
  malformedActivityMessage: String!
}

type MalformedActivityArgument {
  malformedActivityArgumentMessage: String!
}

type MalformedPlan {
  malformedPlanMessages: [String!]!
}

type MalformedConstraint {
  malformedConstraintMessage: String!
}

union CreatePlanResult =
  | Plan
  | NoSuchAdaptation
  | MalformedPlan

union DeletePlanResult =
  | AerieQuery
  | NoSuchPlan

union DefineAdaptationResult =
  | Adaptation
  | InvalidAdaptationJar

union DeleteAdaptationResult =
  | AerieQuery
  | NoSuchAdaptation

union ScheduleActivityResult =
  | Activity
  | NoSuchPlan
  | MalformedActivity

union RescheduleActivityResult =
  | Activity
  | NoSuchActivity

union RemoveActivityResult =
  | Plan
  | NoSuchActivity

union RemoveAllActivitiesResult =
  | Plan
  | NoSuchPlan

union SetActivityArgumentResult =
  | Activity
  | NoSuchActivity
  | MalformedActivityArgument

union ResetActivityArgumentResult =
  | Activity
  | NoSuchActivity
  | NoSuchActivityArgument

union DeleteAdaptationConstraintResult =
  | Adaptation
  | NoSuchAdaptation
  | NoSuchConstraint

union DeletePlanConstraintResult =
  | Plan
  | NoSuchPlan
  | NoSuchConstraint

union UpdateAdaptationConstraintResult =
  | Adaptation
  | NoSuchAdaptation
  | MalformedConstraint

union UpdatePlanConstraintResult =
  | Plan
  | NoSuchPlan
  | MalformedConstraint

input ActivityArgumentInput {
  name: String!
  value: MissionValue
}

input ActivityInstanceParameterInput {
  name: String!
  value: MissionValue
}

input ConstraintInput {
  briefSummary: String!
  name: String!
  specification: ConstraintSpecification!
  verboseSummary: String!
}

```
