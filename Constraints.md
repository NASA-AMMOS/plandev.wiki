1. _**Try and have section titles that are not questions. For those which are questions maybe create a Constraints FAQ section at the end of this**_
2. _**Remove any use of personal pronouns**_
3. _**Let's use lists and other devices to conceptually break up content. If you find yourself writing multiple paragraphs of detail, let's flag this as needing a diagram or some sort of visual aid in the future.**_
4. _**We must try to approach documentation as writing a detailed guidebook/cookbook. We need to think of this material through the eyes and level of understanding of a JPL intern new to Planning. As such we need to offer more description and hand holding. We need to help people learn how to reason about Constraints in an Aerie fashion.**_

## Constraints
Constraints can be used to specify undesired behavior. These constraints can be expressed in relation to a `State` or an `Activity`. At the end of the execution of a simulation, the results of the simulation will be used to evaluate the constraints. A constraint is violated if the behavior it specifies occurs.

The results of an execution of a simulation will include a list of constraint violations.  Constraint violations can be reviewed in the UI. A constraint violation is represented by a `ConstraintViolation` type in the Merlin-SDK, and has the following information: 
* constraint name - a user provided name
* constraint id - a user provided id 
* constraint violation message - a user provided message the should describe the violation that occurred
* a list of windows representing the times during which violations occurred - this list is a result of constraint evaluation

For example, the mission a user is working on may mandate that the battery state of charge for the spacecraft should never be less than 30% of its full charge. In this case, the adapter can represent this unwanted behavior with a constraint. They can provide information such as the name of the constraint, the id, and the violation message. After simulation, the adapter can review the UI to see if when the battery state of charge dips below 30% in their plan.

## Defining Constraints
_**Can we expand this description of how constraints are composed, the various options, descriptions of each of the logical operators, how compound/complex constraints are composed of windows. I think this will really help users understand how what they are composing are going to be reasoned about/evaluated.**_
### Introduction
Constraints can be uesd to express simple undesired behavior, such as the following:   
```The battery state of charge should be above 30% of its full capacity at all times.```

They can also be used to express more complicated undesired behavior, such as the following:   
```When the S/C is less than 0.5AU from the Sun, the maximum rate in the x direction cannot exceed 2mrad/sec, the camera instrument must be off, and a downlink activity should not occur.```

This section describes how to represent these types of behavior using the tools in the Merlin-SDK.

### Atomic Constraints
`Atomic Constraints` are constraints that describe the behavior of one State or one Activity. These constraints can be used as building blocks to create `Compound Constraints`. Alternatively, `Atomic Constraints` can be thought of as constraints that can not be "broken down" any further. 

For example, consider the adaptation includes the following states and activities:
* `batterySOC`: a `State` that represents battery state of charge as a percentage
* `distanceFromSun`: a `State` represents the S/C distance from the sun in AU
* `cameraStatus`: a `State` that represents the camera status as an enum with the following values: `on, off, standby`
* `downlinkData`: an `Activity` that represents the downlink of data from the S/C


All of the following are examples of `Atomic Constraints`:
* `batterySOC` below 30
* `distanceFromSun` less than 0.5
* `cameraStatus` is `on`
* `downlinkData` is occurring

### Behavior Specified by Atomic Constraints
The evaluation of a constraint can be thought of as the answer to the following query: when in the schedule does this behavior occur? The type of behavior in question is specified by the adapter. Depending on the object being referenced by the `Atomic Constraint`, there are different types of behavior that can be expressed.

There are different types of queries that an `Atomic Constraint` can be used to answer depending on the object the `Atomic Constraint` is referencing.
#### States
A `State` has built in convenience methods that can be used to specify constraints. These following methods provide the following queries about a state's value.  A well configured IDE can help with discovery (via autocompletion) of the different constraint query methods available.

