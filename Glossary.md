## Aerie 

**Aerie deployment**: The term 'adaptation' sometimes means an integrated system using some third-party elements. We refer to a particular configuration of the Aerie system as an 'Aerie Deployment', in the context of a broader 'GDS' deployment.

**Mission model**: Aerie is trying to move away from the term 'adaptation'; see third paragraph below. However, this term still exists in some of our messaging. Aerie uses the term 'mission model' to denote the modeling code written in Java, packaged as a JAR, and consulted by the Merlin simulator. It is more specific to the purpose of the code, not overloaded with other extant meanings, and better coheres with the modeling domain.
 
The term 'adaptation' means too many things in too many contexts. Take for example the term 'mission planning adaptation'. It is unclear whether the speaker refers solely to the APGen .aaf files, or also includes any modeling integrations, or includes further the integrated software deployment which produces resource profiles and associated analyses. The term is also very JPL-centric; different terms are used in the wider domains of planning, modeling, and simulation.

## Simulation and Modeling

**Activity**: is a modeled unit of mission system behavior to be utilized for simulations during planning. Activities emit events which can have various effects on modeled resources, and these effects can be modulated through input parameters.

**API**: Application Programming Interface. 

**Argument**: a value given to a function or assigned to an Activity Parameter.

**AWS**: [Amazon Web Services](https://aws.amazon.com). Provides on-demand cloud computing platforms and API.

**Banananation**: the tongue-in-cheek name of a toy mission model used by Aerie to provide extremely simple examples of mission modelling capabilities. 

**CAM**: Common Access Manager. A [NASA AMMOS](https://ammos.nasa.gov/) utility which provides application layer access control capabilities, including single sign-on (SSO), federation, authorization management, authorization checking & enforcement, identity data retrieval, and associated logging

**Cell**: allows a mission model to express **time-dependent state** in a way that can be tracked and managed by the host system.

**[Hasura](https://hasura.io/)**: a GraphQL schema compiler and GraphQL API server. As a compiler, Hasura parses a PostgresDB schema and generates a GraphQL schema defining a data graph of Queries, Mutation, and Subscriptions. Aerie utilizes a Hasura component to expose select database tables as the Aerie GraphQL API.

**Parameter**: a named variable (and data type) in a function description or Activity definition, utilized within the function/Activity definition.

**Planner**: A person responsible for deciding how to concretely achieve a set of mission objectives over the course of a span of time, formalized as a plan, with the expectation that this plan will be executed by other mission elements, including (and especially) by a spacecraft's onboard system. The planner's concern is with achieving those objectives while balancing reward against risk. Planners iteratively perform scheduling and simulation in a feedback loop to refine their plans. Automated schedulers may themselves utilize simulation artifacts to inform their decisions.

**Profile**: the **time-dependent evolution** behavior of a resource. 

**Resource**:  expresses the **time-dependent evolution** of quantities of interest to the mission.

**State**: the value of a resource/variable at an instant in time. E.g. "The state of the radioMode resource is ON" 

**Task**: allows a mission model to describe **time-dependent processes** that affect mission state.

Resources Types

* Call
* Components
* Constraint
* Decomposition
* Delay
* Docker
* Dynamics
* Effect/Event
* GraphQL
* Guides-horz/vert

* JAR
* JUnit
* JVM
* Layers
* Model
* PostgreSQL
* Register
* Results
* Rows
* Rule
* Rule/Goal/Profile
* Schedule
* Simulation
* SPICE
* Timelines
* Type
* View
* Window
* Worker
 
  