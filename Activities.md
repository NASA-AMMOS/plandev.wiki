An activity is a modeled unit of mission system behavior to be utilized for simulations during planning. Activities emit events which can have various effects on modeled resources, and can be modulated through input parameters. Activities can represent any part of the mission system behavior such as the availability of ground assets, or the execution of commands by the flight software or the instruments. In other words, activities in Merlin are entities whose role is to emit stimuli (events) to which the mission model reacts. Activities can therefore describe the relation: "when this activity occurs, this kind of thing should happen".

An activity type is a prototype for activity instances to be executed in a simulation. Activity types are defined by java classes that provide an `EffectModel` to Merlin, along with a set of parameters. Each activity type exists in its own .java file, though activity types can be organized into hierarchical packages, for example as `gov.nasa.jpl.europa.clipper.gnc.TCMActivity`

Activity types consist of:
-   metadata
-   parameters that describe the range in execution and effects of the activity
-   effect model that describes how the system will be perturbed when the activity is executed.

## Activity Annotation
In order for Merlin to detect an activity type, its class must be annotated with the `@ActivityType` tag. An activity type is declared with its name using the following annotation:

```java
@ActivityType("TurnInstrumentOff")
```

By doing so, the Merlin annotation processor can discover all activity types declared in the mission model, and validate that activity type names are unique.

## Activity Metadata
Metadata of activities are structured such that the Merlin annotation processor can extract this metadata given particular keywords. Currently, the Merlin annotation processor recognizes the following tags: `contact, subsystem, brief_description, `and` verbose_description.`

These metadata tags are placed in a JavaDocs style comment block above the Activity Type to which they refer. For example:

```java
/**
 * @subsystem Data
 * @contact mkumar
 * @brief_description A data management activity that deletes old files
 */
```

These tags are processed, at compile time, by the annotation processor to create documentation for the Activity types that are described in the mission model.

## Activity Parameters
Activity parameters provide the ability to modulate the behavior of an activity instance's effect model without changing the activity type. These parameters can be used to determine the effects of the activity, as well as its duration, decomposition and expansion into commands.

```java
/**
 * The bus power consumed by the instrument while it is turned on measured in Watts
 */
@Parameter
public double instrumentPower_W = 100.0;
```

