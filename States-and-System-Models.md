## States
States are any numeric or enumerated value that are being tracked during the course of a simulation. Merlin states can be used to keep track of finite resources, various geometric attributes, ground and flight events, as well as spacecraft states that are altered by activities.

Merlin States are Java classes that extends the following base state interfaces:

-   A `State` Interface: an interface with a method to get the value of the state.
-   A `SettableState` Interface: an interface with methods to get and set the value of a state.
-   A `CumulativeState` Interface: an interface with methods to get, increment, and decrement the value of a state.

Conveience States which implement some of the above interfaces currently available in Merlin include:

**Basic State**: The `BasicState` type is a bare-bones state that provides set and get methods. The basic state only keeps track of one value object at a time: that provided by the of the most recent set() call, in actual java execution order, irrespective of actual simulation time of the calls.

more State types to come soon...

Adaptations can extend these interface methods according to mission specific needs. In the future Merlin will provide more state interfaces along with syntactic sugar type interfaces which will extend state categories to match users’ mental model. For instance, claimable state interface will extend the settable state interface.

## System Model


## Using External Models with Merlin