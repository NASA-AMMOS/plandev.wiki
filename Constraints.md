
* [Defining Constraints](#defining-constraints)
* [Creating A Constraint](#creating-a-constraint-in-aerie)
* [Constraint Examples](#constraint-examples)
* [Constraint Violation Examples](#violation-examples)
* [Constraint Definition Nodes](#constraint-definition-nodes)

## Overview
When analyzing a simulation's results, it may be useful to detect windows where certain conditions are met. Constraints are the Aerie tool for fulfilling that role. A constraint is a condition on activities and resources that must hold through an entire simulation. If a constraint does not hold true at any point in a simulation, this is considered a violation. The results yielded by a simulation run will include a list of violation windows for every constraint that has been violated.

## Defining Constraints
Constraints are defined by JSON via the Aerie GraphQL API or in the Aerie UI. To define a constraint, a JSON object must be constructed matching the format of the various nodes we have defined (see our [comprehensive list of constraint definition nodes](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Constraints#constraint-definition-nodes)). Each node has a set of required fields, and a return type. For example, the `Transition` node requires a discrete resource, an "old" state and a "new" state, and returns a set of windows where that resource transitions from the "old" state to the "new" state.

Activity constraints are special in that the activity types involved must be declared at the start of the definition using the `ForEachActivity` node. This node requires three arguments: the activity type, an alias, and a constraint expression. The activity type should be the type of the activity being constrained, and the expression should be either another `ForEachActivity` or an expression that yields violation windows. The alias, however, is a string that is used to represent an instance of the activity type while defining the rest of the constraint expression. When evaluating constraints, this alias is replaced with each instance of the activity type and evaluated. For examples of this, see [below](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Constraints#constraint-examples).

## Creating a Constraint in Aerie
Constraints can be created via the Aerie GraphQL API. For an example of how to create a constraint for a mission model see the example, [Creating a constraints for a mission model](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Aerie-GraphQL-API-Software-Interface-Specification#creating-a-constraints-for-a-mission-model) detailed in the [Aerie GraphQL API Software Interface Specification](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Aerie-GraphQL-API-Software-Interface-Specification).

## Constraint Examples
To define a constraint, you will need to build it up from nodes of our [constraint syntnax tree](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Constraints#constraint-definition-nodes). To help get you started, here are a few examples:

#### Constraint Example 1
Let's start off with a basic constraint that a resource, let's call it BatteryTemperature, doesn't exceed some threshold, say 340. We do so by using `RealResource` to get the BatteryTemperature resource, and `RealValue` to get a real number we can compare a real resource profile to.
```json
{
  "type": "LessThanOrEqual",
  "left": {
    "type": "RealResource",
    "name": "BatteryTemperature"
  },
  "right": {
    "type": "RealValue",
    "value": 340
  }
}
```

#### Constraint Example 2
Now we examine a more complex constraint. Let's imagine a solar panel that rotates the panels to a certain angle. Suppose the panels can rotate as fast as 5 degrees per second, but are not allowed to go more than 3 degrees per second unless the spacecraft is operating in IDLE mode. For this we will use a real resource, PanelAngle, and a discrete resource, OpMode.

Note that this breaks down to two conditions, either of which must be true the entire simulation. This constraint should be satisfied as as either:
1. The OpMode is "IDLE"
2. The rate of the PanelAngle is no more than 3 degrees per second
```json
{
  "type": "Or",
  "expressions": [
    {
      "type": "EqualTo",
      "left": {
        "type": "DiscreteResource",
        "name": "OpMode"
      },
      "right": {
        "type": "DiscreteValue",
        "value": "IDLE"
      }
    },
    {
      "type": "LessThan",
      "left": {
        "type": "Rate",
        "profile": {
          "type": "RealResource",
          "name": "PanelAngle"
        }
      },
      "right": {
        "type": "RealValue",
        "value": 3
      }
    }
  ]
}
```

#### Constraint Example 3
The first example of an activity constraint we present says that whenever an instance of ActivityTypeA occurs, the value of ResourceX must be less than 10.0. Notice the top level expression inside the `ForEachActivity` is an `Or` with the first expression meaning "not during an instance of activity A". This crucial step is what says that when the instance is not active, the reset of the constraint doesn't apply. If this part were left out, the constraint would say that ResourceX must be less than 10.0 throughout the entire simulation.
```json
{
  "type": "ForEachActivity",
  "activityType": "ActivityTypeA",
  "alias": "actA",
  "expression": {
    "type": "Or",
    "expressions": [
      {
        "type": "Not",
        "expression": {
          "type": "During",
          "alias": "actA"
        }
      },
      {
        "type": "LessThan",
        "left": {
          "type": "RealResource",
          "name": "ResourceX"
        },
        "right": {
          "type": "RealValue",
          "value": 10.0
        }
      }
    ]
  }
}
```

#### Constraint Example 4
As a final example, we present a complex constraint containing two activity types, and several nested expressions. Most constraints should be much simpler than this, but this demonstrates just how capable the constraint syntax tree is.

The constraint below basically says this: For each pair of activities of type TypeA and TypeB, during the intersection of the two activities either parameter `b` of the TypeB instance must be false, or Resource ResC must be no greater than half of parameter `a` of the TypeA instance. Quite a mouthful, but here it is:
```json
{
  "type": "ForEachActivity",
  "activityType": "TypeA",
  "alias": "A",
  "expression": {
    "type": "ForEachActivity",
    "activityType": "TypeB",
    "alias": "B",
    "expression": {
      "type": "Or",
      "expressions": [
        {
          "type": "Or",
          "expressions": [
            {
              "type": "Not",
              "expression": {
                "type": "LessThan",
                "left": {
                  "type": "Times",
                  "profile": {
                    "type": "RealResource",
                    "name": "ResC"
                  },
                  "multiplier": 2.0
                },
                "right": {
                  "type": "AsReal",
                  "expression": {
                    "type": "Parameter",
                    "alias": "A",
                    "name": "a"
                  }
                }
              }
            },
            {
              "type": "Equal",
                "left": {
                  "type": "DiscreteValue",
                  "value": false
                },
                "right": {
                  "type": "Parameter",
                  "alias": "B",
                  "name": "b"
                }
              }
            ]
          },
          {
            "type": "Not",
            "expression": {
              "type": "During",
              "alias": "A"
            }
          },
          {
            "type": "Not",
            "expression": {
              "type": "During",
              "alias": "B"
          }
        }
      ]
    }
  }
}
```

## Violation Examples
Constraint violations contain two sets of information describing where constraints are violated. First, a list of associated activity instance IDs representing the activity instances in violation (this will be an empty list for constraints that don't involve activities). Second, the list of violation windows themselves tells when during the simulation violations occur.

Constraint violations are reported per activity instance, so it is entirely possible for multiple violations to be produced by a single constraint. This unambiguous representation clearly indicates activity instances that violate a constraint despite the constraint being defined at the type-level.

Below are several examples of constraint violations:

A single activity instance with ID "2" is in violation from time 5 to 7:
```json
{
  "activityInstanceIds": [ "2" ],
  "windows": [ [5, 7] ]
}
```

A constraint is violated from 2 to 4 and also from 5 to 8. No activities are involved in this violation.
```json
{
  "activityInstanceIds": [],
  "windows": [ [2, 4], [5, 8] ]
}
```

## Constraint Definition Nodes
Below we list all constraint definition nodes currently implemented in Aerie along with their required fields and return type. When defining a constraint, use names exactly as they appear here:

### Activity Constraint Related Nodes
Activity constraint related nodes make use of an `alias` field to represent individual activity instances. At constraint evaluation time, this alias is replaced with each instance of an activity type one at a time to determine which instances violate the provided constraint on an individual basis.

##### `ForEachActivity`
- **Return Type:** List of lists of violation windows
- **Return Value:** One list of violation windows for each activity instance in violation of a constraint
- **Required Fields:**
    - `activityType`: String representation of the activity type of interest
    - `alias`: String to represent instances of the provided activity type in the provided expression
    - `expression`: Either `ForEachActivity` node or any node that returns a set of windows

##### `ForbiddenActivityOverlap`
- **Return Type:** List of lists of violation windows (each inner list will have exactly one element, the violation window)
- **Return Value:** A list of violation windows where each forbidden overlap occurs
- **Required Fields:**
    - `activityType1`: String representation of the first activity type
    - `activityType2`: String representation of the second activity type

##### `InstanceCardinality`
- **Return Type:** List of violation windows
- **Return Value:** A list of violation windows where the number of instances of a given activity type is greater/less than the constrained value
- **Required Fields:**
    - `activityType`: String representation of the activity type of interest
    - `minimum`: Integer representation of the minimum instances that should occur throughout the duration of a plan
    - `maximum`: Integer representation of the maximum instances that should occur throughout the duration of a plan

##### `During`
- **Return Type:** Set of windows
- **Return Value:** The window from start to end of an activity instance
- **Required Fields:**
    - `alias`: String representing an activity instance as defined in a `ForEachActivity` node

##### `StartOf`
- **Return Type:** Set of windows
- **Return Value:** The start time of an activity instance
- **Required Fields:**
    - `alias`: String representing an activity instance as defined in a `ForEachActivity` node

##### `EndOf`
- **Return Type:** Set of windows
- **Return Value:** The end time of an activity instance
- **Required Fields:**
    - `alias`: String representing an activity instance as defined in a `ForEachActivity` node

##### `DiscreteParameter`
- **Return Type:** `DiscreteProfile`
- **Return Value:** Discrete profile of the specified parameter's value over the simulation bounds
- **Required Fields:**
    - `alias`: String representing an activity instance as defined in a `ForEachActivity` node
    - `name`: String name of activity parameter to get the value of

##### `RealParameter`
- **Return Type:** `LinearProfile`
- **Return Value:** Linear profile of the specified parameter's value over the simulation bounds
- **Required Fields:**
    - `alias`: String representing an activity instance as defined in a `ForEachActivity` node
    - `name`: String name of a real-valued activity parameter to get the value of

### Resource Profile Nodes
Resource constraint related nodes are generally used to define constraints on resources, though there are cases when they can be used in other ways i.e. constraining an activity parameter be less than some value.

##### `RealResource`
- **Return Type:** Linear profile
- **Return Value:** The profile of a real resource, or linear profile sourced from a real-valued discrete profile
- **Required Fields:**
    - `name`: String name of the resource to get the profile of

##### `RealValue`
- **Return Type:** Linear profile
- **Return Value:** A profile across the simulation bounds with constant value as provided
- **Required Fields:**
    - `value`: Real number to build a profile from

##### `Plus`
- **Return Type:** Linear profile
- **Return Value:** The sum of two linear profiles
- **Required Fields:**
    - `left`: An expression that yields a linear profile
    - `right`: An expression that yields a linear profile

##### `Times`
- **Return Type:** Linear profile
- **Return Value:** The profile achieved by multiplying a given profile by a real number
- **Required Fields:**
    - `profile`: An expression that yields a linear profile
    - `multiplier`: Real number to multiply the profile by

##### `Rate`
- **Return Type:** Linear profile
- **Return Value:** Linear profile representing the rate of change of another linear profile
- **Required Fields:**
    - `profile`: An expression that yields a linear profile

##### `DiscreteResource`
- **Return Type:** Discrete profile
- **Return Value:** The profile of a  resource
- **Required Fields:**
    - `name`: String name of the resource to get the profile of

##### `DiscreteValue`
- **Return Type:** Discrete profile
- **Return Value:** A profile across the simulation bounds with constant value as provided
- **Required Fields:**
    - `value`: Any value that can be [serialized](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Activity-Mappers#what-is-a-serializedvalue)

### Window Supplier Nodes
##### `Transition`
- **Return Type:** Set of windows
- **Return Value:** Set of points where a discrete profile exhibits transition from one state to another
- **Required Fields:**
    - `profile`: Any expression that yields a discrete profile
    - `from`: A [serializable](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Activity-Mappers#what-is-a-serializedvalue) value representing the state the profile must transition from
    - `to`: A [serializable](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Activity-Mappers#what-is-a-serializedvalue) value representing the state the profile must transition from

##### `Changed`
- **Return Type:** Set of windows
- **Return Value:** All windows where a given profile is not constant
- **Required Fields:**
    - `expression`: Any expression yielding a profile

##### `Equal`
- **Return Type:** Set of windows
- **Return Value:** Windows where a one profile is equal to another
- **Required Fields:**
    - `left`: Expression yielding a profile to be equal to another
    - `right`: Expression yielding a profile to compare `left` against (must be same type of profile)

##### `NotEqual`
- **Return Type:** Set of windows
- **Return Value:** Windows where a one profile is not equal to another
- **Required Fields:**
    - `left`: Expression yielding a profile to be not equal to another
    - `right`: Expression yielding a profile to compare `left` against (must be same type of profile)

##### `LessThan`
- **Return Type:** Set of windows
- **Return Value:** Windows where a linear profile is less than another linear profile
- **Required Fields:**
    - `left`: Expression yielding a linear profile to be less than another
    - `right`: Expression yielding a Linear profile to compare `left` against

##### `GreaterThan`
- **Return Type:** Set of windows
- **Return Value:** Windows where a linear profile is greater than another linear profile
- **Required Fields:**
    - `left`: Expression yielding a linear profile to be greater than to another
    - `right`: Expression yielding a linear profile to compare `left` against

##### `LessThanOrEqual`
- **Return Type:** Set of windows
- **Return Value:** Windows where a linear profile is less than or equal to another linear profile
- **Required Fields:**
    - `left`: Expression yielding a linear profile to be less than or equal to another
    - `right`: Expression yielding a linear profile to compare `left` against

##### `GreaterThanOrEqual`
- **Return Type:** Set of windows
- **Return Value:** Windows where a linear profile is greater than or equal to another linear profile
- **Required Fields:**
    - `left`: Expression yielding a linear profile to be greater than or equal to another
    - `right`: Expression yielding a linear profile to compare `left` against

##### `And`
- **Return Type:** Set of windows
- **Return Value:** Intersection of windows from all provided expressions
- **Required Fields:**
    - `expressions`: List of expressions that yield sets of windows

##### `Or`
- **Return Type:** Set of windows
- **Return Value:** Union of windows from all provided expressions
- **Required Fields:**
    - `expressions`: List of expressions that yield sets of windows

##### `Not`
- **Return Type:** Set of windows
- **Return Value:** The subtraction of windows from an expression from simulation bounds
- **Required Fields:**
    - `expression`: Expression yielding sets of windows

##### `IfThen`
- **Return Type:** Set of windows
- **Return Value:** The `Not` of the condition `Or`'d with the expression
- **Required Fields:**
    - `condition`: Expression yielding a set of windows
    - `expression`: Expression yielding a set of windows