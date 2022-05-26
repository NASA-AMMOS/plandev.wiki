### Introduction: 

Now for the exciting part! We can finally expand the plan into commands. To do that, we'll need to set up a couple of things with your plan. 

1. Add an `activity_instances` to the plan which has expansion logic defined in the `expansion_set`
2. Run a simulation on the plan

### Prerequisite

At this time you will have to use the Hasura Action API in order to expand the plan into commands. You will have to retrieve some information needed to expand via the API. The following two values are needed:

* `expansionSetID`
* `simulationDatasetId`


Below is the query to retrieve an `expansionSetID`

```gql
query GetExpansionSet {
  expansion_set(where: { mission_model_id: { _eq: 1 }, command_dictionary: { id: { _eq: 1} } }) {
    id
  }
}

# id : 1
```

Below is the query to retrieve the `simulationDatasetId`

```gql
query GetSimulationDatasetId {
  simulation(where: { plan_id: { _eq: 1 } }, order_by: { dataset: { id: desc } }, limit: 1) {
    dataset {
      id
    }
  }
}

# id : 5
```

### Expanding

Once you are ready, set up the plan, and retrieve the correct data. Below is an example of the Hasura Action you will use to expand the plan. 

```gql
mutation ExpandAllInPlan {
  expandAllActivities(expansionSetId: 1, simulationDatasetId: 5) {
    id
    expandedActivityInstances {
      commands {
        id
      }
      errors {
        message
      }
    }
  }
}
```

Continue to [Get Expanded Commands](https://github.com/NASA-AMMOS/aerie/wiki/Get-Expanded-Commands)
