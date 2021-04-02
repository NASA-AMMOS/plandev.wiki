-- Rewriting in progress --  

## Overview
When analyzing a simulation's results, it may be useful to detect windows where certain conditions are met. Constraints are the Aerie tool for fulfilling that role. A constraint is a condition on activities and resources that must hold through an entire simulation. If a constraint does not hold true at any point in a simulation, this is considered a violation. The results yielded by a simulation run will include a list of violation windows for every constraint that has been violated.

## Defining Constraints
Constraints can be defined via JSON using GraphQL in the Aerie UI. To define a constraint, a json object must be constructed matching the format of the various nodes we have defined (see our [comprehensive list of constraint definition nodes](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Constraints#constraint-definition-nodes)). Each node has a set of required fields, and a return type. For example, the `Transition` node requires a discrete resource, an "old" state and a "new" state, and returns a set of windows where that resource transitions from the "old" state to the "new" state.

Activity constraints are special in that the activity types involved must be declared at the start of the definition using the `ForEachActivity` node. This node requires three arguments: the activity type, an alias, and a constraint expression. The activity type should be the type of the activity being constrained, and the expression should be either another `ForEachActivity` or an expression that yields violation windows. The alias, however, is a string that is used to represent an instance of the activity type while defining the rest of the constraint expression. When evaluating constraints, this alias is replaced with each instance of the activity type and evaluated. For examples of this, see [below](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Constraints#constraint-examples).

## Constraint Examples
TODO

## Violation Examples
TODO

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

##### `Parameter`
- **Return Type:** `SerializedValue`
- **Return Value:** The value of the activity parameter with given name
- **Required Fields:**
    - `alias`: String representing an activity instance as defined in a `ForEachActivity` node
    - `name`: String name of activity parameter to get the value of

### Resource Profile Nodes
Resource constraint related nodes are generally used to define constraints on resources, though there are cases when they can be used in other ways i.e. constraining an activity parameter be less than some value.

##### `RealResource`
- **Return Type:** Linear profile
- **Return Value:** The profile of a real resource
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

##### `AsReal`
- **Return Type:** Linear profile
- **Return Value:** A linear profile representation of a discrete profile of real numbers
- **Required Fields:**
    - `expression`: Any expression that yields a discrete profile of real numbers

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
- **Return Value:** The subtraction of windows from an expession from simulation bounds
- **Required Fields:**
    - `expression`: Expression yielding sets of windows