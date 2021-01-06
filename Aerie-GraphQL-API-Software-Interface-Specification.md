## Purpose
This document describes the Aerie GraphQL API, software interface provided by the Aerie 0.5 release.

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
    message
    ssoCookieName
    ssoCookieValue
    success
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

Note your CAM server configuration determines how long your token is valid. If your session expires you will have to re-authenticate and put your new token in the `authorization` header. If you want to check if your session is alive before doing any other queries, you can use this query:

```gql
query Session {
  session {
    message
    success
  }
}
```

If you want to get user information regarding your session you can use this query:

```gql
query User {
  user {
    filteredGroupList
    fullName
    groupList
    message
    success
    userId
  }
}
```

Finally if you want to terminate your session you can use this query:

```gql
mutation Logout {
  logout {
    message
    success
  }
}
```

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
type Query {
  ...
  plan(id: ID!): Plan
  plans: [Plan]!
  ...
}
```

**Plan Schema**
```graphql
type Plan {
  activityInstances: [ActivityInstance]!
  adaptation: Adaptation
  adaptationId: String!
  startTimestamp: String!
  endTimestamp: String!
  id: ID!
  name: String!
}
```

**Activity Instance's Schema**
```graphql
type ActivityInstance {
  id: ID!
  type: String!
  parameters: [ActivityInstanceParameter]!

  startTimestamp: String!
  duration: Float

  parent: String
  children: [String!]
}
type ActivityInstanceParameter {
  name: String!
  value: ActivityInstanceParameterValue!
}
```

**Adaptation's Schema**
```graphql
type Adaptation {
  activityType(name: String!): ActivityType
  activityTypes: [ActivityType]
  id: ID!
  mission: String!
  name: String!
  owner: String!
  version: String!
}
```

**Activity type's Schema**
```graphql
type ActivityType {
  name: String!
  parameter(name: String!): ActivityTypeParameter
  parameters: [ActivityTypeParameter]!
}
type ActivityTypeParameter {
  default: ActivityTypeParameterDefault
  name: String!
  schema: ActivityTypeParameterSchema
}
```

## Query Schema for Simulation
```graphql
type  Query {
  simulate(planId: String!, samplingPeriod: Float!): SimulationResponse
}
```

**Simulation Response & Result's Schema**
```graphql
type SimulationResponse {
  message: String
  results: [SimulationResult!]
  success: Boolean!
  violations: [Violation!]
}
type SimulationResult {
  name: String!
  start: String!
  values: [SimulationResultValue!]!
}
type SimulationResultValue {
  x: Float!
  y: SimulationResultValueY!
}
```

## Mutation Schema

### Mutation schema for creating an activity instances
```graphql
type Mutation{
  createActivityInstances(
    activityInstances: [CreateActivityInstance]!
    planId: ID!
  ): CreateActivityInstancesResponse
  ...
}
```

### Mutation schema for creating an adaptation
```graphql
type Mutation{
  ...
  createAdaptation(
    file: Upload!
    mission: String!
    name: String!
    owner: String!
    version: String!
  ): CreateAdaptationResponse
}
```

### Mutation schema for creating a plan
```graphql
type Mutation{
  ...
  createPlan(
    adaptationId: String!
    endTimestamp: String!
    name: String!
    startTimestamp: String!
  ): CreatePlanResponse
}
```

### Mutation schema for update an activity instance
```graphql
type Mutation{
  ...
  updateActivityInstance(
    activityInstance: UpdateActivityInstance!
    planId: ID!
  ): Response
}
```

### Mutation schema for deleting an activity instance, adaptation and plan
```graphql
type Mutation {
  ...
  deleteActivityInstance(planId: ID!, activityInstanceId: ID!): Response
  deleteAdaptation(id: ID!): Response
  deletePlan(id: ID!): Response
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
    adaptationId
  }
}
```

### Query a single plan
Using the id you got from "Query all plans" to obtain information for a single plan. 

Returns metadata of a single Plan
```graphql
query {
  plan(id: "5f492c60ae0dec17320e5bed") {	
    id
    name
    startTimestamp
    endTimestamp
    adaptationId
  }
}
```

### Query all activity instances from a plan
You can either use "query plan" for all activity instances from a single plan or use "query plans" for all activity instances from all the plans

Returns activity instances metadata and parameter list
```graphql
query {
  plan(id: "5f492c60ae0dec17320e5bed") {	
    activityInstances{
	  id
      startTimestamp
      parameters {
        name
        value
      }
    }
  }
}
```

### Query adaptation from a plan
Returns metadata of an adaptation from a particular plan
```graphql
query {
  plan(id: "5f492c60ae0dec17320e5bed") {	
    adaptation {
      id
      mission
      name
      owner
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
      activityTypes{
        name
        parameters{
          name
          schema
        }
      }
    }
  }
}
```

### Run simulation and query the result
You have to provide the planId and the simpling rate in order to run the simulation.

Returns a list of states with different sampling time.
```graphql
query { 
  simulate (planId: "5f492c60ae0dec17320e5bed", samplingPeriod: 10000000000 ) {
    message
    success
    results {
      name
      start
      values{
        x
        y
      }
    }
  }
}
```

### Creating a activity instances
```graphql
mutation CreateActivityInstances {
  createActivityInstances(
    planId: "5ff350fc63ee884f69adea27"
    activityInstances: [
      {
        parameters: []
        startTimestamp: "2020-001T00:00:01"
        type: "PeelBanana"
      }
      {
        parameters: [{ name: "peelDirection", value: "fromTip" }]
        startTimestamp: "2020-001T00:00:03"
        type: "PeelBanana"
      }
    ]
  ) {
    ids
    message
    success
  }
}
```

### Creating a adaptation
Note: The type "Upload" is a scalar in the schema. It is up to the server data source to interpret the file properly and forward the request to the services. References: [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/File) and [Apollo GraphQL Docs](https://www.apollographql.com/docs/apollo-server/data/file-uploads/).
```graphql
mutation {
  createAdaptation(file: <Upload>, mission: "EUROPA", name: "Test", owner: "Test", version: "0.1") {
    message
    success
  }
}
```

### Creating a plan
```graphql
mutation {
  createPlan(adaptationId: "5f492c3b8d1d733cf46f498e", 
    startTimestamp:"2020-001T00:11:11.123",					
    endTimestamp: "2020-001T11:11:11.123", 
    name: "graphql",)
  {
    message
    success
  }
}
```

### Deleting an activity instance
```graphql
mutation {
  deleteActivityInstance(planId:"5f492c60ae0dec17320e5bed", activityInstanceId:"5f5d0601a88a0b4299b501c9")
  {
    message
    success
  }
}
```

### Deleting an adaptation
```graphql
mutation {
  deleteAdaptation(id:"5f492c3b8d1d733cf46f498e") {
    message
    success
  }
}
```

### Deleting a plan
```graphql
mutation {
  deletePlan(id:"5f5cef46a88a0b4299b501c7") {
    message
    success
  }
}
```

### Updating an activity instance
```graphql
mutation {
  updateActivityInstance(activityInstance: {
    id:"5f4e7c596d2c237b61fca4c6",
    parameters:{name:""}, 
    startTimestamp:"2020-116T00:00:00", 
    type: "TurnInstrumentOff"}, 
    planId:"5f492c60ae0dec17320e5bed" )
  {
    success
    message
  }
}
```

# Schema Version 0.6.0
The Aerie GraphQL as copied at the time of the Aerie 0.6.0 release.
```graphql
scalar ActivityInstanceParameterValue
scalar ActivityTypeParameterDefault
scalar ActivityTypeParameterSchema
scalar ConstraintStructure
scalar SimulationResultValueY
scalar StateSchema
scalar UiPanel

