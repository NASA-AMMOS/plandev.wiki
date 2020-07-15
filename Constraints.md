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
 
States have built in convenience methods that you can use to specify constraints.  These methods provide the following queries about a state's value:
* less than
* greater than
* less than or equal to
* greater than or equal to
* equal to a certain value 

A well configured IDE can help with discovery (via autocompletion) of the different constraint query methods available.

For example, the following constraint, when evaluated, will capture the windows during which the `instrumentDataBits` state had a value greater than `100000.0`:  
```
DoubleState instrumentDataBits = factory.cumulative("instrumentData", 0.0);   
Constraint maxData = instrumentDataBits.whenGreaterThan(100000.0);
```

One can compose complex constraint queries by using `.and` and `.or` on a Constraint type.  The following example demonstrates a constraint which captures a range of prohibited values.  
_We need to explain in more detail examples such as the following_
```
DoubleState batteryCapacity = factory.cumulative("batteryCapacity", 100);  
Constraint capacityWarningRange = batteryCapacity.whenGreaterThan(30.0).and(batteryCapacity.whenLessThanOrEqualTo(50.0));
```

Here is a constraint that specifies that the camera data bits and the instrument data bits cannot both be greater than `1000`.
```
Constraint maxCombinedDataBits = cameraDataBits.whenGreaterThan(1000).and(instrumentDataBits.whenGreaterThan(1000));
```

## What types of behavior can I specify with an Activity based Constraint?
...tbd convenience methods for activity constraints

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