* `whenLessThan(Double x)`
* `whenGreaterThan(Double x)`
* `whenLessThanOrEqualTo(Double x)`
* `whenGreaterThanOrEqualTo(Double x)`
* `whenEqualWithin(Double x, Double tolerance)`

Adapters can also specify their own condition:
* `when(Predicate<Double> condition)`

For example, an adapter could create a constraint that, when evaluated, will provide the windows during which the battery state of charge is below 30% with the following code:
```Constraint socMin = batterySOC.whenLessThan(30);```

Alternatively, an adapter could chose not to use the convenience methods and supply their own lambda:
```Constraint socMin = batterySOC.when(x -> x < 30);```

### The Evaluation of Atomic Constraints & Windows
A constraint is evaluated against the schedule that is produced by a simulation. The schedule describes the simulated effects of activities, and captures when activity instances started and ended and and how the value represented by a state changes over time. When an atomic constraint is evaluated, it is evaluated over the entire duration of a schedule. In other words, the constraint will be evaluated from time t=0, or the beginning of the plan, to time t=schedule end. 

The violation of a constraint is captured by a `Window`.  A `Window` is a Merlin-SDK object that has a start and an end duration.  The evaluation of a constraint produces a list of disjoint `Window`s, where each `Window` represents the duration of a violation.  The start and end times of a violation can be produced by adding the start and end durations with the start time of the schedule.  A user can use the Aerie Planning UI to visualize these violation windows. 

For example, consider a constraint representing `batterySOC` below 30, and a schedule that starts at time 0μs and ends at 100μs. In this hypothetical schedule, the `batterySOC` starts at 100, and is set to 25 at 75μs, and then set to 35 at 80μs.  The evaluation of this constraint will produce one violation, which the Merlin-SDK will represent as a `Window` with the `start` duration as 75μs and the `end` duration as 80μs.

## How should I create a constraint to use in my simulation?
Constraints that can be violated during a simulation can be defined using the `ViolableConstraint` class.  In addition to defining a violable condition, the `ViolableConstraint` class includes additional information such as the constraint id, violation message, category, and name.  A list of all `ViolableConstraints` should be included in the states file such that the Querier (seen [here](https://github.jpl.nasa.gov/MPS/aerie/wiki/Developing-an-Adaptation#querier)) can easily get all `ViolableConstraints` to determine constraint violations for a simulation.  
An example of a ViolableConstraint:   
```
ViolableConstraint socConstraint  
    =  new ViolableConstraint(batteryCapacity.whenLessThan(30))   
        .withId("minSOC")   
        .withName("Min Battery SoC")   
        .withMessage("Battery Capacity severely low")   
        .withCategory("severe");
``` 

## How is a constraint violated?
If, at any point in the simulation, a violable constraint's condition is met, the constraint has been violated.  A constraint can be violated at multiple times during the simulation.  These times are reported as ranges using windows. 

## Is this related to scheduling?
No.  A constraint is evaluated after the both simulation and scheduling has occurred.

## What happens after a constraint is violated?
Whereas a `ViolableConstraint` defines a condition that _may_ be violated, a `ConstraintViolation` object is used to represent actual violations of a `ViolableConstraint` for a given simulation. The `ConstraintViolation` class largely contains the same information as a `ViolableConstraint`, with an additional field specifying windows of violation. In fact, a `ConstraintViolation` object can be created by simply passing in a `ViolableConstraint` as well as the list of violation windows.

The Merlin-SDK `SimpleSimulator` will return `SimulationResults` after executing a simulation, which contain a list of `ConstraintViolation` objects.  The information contained by the list of constraint violations is serialized into a JSON format, and this data is then sent to the [Aerie Planning UI](https://github.jpl.nasa.gov/MPS/aerie/wiki/Aerie-Planning-UI). The UI can be used to inspect the windows of violated constraints.  The UI visualizes constraint with transparent red box superimposed on a timeline. For example, the image below displays when a constraint on the `batterCapacity` state is being violated.
