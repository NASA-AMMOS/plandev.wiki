After running a simulation, the results will be saved in the database, and queryable via the GraphQL API. There are several pieces of information included in these results.

## Resource profiles
For each resource, a profile allows the user to determine the value of that resource at any given time during the simulation.

There are currently two types of resource profiles, which each explain how to interpolate their values. A **discrete profile** is a list of values and times. The value of that resource at some time `t` would be the value of the last profile segment prior to `t`. A **real profile** allows smoother interpolation defined by a linear equation. Thus the value at time `t` is the value at the last profile segment prior to `t` (let's call it `t_prev`) plus the value of the linear equation evaluated at `t - t_prev`.

> Note: Currently, **resource samples** are a part of simulation results, but we are planning to deprecate them in favor of resource profiles. 

## Simulated Activities
These are records of completed activity instances. They include not only the activities that were part of the plan, but also their child activities (see [decomposition](https://github.com/NASA-AMMOS/aerie/wiki/Activities#a-note-about-decomposition)).

The **type** of a simulated activity is a string referring to the `ActivityType` of this activity instance.

The **arguments** is a map of strings to serialized values representing the arguments that were supplied to this activity instance. These arguments can come from the planner, or, in the case of child activities, from the parent activity.

The **start** instant represents the time at which this activity started. This time may have been set by the planner, or, in the case of child activities, it may have been determined by the logic in the parent's effect model.

The **duration** of an activity is the time that elapsed between the start of an activity and the end of that activity. Note that an activity is not considered to be terminated until all of its children have also terminated.

The **parentId** of an activity in the case of a child activity refers to the id of the parent activity. In the case of an activity created by a planner, this field will be `null`.

The **childIds** is a list of ids of the children of this activity. This list will be empty if this activity has not spawned any children.

The **directiveId** will be populated if this activity itself was placed by the planner. It will be empty if it was a child activity.

> Note: `directiveId` and `parentId` are related concepts - if one is present, the other is absent, and vice versa.

The **computedAttributes** of an activity is a piece of information logged by the effect model upon termination of the activity.

The schema for the computed attributes can be found by querying the Activity Type, which is not included in simulation results. If the activity type does not define a computed attributes schema, the default value for computed attributes is `VOID`. 

## Unfinished Activities

Some activities may not terminate within the time limit of the simulation. The types and inputs to the activities will be listed here. Unfinished activities will not have computed attributes, since those are provided upon termination of an activity.

## Events

Every change to the simulation is recorded in an event. Some of these events can be exported as part of simulation results, at the discretion of the mission model.