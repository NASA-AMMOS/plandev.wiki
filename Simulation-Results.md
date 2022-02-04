After running a simulation, the results will be saved in the database, and queryable via the GraphQL API. There are several pieces of information included in these results.

## Resource profiles
For each resource, a profile allows the user to determine the value of that resource at any given time during the simulation.

There are currently two types of resource profiles, which each explain how to interpolate their values. A **discrete profile** is a list of values and times. The value of that resource at some time `t` would be the value of the last profile segment prior to `t`. A **real profile** allows smoother interpolation defined by a linear equation. Thus the value at time `t` is the value at the last profile segment prior to `t` (let's call it `t_prev`) plus the value of the linear equation evaluated at `t - t_prev`.

> Note: Currently, **resource samples** are a part of simulation results, but we are planning to deprecate them in favor of resource profiles. 

## Simulated Activities
These are records of completed activity instances. They include not only the activities that were part of the plan, but also their child activities (see [decomposition](https://github.com/NASA-AMMOS/aerie/wiki/Activities#a-note-about-decomposition)).

## Unfinished Activities

## Events