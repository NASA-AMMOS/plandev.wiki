## States
States are any numeric or enumerated value that are being tracked during the course of a simulation. Merlin states can be used to keep track of finite resources, various geometric attributes, ground and flight events, as well as spacecraft states that are altered by activities.

Merlin States are Java classes that extend the following base state interfaces:

-   `State`: interface with a method to get the value of the state.
-   `SettableState`: extends State interface with a method to set the value of a state.
-   `CumulativeState`: extends State interface with methods to increment and decrement the value of a state.

Some basic implementations of these interfaces currently available in Merlin include:

**Basic State**: The `BasicState` type is a bare-bones implementation of a `SettableState`. The basic state only keeps track of one value object at a time: that provided by the most recent set() call, in actual java execution order, regardless of the actual simulation time of the calls.

**Derived State**: The `DerivedState` is an abstract implementation of a `State` that maintains its history. As `DerivedState` is abstract, an implementing class must be written to use it (see `FunctionalState` for an example).

**Functional State**: The `FunctionalState` type is an implementation of a `DerivedState` whose value is determined by a supplier function. This function is passed in during creation of the state, and is called to determine the return value of a `get()` call.

Adaptations can extend these interface methods according to mission specific needs. In the future Merlin will provide more state interfaces along with syntactic sugar type interfaces which will extend state categories to match users’ mental models.

## Defining Simulation State
One of the responsibilities of a `MerlinAdaptation` is to define simulation state. This is the purpose of the `newSimulationState()` method every `MerlinAdaptation` must implement.

The `newSimulationState()` method returns an instance of the `SimulationState` class. This class contains two methods:

- `getStates()`: Provides a map containing all the states in your model.
- `applyInScope()`: Provides an interface to run activity models with necessary states available.

The `getStates()` method is relatively simple; it need only provide a map of all states, indexed by name, in your adaptation. The `applyInScope()` method, however, is less obvious. This method is called by the simulation engine when activity models are to be run. It is the responsibility of this method to provide the states to your activity models. To do so, Merlin provides a construct called a `DynamicCell`.

The purpose of a `DynamicCell` is to provide a set of states with their current values to activity models. Since this is the purpose of `applyInScope()` it is recommended to use a `DynamicCell`. This can be done by simply calling `setWithin` on a `DynamicCell`, passing in an object that provides the states needed by the running activity instance, as well as the running instance itself (the parameter to `applyInScope()`).

This may sound a little complicated, but to make things a little easier we have come up with a basic construct you may wish to use in your adaptation, shown below. The idea is to move state declarations into a separate Java class, here called `StateModel`. In this case, the `newSimulationState()` method of the adaptation class is just a proxy into the `StateModel`, so that Merlin can get the values it needs.

### `newSimulationState` method (from Adaptation class)
```java
@Override
public SimulationState newSimulationState(Instant instant) {
    return new SimulationState() {
        // Create the actual StateModel instance
        StateModel model = new StateModel(instant);

        @Override
        public void applyInScope(Runnable runnable) {
            // Put the state model in the static dynamic cell instance
            // The DynamicCell will actually run the runnable
            StateModel.modelRef.setWithin(model, runnable::run);
        }

        @Override
        public Map<String, State<?>> getStates() {
            // Delegate to the StateModel
            return model.getStateMap();
        }
    };
}
```

### `StateModel` Class
```java
public class StateModel {
    // Define constants
    private static final Double MAX_BATTERY_CAPACITY = 50000.0;

    // Declare each state this adaptation contains
    public final SettableState<Boolean> heaterPoweredOn = new HeaterPoweredOn();
    public final CumulativeState.Double batteryCapacity = new CumulativeState.Double("batteryCapacity", MAX_BATTERY_CAPACITY);

    // Take a start time to initialize states when creating an instance
    public StateModel(final Instant startTime) {
        this.heaterPoweredOn.initialize(startTime);
    }

    // Create a DynamicCell, and create an interface for activity models to get the states it contains
    public static final DynamicCell<StateModel> modelRef = DynamicCell.inheritableCell();

    // Provide an interface for activity models to get the value stored in a DynamicCell
    public static StateModel get() {
        return modelRef.get();
    }

    // Provide a map of the states, for use by newSimulationState()
    public Map<String, State<?>> getStateMap() {
        return Map.of(
                "heaterPoweredOn", heaterPoweredOn,
                "batteryCapacity", batteryCapacity
                );
    }
}
```

As you can see, the `newSimulationState()` method is made relatively simple by extracting the details into the `StateModel` class. The `StateModel` itself creates a static `DynamicCell` instance by calling `DynamicCell.inheritableCell`, which the `newSimulationState()` method can refer to directly. It is also important to note that the `DynamicCell` being created is provided the `StateModel` type itself for its type parameter. This means that calling `get()` on the DynamicCell will return an instance of the `StateModel` class itself. In fact, this value is set by the `applyInScope()` method in the `SimulationState`.

With this setup, an activity model can get the set of states available to it by simply calling `StateModel.get()`. For an example of a working adaptation that uses this setup, see [sample-adaptation](https://github.jpl.nasa.gov/MPS/aerie/tree/develop/sample-adaptation/src/main/java/gov/nasa/jpl/ammos/mpsa/aerie/sampleadaptation), in the Aerie repository.

## System Model


## Using External Models with Merlin