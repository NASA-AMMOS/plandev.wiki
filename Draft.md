Introduce Merlin simulation loop and diagram.

Event History
- Activities generate events into the event history
- Models inform some resource, and that resource can be monitored for some condition which generates an event.
- When a task runs, itsactions are recorded in a simulation log. Activities are simply tasks that are scheduled as part of the input plan.
- Tasks may act simultaneously, generating events at the same time. If such simultanaeity is not accounted for, there may arise situations in which two tasks generate simulatneaous, yet conflicting, events. An example of such a conflict could be that one tasks generates a 'set resource A to 2' event, while the other task generates a 'set resource A to 1' event. Resource A cannot both be 1 and 2 at the same time. 

- Concurrent actions should be recorded as such in the Merlin simulation log. 
	- Preserving concurrency allows Merlin to resolve concurrent actions deterministically.   
	- relieves a user from having to resolve such ordering before simulation.
	- Merlin won't 'happen' to run one activity before another (of simulataneous activities) due to some unseen ordering of the input etc.
- Merlin preserves the concurrency of actions within the system to provide a user with 
	- observability to users of the true concurrency of actions within a simulation
	- support a number of features (incremental simulation)

In building the motivating supports, upon which the event history bridge sits a brief outline of a model's needs follows. A model determines the behavior over time of a set of Mission resources. Models are driven by stimuli and the passage of simulation time. Without an external stimulus, a model will evolve autonomously. Stimuli are also called 'effects' in Merlin. Models needs to be provided with effects in a linear order. 

The fact that tasks should produce concurrent events and models require linear effects. This necessitates a mechanims which captures a concurrent **event history** that evaluates to a **series of effects**. 
The event history is a graph-based representation of actions over time.
- Previous systems solved this by providing tools to force a linerization of the simulation log. APGen for instance provided the immediately keyword for this effects. This keyword moves the burden of resolving concurrency to a pre-simulation step that the activitiy modeler must resolve often in a hunt and peck style where a simulation is run, it's output is checked for the desired behavior and then adjusted by moving the keyword around until the desired behaviour is observed. This requires the activitiy modeller to have a difficult to obtain/burdensome global understanding/reasoning of all activities and modeling active at that time in the plan.

The event history.
Events are recorded actions upon the system. Some common events include start, stop and pause for activities, Set for discrete variables, Add for cumulable variables. Events can be tailored to track actions of mission-specific insterest

**Event history picture** - adjust diagram so it doesn't imply that the graph is being added to as time moves from left to right. 
As simulation proceeds an event graph is built up and associated with each transactional time point. At the beginning of a time point events are emitted to the event graph at that point. When a transactional boundary is triggered 

A single action may stimulate each model in different ways.


We save the event history and can therefore do additional analysis on the event history. Such as associated effects that an activity produced how they have informed resources.
## New Section How to create custom Events tailored to track actions of mission-specific insterest