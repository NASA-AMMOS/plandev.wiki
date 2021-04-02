-- Rewriting in progress --  

## Overview
When analyzing a simulation's results, it may be useful to detect windows where certain conditions are met. Constraints are the Aerie tool for fulfilling that role. A constraint is a condition on activities and resources that must hold through an entire simulation. If a constraint does not hold true at any point in a simulation, this is considered a violation. The results yielded by a simulation run will include a list of violation windows for every constraint that has been violated.

## Defining Constraints
Constraints can be defined via JSON using GraphQL in the Aerie UI. To define a constraint, a json object must be constructed matching the format of the various nodes we have defined (see [below](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Constraints#constraint-definition-nodes))

### Constraint Definition Nodes
TODO

## Constraint Examples
TODO

## Violation Examples
TODO