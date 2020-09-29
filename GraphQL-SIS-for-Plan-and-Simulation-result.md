Aerie uses GraphQL as the API to interact with the system. One way to interact with Aerie is to use [Apollo Client](https://www.apollographql.com/docs/react/).  Users can also use the [playground](https://aerie-develop.jpl.nasa.gov:27184) to try out different queries.  Note, some of the mutations that require a unique input scalar (file upload) might not work using the playground.    
Details on how to write GraphQL queries and mutations is found on the [GraphQL website](https://graphql.org/learn/queries/).  

## Schema (as of Sep. 15th 2020)

### 1.  Query Schema for Plan
```
type Query {
  ...
  plan(id: ID!): Plan
  plans: [Plan]!
  ...
}
```
#### Plan's Schema
```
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
####  Activity Instance's Schema
```
type ActivityInstance {
  id: ID!
  parameters: [ActivityInstanceParameter]!
  startTimestamp: String!
  type: String!
}
type ActivityInstanceParameter {
  name: String!
  value: ActivityInstanceParameterValue!
}

```
#### Adaptation's Schema
```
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
#### Activity type's Schema
```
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
### 2. Query Schema for Simulation
```
type  Query {
  simulate(planId: String!, samplingPeriod: Float!): SimulationResponse
}
```
#### Simulation Response & Result's Schema
```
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
### 3. Mutation Schema
#### Mutation schema for creating an activity instances
```
type Mutation{
  createActivityInstances(
    activityInstances: [CreateActivityInstance]!
    planId: ID!
  ): CreateActivityInstancesResponse
  ...
}
```
#### Mutation schema for creating an adaptation
```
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
#### Mutation schema for creating a plan
```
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
#### Mutation schema for update an activity instance
```
type Mutation{
  ...
  updateActivityInstance(
    activityInstance: UpdateActivityInstance!
    planId: ID!
  ): Response
}
```
#### Mutation schema for deleting an activity instance, adaptation and plan
```
type Mutation {
  ...
  deleteActivityInstance(planId: ID!, activityInstanceId: ID!): Response
  deleteAdaptation(id: ID!): Response
  deletePlan(id: ID!): Response
}
```

## Usage
When writing a GraphQL query, please refer to the schema section for all valid fields that you can use for a particular query.
### Query all plans
Returns metadata for all Plans

```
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
```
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
```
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
```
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
Returns a list of activity types.  For each activity type, name and parameter list are given 
```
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
```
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
```
mutation {
  createActivityInstances(
	  activityInstances:{parameters:{name:""}, startTimestamp:"2020-116T00:00:00", type: "TurnInstrumentOn"}, planId:"5f492c60ae0dec17320e5bed" ) 
  {
    message
    success
  }
}
```
### Creating a adaptation
Note: The type "Upload" is a scalar in the schema. It is up to the server data source to interpret the file properly and forward the request to the services. References: [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/File) and [Apollo GraphQL Docs](https://www.apollographql.com/docs/apollo-server/data/file-uploads/).  
```
mutation {
  createAdaptation(file: <Upload>, mission: "EUROPA", name: "Test", owner: "Test", version: "0.1") {
    message
    success
  }
}
```
### Creating a plan
```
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
```
mutation {
  deleteActivityInstance(planId:"5f492c60ae0dec17320e5bed", activityInstanceId:"5f5d0601a88a0b4299b501c9")
  {
    message
    success
  }
}
```
### Deleting an adaptation
```
mutation {
  deleteAdaptation(id:"5f492c3b8d1d733cf46f498e") {
    message
    success
  }
}
```
### Deleting a plan
```
mutation {
  deletePlan(id:"5f5cef46a88a0b4299b501c7") {
    message
    success
  }
}
```
### Updating an activity instance
```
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