Aerie adaptations need to produce an adaptation jar file to create plans with and to be used in a simulation. An Aerie adaptation has to point to the Aerie SDK jar file as a java library. Aerie SDK jar file is available in JPL [Artifactory](https://cae-artifactory.jpl.nasa.gov/) at this [location](https://cae-artifactory.jpl.nasa.gov/artifactory/webapp/#/artifacts/browse/tree/General/general-develop/gov/nasa/jpl/ammos/mpsa/aerie/aerie-develop.tar.gz) 

Note that you need to log in through the web interface of the Artifactory to reach the download link. Decompress the file to your desired location. Once decompressed, merlin-sdk.jar is available under merlin-sdk folder. 
Follow your Java IDEs instructions to point to this jar file as a java library source for your development project. 

Any adaptation has to provide an adaptation class that implements the MerlinAdaptation class interface that will achieve the following: 

1. Use `@Adaptation` annotation to declare adaptation name and version 
1. Provide activity mappers by implementing the `getActivityMapper()` method
1. Register states with Merlin by implementing the `newSimulationState()` method

Below is an example of an Adaptation class which uses a state model class to encapsulate state data (shown further below):


### Adaptation Class
```java 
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