The Merlin annotation processor is used to extract and generate serialization code for parameters of activity types. The annotation processor also allows authors of a mission model to create mission-specific parameter types, ensuring that they will be recognized by the Merlin framework. For more information on mission-specific parameter types, see [Value Mappers](https://github.com/NASA-AMMOS/aerie/wiki/Activity-Mappers#value-mappers).

For models written in Java 16 and above, activity type parameters may be alternatively defined by using Record classes. Record classes are a special type of class intended to provide implicit functionality for classes and reduce verbosity in class definitions. For more information on records in Java 16+, see [Java Record Classes](https://docs.oracle.com/en/java/javase/16/language/records.html). 

To define parameters in Java record classes, simply declare their name and type in the header for the record class. 

```java
@ActivityType("RotateCamera")
public final record RotateCameraActivity(float degrees, boolean clockwise) { ... }
```

For any activity types not declared using records, each of the parameters will be inferred as having a default value. In this sense, these parameters are all optional, such that a planner instantiating a given activity is not required to provide non-default values for these parameters. This can be demonstrated in the prior example, where `instrumentPower_W` is given a default value of `100.0`.

In record-style definitions, activities can have parameters which are either all required to be given a non-default value by the planner/user, or all optional such that they have a default value. 

To provide an activity definition with default values for **all** of its parameters, provide a factory method that returns a default instance of the activity type. While the method name for this default factory can take any name, the method should be annotated with `@Template`.

```java
@ActivityType("RotateCamera")
public final record RotateCameraActivity(float degrees, boolean clockwise) { 
    public static @Template RotateCameraActivity defaults() {
        return new RotateCameraActivity(30.0, true);
    }
}
```

To provide an activity definition with default values for **some** of its parameters, provide a nested class with fields representing the type, name, and default value of the desired default parameters. While the name for this nested class can take any name, the class should be annotated with `@WithDefaults`.

```java
@ActivityType("CapturePhoto")
public final record CapturePhotoActivity(int pixelWidth, int pixelHeight, double dlRate) {
    public static @WithDefaults final class Defaults {
        public static double dlRate = 3200.0;
    }
}
```

To define an activity type as having all required parameters (with no defaults), simply do not provide any template or factory methods. An activity defintion without such a method will be inferred as only having non-default parameters that must be provided by the planner/user.

```java
@ActivityType("TurnInstrumentOff")
public final record TurnInstrumentOffActivity(boolean resetState) {
    //No Default set by the modeler
    //The parameter resetState MUST be provided by the user
}
```

## Validations 
An activity instance can be validated by providing one or more methods annotated by `@Validation`.
The annotation message specifies the message to present to a planner when the validation fails. For example:

```java
@Validation("instrument power must be between 0.0 and 1000.0")
public boolean validateInstrumentPower() {
  return (instrumentPower_W >= 0.0) && (instrumentPower_W <= 1000.0);
}
```

The Merlin annotation processor identifies these methods and arranges for them to be invoked whenever the planner instantiates an activity.
A message will be provided to the planner for each failing validation, so the order of validation methods does not matter.

## Activity Effect Model
Every activity type has an associated "effect model" that describes how that activity impacts mission resources. An effect model is a method on the activity type class annotated with `@EffectModel`; there can only be one such method, and by convention it is named `run` that accepts the top-level `Mission` model as a parameter. This method is invoked when the activity begins, paused when the activity waits a period of time, and resumes when that period of time passes. The activity's computed duration will be measured from the instant this method is entered, and extends either until the method returns or until all spawned children of the activity have completed -- whichever is longer.

**Exceptions:**
If an uncaught exception is thrown from an activity's effect model, the simulation will halt. No later activities will be performed, and simulation time will not proceed beyond the instant at which the exception occurred. As such, uncaught exceptions are essentially treated as fatal errors. We advise mission models to employ uncaught exceptions sparingly, as it deprives planners of information about the behavior of the spacecraft after the fault. (At least as of 2021-06-11, an uncaught exception will cause the simulation to abort without producing *any* results -- not even up to the point of failure.) On the other hand, uncaught exceptions may be useful to identify bugs in the mission model or situations that the mission model is not intended to simulate.

**Actions:**
An activity's effect model may wait for time to pass, spawn other activities, and affect spacecraft state. Spacecraft state is affected via the `Mission` model parameter, which depends on the details of the modeled mission systems. (See [Developing a Mission Model](https://github.com/NASA-AMMOS/aerie/wiki/Developing-a-Mission-Model) for more on mission modeling.)

Actions related to the passage of simulation time are provided as static methods on the `merlin.framework.ModelActions` class:

- `delay(duration)`: Delay the currently-running activity for the given duration. On resumption, it will observe effects caused by other activities over the intervening timespan.
- `waitFor(activityId)`: Delay the currently-running activity until the activity with specified ID has completed. On resumption, it will observe effects caused by other activities over the intervening timespan.
- `waitUntil(condition)`: Delay the currently-running activity until the provided `Condition` becomes true. On resumption, it will observe effects caused by other activities over the intervening timespan.
<!-- - `waitForChildren()`: Delay the currently-running activity until all child activities have completed. On resumption, it will observe effects caused by other activities over the intervening timespan. -->

Actions related to spawning other activities are provided by the generated `ActivityActions` class, usually found under the `generated` package within your codebase.

- `spawn(activity)`: Spawn a new activity as a child of the currently-running activity at the current point in time. The child will initially see any effects caused by its parent up to this point. The parent will continue execution uninterrupted, and will not initially see any effects caused by its child.
<!-- - `spawnAfter(duration, activity)`: Asynchronously spawn a new activity as a child of the currently-running activity at the specified duration after the current point in time. The child will initially see any effects caused by its parent up to that point. The parent will continue execution from the current time point uninterrupted, and will not initially see any effects caused by its child. -->
- `call(activity)`: Spawn a new activity as a child of the currently-running activity at the current point in time. The child will initially see any effects caused by its parent up to this point. The parent will halt execution until the child activity has completed. This is equivalent to calling `waitFor(spawn(activity))`.


For example, consider a simple activity for running the on-board heaters:

```java
@ActivityType("RunHeater")
public final class RunHeater {
    private static final int energyConsumptionRate = 1000;

    @Parameter
    public long durationInSeconds;

    @Validation("duration must be positive")
    public boolean validateDuration() {
        return durationInSeconds > 0;
    }

    @EffectModel
    public void run(final Mission mission) {
        spawn(new PowerOnHeater());

        final double totalEnergyUsed = durationInSeconds * energyConsumptionRate;
        mission.batteryCapacity.use(totalEnergyUsed);

        delay(durationInSeconds, Duration.SECONDS);

        call(new PowerOffHeater());
    }
}
```

This activity first spawns a `PowerOnHeater` activity, which then continues concurrently with the current `RunHeater` activity. Next, the total energy to be used by the heater is subtracted is subtracted from the remaining battery capacity (see [Models and Resources](https://github.com/NASA-AMMOS/aerie/wiki/Models-and-Resources)). The energy used depends on the duration parameter of the activity, allowing the activity's effect to be tuned by the planner. Next, the activity waits for the desired heater runtime to elapse, then spawns and waits for a `PowerOffHeater` activity. The activity completes after both children have completed.

## A Note about Decomposition
In Merlin mission models, decomposition of an activity is not an independent method, rather it is defined within the effect model by means of invoking child activities. These activities can be invoked using the `call()` method, where the rest of the effect model waits for the child activity to complete; or using the `spawn()`method, where the effect model continues to execute without waiting for the child activity to complete. This method allows any arbitrary serial and parallel arrangement of child activities. This approach replaces duration estimate based wait calls with event based waits. Hence, this allows for not keeping track of estimated durations of activities, while also improving the readability of the activity procedure as a linear sequence of events.

<!-- COMMENTING THIS FOR NOW, BECAUSE WITHOUT spawnAfter() THIS IS NOT QUITE TRUE
If desirable, users can choose to follow APGEN / Blackbird paradigm by simply spawning all child activities at the beginning of the modelEffects() method, and then posting effects interleaved with `waitFor(duration)` method, where the duration is the estimate for child activity durations.
-->