type ActivityInstance {
  children: [String!]
  duration: Float
  id: ID!
  parameters: [ActivityInstanceParameter]!
  parent: String
  startTimestamp: String!
  type: String!
}

type ActivityInstanceParameter {
  name: String!
  value: ActivityInstanceParameterValue
}

input ActivityInstanceParameterInput {
  name: String!
  value: ActivityInstanceParameterValue
}

type ActivityType {
  name: String!
  parameter(name: String!): ActivityTypeParameter
  parameters: [ActivityTypeParameter]!
}

type ActivityTypeParameter {
  default: ActivityTypeParameterDefault
  name: String!
  schema: ActivityTypeParameterSchema
}

type Adaptation {
  activityType(name: String!): ActivityType
  activityTypes: [ActivityType]
  id: ID!
  mission: String!
  name: String!
  owner: String!
  version: String!
}

type Associations {
  activityInstanceIds: [String!]!
  stateIds: [String!]!
}

type Constraint {
  category: String!
  message: String!
  name: String!
}

input CreateActivityInstance {
  parameters: [ActivityInstanceParameterInput!]!
  startTimestamp: String!
  type: String!
}

type CreateActivityInstancesResponse {
  ids: [ID]!
  message: String
  success: Boolean!
}

type CreateAdaptationResponse {
  id: ID
  message: String
  success: Boolean!
}

