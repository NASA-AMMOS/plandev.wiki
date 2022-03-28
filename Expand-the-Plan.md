
To expand the plan you will need to have setup a couple of things. 

* Add `activity_instances` to the plan which has expansion logic defined
* Simulate the plan and get the latest plan simulation_id (Use the below graphQL command to get the plans `simulation_id`

```
query GetSimulationIDFromPlan {
  simulation(where: {plan_id: {_eq: 1}}) {
    id
  }
}

```

* 