An adaptation defines a set of activity types and states that make up a system model to be simulated by Merlin. To create an adaptation, the merlin-sdk must be included in your Java project. The merlin-sdk JAR file is available in [Artifactory](https://cae-artifactory.jpl.nasa.gov/) at this [location](https://cae-artifactory.jpl.nasa.gov/artifactory/webapp/#/artifacts/browse/tree/General/general/gov/nasa/jpl/aerie/aerie-release-0.3.0.tar.gz). <- *Link must be udpated to 0.4.0 after the release*

Note that to access the download link for the merlin-sdk, you will need to log in to Artifactory. Once downloaded, decompress the file to your desired location. The merlin-sdk.jar file is available under the merlin-sdk folder. 
Include this JAR as a library in your Java project. Instructions how to include a library in a project for your Java IDE should be easy to find online.

## Adaptation Class
Every adaptation must provide an adaptation class which satisfies the following:

1. Use `@Adaptation` annotation on the class, declaring adaptation name and version
1. Implement the `MerlinAdaptation` interface, supplying an Event type
1. Provide activity mappers by implementing the `getActivityMapper()` method
1. Provide a Querier by implementing the `makeQuerier()` method

Below is an example of an Adaptation class which uses custom ExampleEvent and ExampleQuerier types, which will be discussed in the proceeding sections:


### ExampleAdaptation Class
```java
package gov.nasa.jpl.example;

@Adaptation(name="example", version="0.1")
public class ExampleAdaptation implements MerlinAdaptation<ExampleEvent> {

    @Override
    public ActivityMapper getActivityMapper() {
        try {
            return ActivityMapperLoader.loadActivityMapper(ExampleAdaptation.class);
        } catch (ActivityMapperLoader.ActivityMapperLoadException e) {
            e.printStackTrace();
            return null;
        }
    }

    @Override
    public <T> Querier<T, ExampleEvent> makeQuerier(final SimulationTimeline<T, BananaEvent> database) {
        return new ExampleQuerier<>(database);
    }
}
```

## Events

As previously mentioned, Merlin adaptations define activity types which influence states during a simulation. Events are used to represent these influences. As there are different types of possible Events that can occur, we use the visitor pattern to define a uniform Event type that can be used in an adaptation. We begin by defining an Event class, such as the one shown below:

```java
public abstract class ExampleEvent {
    private ExampleEvent() {}

    public abstract <Result> Result visit(ExampleEventHandler<Result> visitor);

    public static ExampleEvent independent(final IndependentStateEvent event) {
        Objects.requireNonNull(event);
        return new ExampleEvent() {
            @Override
            public <Result> Result visit(final ExampleEventHandler<Result> visitor) {
                return visitor.independent(event);
            }
        };
    }

    public final Optional<IndependentStateEvent> asIndependent() {
        return this.visit(new DefaultExampleEventHandler<>() {
            @Override
            public Optional<IndependentStateEvent> unhandled() {
                return Optional.empty();
            }

            @Override
            public Optional<IndependentStateEvent> independent(IndependentStateEvent event) {
                return Optional.of(event);
            }
        });
    }
}
```

In short, the use of the visitor pattern here allows any event to be easily interpreted as the appropriate type. In this example, there is only one type of event, and in Aerie 0.4, since only independent states are present, this is all that is needed.

The careful observer may have noticed that there are two types referenced in the above example which have not yet been defined: `ExampleEventHandler` and `DefaultExampleEventHandler`. These types provide the second half of the visitor pattern, the actual visitor that interprets events. Both are shown below:

```java
public interface ExampleEventHandler<Result> {
    Result independent(IndependentStateEvent event);
}
```

```java
public interface DefaultExampleEventHandler<Result> extends ExampleEventHandler<Result> {
    Result unhandled();

    @Override
    default Result independent(IndependentStateEvent event) {
        return unhandled();
    }
}
```

The `ExampleEventHandler` interface is a barebones visitor definition, declaring a method for each type of Event that may be visited. `DefaultExampleEventHandler` extends `ExampleEventHandler` by adding an `unhandled()` method, and defining a default implementation of the `independent()` method that calls it. This allows `ExampleEventHandlers` to be created on the fly without having to define every method. This is especially useful when creating an event handler for a known subset of event types.

Together, the above class and interfaces define an adaptation's `Event`. In Aerie 0.4, these can be copied with little modification for a custom adaptation. 

## Labeling an Adaptation as a Service
Merlin uses a `ServiceLoader` to load adaptations. This means an adaptation JAR needs to specify to the ServiceLoader which class defines your adaptation. To do so, start off by adding a "resources" folder to your project. Inside of the resources folder, create a META-INF directory, and inside that put another directory named "services". If your resources folder is in `src/main`, then you should have `src/main/resources/META-INF/services`. The next step is to create a file in the services directory called `gov.nasa.jpl.ammos.mpsa.aerie.merlinsdk.MerlinAdaptation`. The contents of this file should be a single line that denotes the full canonical name for your adaptation class. An example for the ExampleAdaptation class shown above would look like this:

```
gov.nasa.jpl.example.ExampleAdaptation
```

## Building a Model
With your basic adaptation setup, you will be ready to begin defining your mission model. A mission model consists of three main pieces: [activities](https://github.jpl.nasa.gov/MPS/aerie/wiki/Activities), [states](https://github.jpl.nasa.gov/MPS/aerie/wiki/States-and-System-Models) and [constraints](https://github.jpl.nasa.gov/MPS/aerie/wiki/Constraints). In a typical adaptation, states are used to track available resources, and other system state. Activities define actions that the system can perform, which usually have effects on system state. Constraints serve a variety of purposes, including flagging undesirable (or unacceptable) conditions when they occur, and determining appropriate windows of opportunity for scheduling activities.

## Uploading an Adaptation
When your adaptation is ready to be uploaded, the first step is to package it into a JAR file. This can be done manually, or using your IDE's built-in tools, though it is necessary to include all dependencies in the JAR. Be sure to include the contents of the resources folder as well, as the META-INF directory should contain the services folder that tells Merlin about your adaptation class.

Once a JAR is acquired, it must be uploaded the Aerie through one of our interfaces (merlin-cli or the GUI). When uploading an adaptation, in addition to the JAR file you must supply a name, version, mission and owner. Currently, it is vital that the name and version match those declared in the `@Adaptation` annotation on the adaptation class. If this is not the case, the adaptation will fail to load into Merlin properly, and the upload request will be rejected.