type CreatePlanResponse {
  id: ID
  message: String
  success: Boolean!
}

type LoginResponse {
  editorUrl: String
  lbCookieName: String
  lbCookieValue: String
  message: String!
  ssoCookieName: String
  ssoCookieValue: String
  success: Boolean!
}

type Mutation {
  createActivityInstances(
    activityInstances: [CreateActivityInstance]!
    planId: ID!
  ): CreateActivityInstancesResponse
  createAdaptation(
    file: Upload!
    mission: String!
    name: String!
    owner: String!
    version: String!
  ): CreateAdaptationResponse
  createPlan(
    adaptationId: String!
    endTimestamp: String!
    name: String!
    startTimestamp: String!
  ): CreatePlanResponse
  deleteActivityInstance(planId: ID!, activityInstanceId: ID!): Response
  deleteAdaptation(id: ID!): Response
  deletePlan(id: ID!): Response
  login(username: String!, password: String!): LoginResponse
  logout: Response
  updateActivityInstance(
    activityInstance: UpdateActivityInstance!
    planId: ID!
  ): Response
}

type Plan {
  activityInstances: [ActivityInstance]!
  adaptation: Adaptation
  adaptationId: String!
  endTimestamp: String!
  id: ID!
  name: String!
  startTimestamp: String!
}

type Query {
  activityType(adaptationId: ID!, name: String!): ActivityType
  activityTypes(adaptationId: ID!): [ActivityType]!
  adaptation(id: ID!): Adaptation
  adaptations: [Adaptation]!
  plan(id: ID!): Plan
  plans: [Plan]!
  session: Response
  simulate(
    adaptationId: String!
    planId: String!
    samplingPeriod: Float!
  ): SimulationResponse
  stateTypes(adaptationId: ID!): [StateType!]!
  uiStates: [UiState!]!
  user: UserResponse
  validateParameters(
    activityTypeName: String!
    adaptationId: ID!
    parameters: [ActivityInstanceParameterInput!]!
  ): ValidationResponse
  violableConstraints(adaptationId: ID!): [ViolableConstraint]
}

type Response {
  message: String
  success: Boolean!
}

type SimulationResponse {
  activities: [ActivityInstance!]
  message: String
  results: [SimulationResult!]
  success: Boolean!
  violations: [Violation!]
}

type SimulationResult {
  name: String!
  schema: StateSchema!
  start: String!
  values: [SimulationResultValue!]!
}

type SimulationResultValue {
  x: Float!
  y: SimulationResultValueY!
}

type StateType {
  name: String!
  schema: StateSchema!
}

type TimeRange {
  end: Float!
  start: Float!
}

type UiState {
  id: ID!
  name: String
  panels: [UiPanel!]!
}

input UpdateActivityInstance {
  id: ID!
  parameters: [ActivityInstanceParameterInput!]
  startTimestamp: String
  type: String
}

type UserResponse {
  editorUrl: String
  filteredGroupList: [String!]
  fullName: String
  groupList: [String!]
  message: String!
  success: Boolean!
  userId: String
}

type ValidationResponse {
  errors: [String!]
  success: Boolean!
}

type ViolableConstraint {
  activityTypes: [String!]!
  category: String
  message: String!
  name: String!
  stateIDs: [String!]!
  structure: ConstraintStructure!
}

type Violation {
  associations: Associations!
  constraint: Constraint!
  windows: [TimeRange!]!
}
```
