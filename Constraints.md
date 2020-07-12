## What is a Constraint?
Constraints can be used to specify undesired behavior.  These constraints can be expressed in relation to a `State` or an `Activity`.  At the end of the execution of a simulation, the results of the simulation will be used to evaluate the constraints.  A constraint is violated if the behavior it specifies occurs.  The execution of a simulation will result in a list of constraint violations.  A constraint violation is represented by a `ConstraintViolation` type in the Merlin-SDK, and has the following information: 
* constraint name
* constraint id, 
* constraint violation message, 
* a list of windows representing the times during which violations occurred

## What types of behavior can I specify with a State based Constraint? 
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
