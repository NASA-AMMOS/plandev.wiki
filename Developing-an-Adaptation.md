An adaptation defines a set of activity types and states that make up a system model to be simulated by Merlin. To create an adaptation, the merlin-sdk must be included in your Java project. The merlin-sdk JAR file is available in [Artifactory](https://cae-artifactory.jpl.nasa.gov/) at this [location](https://cae-artifactory.jpl.nasa.gov/artifactory/webapp/#/artifacts/browse/tree/General/general-develop/gov/nasa/jpl/ammos/mpsa/aerie/aerie-develop.tar.gz).

Note that to access the download link for the merlin-sdk, you will need to log in to Artifactory. Once downloaded, decompress the file to your desired location. The merlin-sdk.jar file is available under the merlin-sdk folder. 
Include this JAR as a library in your Java project. Instructions how to include a library in a project for your Java IDE should be easy to find online.

## Adaptation class
Every adaptation must provide an adaptation class which satisfies the following:

1. Use `@Adaptation` annotation on the class, declaring adaptation name and version
1. Implement the `MerlinAdaptation` interface
1. Provide activity mappers by implementing the `getActivityMapper()` method
1. Register states with Merlin by implementing the `newSimulationState()` method

Below is an example of an Adaptation class which uses a state model class to encapsulate state data (shown further below):


### Adaptation Class
```java
package gov.nasa.jpl.example;

@Adaptation(name="example", version="0.1")
public class ExampleAdaptation implements MerlinAdaptation {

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
    public SimulationState newSimulationState(Instant instant) {
        return new SimulationState() {
            StateModel model = new StateModel(instant);

            @Override
            public void applyInScope(Runnable runnable) {
                StateModel.modelRef.setWithin(model, runnable::run);
            }

            @Override
            public Map<String, State<?>> getStates() {
                return model.getStateMap();
            }
        };
    }
}
```

### State Model Class
```java
public class StateModel {
    private static final Double MAX_BATTERY_CAPACITY = 50000.0;

    public final SettableState<Boolean> heaterPoweredOn = new HeaterPoweredOn();
    public final CumulativeState.Double batteryCapacity = new CumulativeState.Double("batteryCapacity", MAX_BATTERY_CAPACITY);

    public StateModel(final Instant startTime) {
        this.heaterPoweredOn.initialize(startTime);
    }

    public static final DynamicCell<StateModel> modelRef = DynamicCell.inheritableCell();
    public static StateModel get() {
        return modelRef.get();
    }

    public Map<String, State<?>> getStateMap() {
        return Map.of(
                "heaterPoweredOn", heaterPoweredOn,
                "batteryCapacity", batteryCapacity
                );
    }
}
```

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