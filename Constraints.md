## What is a Constraint?
Constraints can be used to specify undesired behavior.  These constraints can be expressed in relation to a `State` or an `Activity`.  At the end of the execution of a simulation, the results of the simulation will be used to evaluate the constraints.  A constraint is violated if the behavior it specifies occurs.  The execution of a simulation will result in a list of constraint violations.  A constraint violation is represented by a `ConstraintViolation` type in the Merlin-SDK, and has information such as; 
* the name of the constraint that was violated,
* the id, 
* the violation message, 
* and the windows representing the times during which the violations occurred.

## What types of behavior can I specify with a State based Constraint? 
States have built in convenience methods that you can use to specify constraints.  These methods provide the following queries about a state's value
* less than
* greater than
* less than or equal to
* greater than or equal to
* equal to a certain value 
A well configured IDE can help with discovery (via autocompletion) of the different constraint query methods available.

For example, the following constraint, when evaluated, will capture the windows during which the `instrumentDataBits` state had a value greater than `100000.0`:  
```
ConsumableState instrumentDataBits = factory.createConsumableState("instrumentData", 0.0);   
Constraint maxData = instrumentDataBits.whenGreaterThan(100000.0);
```

One can compose complex constraint queries by using `.and` and `.or` on a Constraint type.  The following example deomnstrates a constraint which captures a range of prohibited values.  
```
ConsumableState batteryCapacity = factory.createConsumableState("batteryCapacity", 100);  
Constraint capacityWarningRange = batteryCapacity.whenGreaterThan(30.0).and(batteryCapacity.whenLessThanOrEqualTo(50.0));
```

Here is a constraint that specifies that the camera data bits and the instrument data bits cannot both be greater than `1000`.
```
Constraint maxCombinedDataBits = cameraDataBits.whenGreaterThan(1000).and(instrumentDataBits.whenGreaterThan(1000));
```

## How should I create a constraint to use in my simulation?
Constraints are implemented as a `ViolableConstraint` class.  Using a `ViolableConstraint`, additional information such as the constraint id, violation message, category, and name can be captured using builders.  A list of `ViolableConstraints` should be added in to an Adaptation.  One may reuse the file `SampleMissionStates` provided in the `sample-adaptation.states` package as a template by replacing the existing `ViolableConstraint` list with a custom list.  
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
If, at any point in the simulation, the behaviors specified by the constraints in the adaptation occur, the constraint has been violated.  A constraint can be violated at multiple times during the simulation.  These times are reported as ranges using windows. 

## Is this related to scheduling?
No.  A constraint is evaluated after the both simulation and scheduling has occurred.

## What happens after a constraint is violated?

_**This section doesn't make sense**_

A `ConstraintViolation` object represents a violated `ViolableConstraint`.  The ConstraintViolation has the following information:
* id
* name
* violation message
* violation category
* associated state IDs
* associated activity IDs
* a list of windows during which the violations occurred 
