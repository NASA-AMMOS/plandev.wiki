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

## System Model


## Using External Models with Merlin