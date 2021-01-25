- To include: workarounds for activity and parameter mappers

The mission system's behavior is modeled as a series of activities that emit discrete events. These events are manifested by the real mission system as the schedule of tasks of ground based assets and a spacecraft's onboard sequences, commands, or flight software. Activities in Merlin are entities whose role is to emit stimuli (events) to which the mission model reacts. Activities can therefore describe the relation: "when this activity occurs, this kind of thing should happen".

An activity type is a prototype for activity instances to be executed in a simulation. Activity types are defined by java classes that provide an `EffectModel` to Merlin, along with a set of parameters. Each activity type exists in its own .java file, though activity types can be organized into hierarchical packages, for example as `gov.nasa.jpl.europa.clipper.gnc.TCMActivity`

Activity types consist of:
-   metadata
-   parameters that describe the range in execution and effects of the activity
-   effect model that describes how the system will be perturbed when the activity is executed.

## Activity Annotation
In order for Merlin to detect an activity type, its class must be annotated with the `@ActivityType` tag. An activity type is declared with its name using the following annotation:

```java
@ActivityType(name="TurnInstrumentOff", generateMapper=True)
```

By doing so, the Merlin annotation processor can discover all activity types declared in the mission model, validate that activity type names are unique. The optional `generateMapper` flag tells Merlin to generate an activity mapper for the activity. If this is left out, or set to false, a custom [activity mapper](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Activity-Mappers) must be provided for the activity type.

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
Activity parameters provide the ability to tailor the behavior of an activity instance's effect model without changing the activity type. These parameters can be used to determine the effects of the activity, as well as its duration, decomposition and expansion into commands.

```java
/**
 * The bus power consumed by the instrument while it is turned on measured in Watts
 */
@Parameter
public double instrumentPower_W = 100.0;
```

The Merlin annotation processor is used to extract and generate serialization code for parameters of activity types. The annotation processor also allows authors of a mission model to create mission specific parameter types, ensuring that they will be recognized by the Merlin framework.

Parameters of an activity can be validated and restricted by providing one or more validation methods, designated by the `@Validation` annotation:

```java
@Validation("instrument power must be between 0.0 and 1000.0")
public boolean validateInstrumentPower() {
  return instrumentPower_W >=  0.0 && instrumentPower_W <=  1000.0;
}
```

Such validation methods are picked up by the Merlin annotation processor, and whenever an instance of an activity type is created, each validation method for the type is run. If one of the validation methods returns false, the error message (provided by the annotation) is reported and activity instance creation is rejected.

## Activity Effect Model
Effects of activity types must be defined in an inner `EffectModel` class. The `EffectModel` class must extend the Merlin `Task` class, and contain a `run()` method, to be called by the simulation engine when an activity instance is executed. The `run()` method should take an instance of the adaptation's `Mission` class, enabling access to resources. Extending the `Task` class allows for simple, easy calls to the following Merlin effect methods:

- `delay(duration)`: Delay the currently-running activity for the given duration. On resumption, it will observe effects caused by other activities over the intervening timespan.
- `waitFor(activityId)`: Delay the currently-running activity until the activity with specified ID has completed. On resumption, it will observe effects caused by other activities over the intervening timespan.
<!-- - `waitForChildren()`: Delay the currently-running activity until all child activities have completed. On resumption, it will observe effects caused by other activities over the intervening timespan. -->
- `spawn(activity)`: Spawn a new activity as a child of the currently-running activity at the current point in time. The child will initially see any effects caused by its parent up to this point. The parent will continue execution uninterrupted, and will not initially see any effects caused by its child.
<!-- - `spawnAfter(duration, activity)`: Asynchronously spawn a new activity as a child of the currently-running activity at the specified duration after the current point in time. The child will initially see any effects caused by its parent up to that point. The parent will continue execution from the current time point uninterrupted, and will not initially see any effects caused by its child. -->
- `call(activity)`: Spawn a new activity as a child of the currently-running activity at the current point in time. The child will initially see any effects caused by its parent up to this point. The parent will halt execution until the child activity has completed. This is equivalent to calling `waitFor(spawn(activity))`.

A full example Activity Type is given below to showcase how an effect model looks in context:

```java
@ActivityType(name="RunHeater", generateMapper=true)
public class RunHeater {

    private static final int energyConsumptionRate = 1000;

    @Parameter
    public long durationInSeconds;

    @Validation("duration must be positive")
    public boolean validateDuration() {
        return durationInSeconds > 0;
    }

    public final class EffectModel extends Task {
        public void run(final Mission mission) {
        final double totalEnergyUsed = durationInSeconds * energyConsumptionRate;

        spawn(new PowerOnHeater());
        mission.batteryCapacity.use(totalEnergyUsed);

        delay(durationInSeconds, Duration.SECONDS);

        call(new PowerOffHeater());
    }
}
```

This activity first places a `PowerOnHeater` activity at the start of the activity. Next the total energy used by running a heater for a parameterized duration is subtracted from the batteryCapacity state (see [Models and Resources](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Models-and-Resources) for more information). Next the activity pauses until the duration has been reached before spawning a `PowerOffHeater` activity, after which the activity will complete execution.

## A Note about Decomposition
In Merlin mission models, decomposition of an activity is not an independent method, rather it is defined within the effect model by means of invoking child activities. These activities can be invoked using the `call()` method, where the rest of the effect model waits for the child activity to complete; or using the `spawn()`method, where the effect model continues to execute without waiting for the child activity to complete. This method allows any arbitrary serial and parallel arrangement of child activities. This approach replaces duration estimate based wait calls with event based waits. Hence, this allows for not keeping track of estimated durations of activities, while also improving the readability of the activity procedure as a linear sequence of events.

<!-- COMMENTING THIS FOR NOW, BECAUSE WITHOUT spawnAfter() THIS IS NOT QUITE TRUE
If desirable, users can choose to follow APGEN / Blackbird paradigm by simply spawning all child activities at the beginning of the modelEffects() method, and then posting effects interleaved with `waitFor(duration)` method, where the duration is the estimate for child activity durations.
-->
