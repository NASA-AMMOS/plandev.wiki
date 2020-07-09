## What is a Constraint?
Constraints can be used to specify undesired behavior.  These constraints can be expressed in relation to a `State` or an `Activity`.  At the end of the execution of a simulation, the results of the simulation will be used to evaluate the constraints.  A constraint is violated if the behavior it specifies occurs.  The execution of a simulation will result in a list of constraint violations.  A constraint violation is represented by a `ConstraintViolation` type in the Merlin-SDK, and has information such as the name of the constraint that was violated, the id, the violation message, and the windows representing the times during which the violations occurred.

## What types of behavior can I specify with a State based Constraint? 
States have build in convenience methods that you can use to specify constraints.  You can use these methods to check if the value of a state is less than, greater than, less than or equal to, greater than or equal to, or equal to a certain value. If you are using IntelliJ, you can type the name of a state and use the autocompletion to view the different methods that are available to you.

For example, here is a constraint that, when evaluated, will capture the windows during which the `instrumentDataBits` state had a value greater than `100000.0`:  
```
ConsumableState instrumentDataBits = factory.createConsumableState("instrumentData", 0.0);   
Constraint maxData = instrumentDataBits.whenGreaterThan(100000.0);
```

You can make more complex states by using `.and` and `.or` on a Constraint type.  For example, you may want a constraint to capture a range of values that are prohibited:  
```
ConsumableState batteryCapacity = factory.createConsumableState("batteryCapacity", 100);  
Constraint capacityWarningRange = batteryCapacity.whenGreaterThan(30.0).and(batteryCapacity.whenLessThanOrEqualTo(50.0));
```

Here is a constraint that specifies that the camera data bits and the instrument data bits cannot both be greater than `1000`.
```
Constraint maxCombinedDataBits = cameraDataBits.whenGreaterThan(1000).and(instrumentDataBits.whenGreaterThan(1000));
```

## How should I create a constraint to use in my simulation?
Constraints are defined in the `Constraint` interface, and are implemented in the `ViolableConstraint` class.  Using a `ViolableConstraint`, additional information such as the constraint id, violation message, category, and name can be captured using builders.  A list of ViolableConstraints should be added in your adaptation.  You can reuse the file `SampleMissionStates` provided in the `sample-adaptation.states` package as a template by replacing the existing `ViolableConstraint` list with your own.  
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
No.  A constraint is evaluated after the simulation of the schedule has occurred.

## What happens after a constraint is violated?
A `ConstraintViolation` object represents a violated `ViolableConstraint`.  The ConstraintViolation has the following information:
* id
* name
* violation message
* violation category
* associated state IDs
* associated activity IDs
* a list of windows during which the violations occurred 
