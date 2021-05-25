Change Log



| **Revision** | **Submission Date** | **Affected Sections or   Pages** | **Change Summary**                 |
| ------------ | ------------------- | -------------------------------- | ---------------------------------- |
| Draft        | 19/8/2020           | All                              | Initial  issue of incomplete draft |



 

[TOC]



Table of Tables

[Table 1: Applicable JPL Rules Documents 1](#_Toc483906730)

[Table 2: Applicable MGSS Documents. 1](#_Toc483906731)

[Table 3: Allocated Requirements 2](#_Toc483906732)

[Table 4: Used Technologies 4](#_Toc483906733)





# 1         Introduction

## 1.1       Identification



| **Property**          | **Value** |
| --------------------- | --------- |
| Configuration ID (CI) |           |
| Element               |           |
| Program Set           |           |
| Version               |           |

## 1.2       Purpose 

This document details the current state of the design of the Aerie system. The document defines the components which make up the Aerie system and how these relate to the higher level architecture description document. Additionally, design rationale and the trade studies are described to provide guidance and support for design decisions. Where available the many Aerie component interface definitions and relevant published Software Interface Specification documents will be provided inline or referenced.

## 1.3       Overview 

AERIE is a new software system being developed by the MPSA element of Multi -mission Ground System and Services (MGSS), a subsystem of AMMOS (Advanced Multi -mission Operations System). AERIE will support activity planning, sequencing, and spacecraft analysis of mission operations. This document will be updated as further aspects of the design are completed.

## 1.4       Terminology and Notation 

**Container** – in this document the term container primarily refers to the Container level of architecture as defined in the C4 Model approach to describing software architecture. Other types of container, such as a Docker container, will be denoted or made clear by context.

**Mission model** - The term *adaptation* has become significantly overloaded at JPL. The word is used in many different contexts to convey or denote a range of different and often unrelated entities or concepts. Often, the ability of one to understand the entity or concept which term denotes, relies on one’s ability to understand the wider context in which it being used. This requires a burdensome amount of understanding of the domain before the term becomes specific and useful. Additionally, the boundary or extents of what the term denotes is unclear. Take for example the commonly termed mission planning adaptation. On first mention, it is not clear here if such usage indicates the specific APGen code written, or wider, the APGen code plus any modeling integrations, or wider still, the integrated system which performs a MP simulation. Finally, this term is very JPL centric and does not comport with other language in the domain of modeling, simulation, discrete event simulation etc. 

As a result Aerie has chosen to use the term mission model to denote the modeling code (and integrations e.g. FMU) written, defined in a .JAR, which run as a Merlin simulation. It's specific as to the purpose of the code written, unambiguous (not confused with other terms in use), and better comports to the domain of simulation and modeling in general.  

## 1.5       References

Table 1: Applicable JPL Rules Documents



| **Title**                          | **DocID** |
| ---------------------------------- | --------- |
| *JPL Software Development   Rules* | 57653     |

Table 2: Applicable MGSS Documents



| **Title**                                              | **Document Number** |
| ------------------------------------------------------ | ------------------- |
| AMMOS Technical Standards Profile                      | DOC-001101          |
| MGSS Implementation and Maintenance Task  Requirements | DOC-001455          |
| *Aerie Software Requirements  Document (Aerie SRD)*    | DOC-002388          |
| *Aerie Product Guide*                                  | DOC-002537          |
| *MGSS Implementation and Task  Requirements*           | DOC-001455          |

# 2         Allocated Requirements

Please refer to the Aerie Software Requirements Document referenced in Table 2.

# 3         Design Context


# 4         Design

## 4.1       System architecture

This section describes the Aerie system architecture, the guiding component-based design philosophy, and an overview of the key components.

The architectural diagramming approach taken in this document follows the C4 Model[[1\]](#_ftn1) for visualizing and discussing software architecture. This approach abstracts a software system into roughly four levels, Context, Containers, Components, and Code. A brief description of each level of abstraction is provided in Appendix A.

<img src="/Users/kenneall/Documents/aerie/figures/C4 Aerie Container Level/C4 Aerie Context Level.png" style="zoom:50%;" />

Figure 1 Aerie context 

- Update software design document to discus the fact that Aerie doesn't need micro services
  - Aerie's load needs aren't addressed by spinning up many instances of a service (horizontal scaling)
  - Discuss why this leads to a change in the design from Consul to ETCD
  - - a design: is appropriately extensible and key points for needed modularity

## 4.2       Container Level Component Overview

![](/Users/kenneall/Documents/aerie/figures/C4 Aerie Container Level/C4 Aerie Container Level.png)

Figure 2 Aerie composition at the container level

**Merlin Server**

Capabilities, plan management, manages the simulation and configuration of a mission model, manages simulation results, constraints management and resolution. 

**GraphQL Gateway API**

The GraphQL gateway parses requests and resolves those requests with application internal components. The gateway is implemented as the Apollo server.

**Aerie UI Web Server**

The server provides a user interface which supports the myriad management and analysis processes performed during mission planning and mission operations. The web application also provides a user interface for working directly with the Aerie GraphQL API. The server manages data regarding an individual user’s view layouts and selected user interface preferences. 

**Central Key-Value Store**

An Etcd server provides a centralized key-value store for service configuration. Each service is minimally configured with the Etcd server address, where a service may then retrieve an up-to-date configuration.

**Common Access Manager** 

Aerie delegates authentication and authorization capabilities to an MGSS Common Access Manager server. Customers deploy their and configure a CAM to provide authentication and authorization of mission personnel. 

**Common Logging Service**

Aerie system level logging can be routed to a customer preferred log collection component. A default Aerie deployment assumes that system wide logging will be reported to a customer deployed instance of the MGSS Common Logging Service (CLS). A CLS instance provides a set of analysis and dashboard tools to monitor an Aerie deployment.

**Automated Scheduler**

An automated scheduler operates external to the Aerie deployment and carries out computer aided mission activity scheduling by issuing queries and mutations against the Aerie GraphQL API. As a component external to the Aerie deployment, an automated scheduler can be developed by a customer in their preferred programming language and executed on infrastructure most suited to the computational needs of their scheduler’s algorithmic approach.

## 4.3	API Gateway

The Aerie GraphQL gateway presents a consistent application API boundary to Aerie users. The gateway enables the composition of multiple APIs (internal to the application) as a single API endpoint. The gateway component additionally provides a location in the system for the following needs:

- Manipulation of data
- Response Caching

### 4.3.1     Aerie Gateway Needs

**Evolve the internal APIs rapidly and the public APIs slowly**.

The development of the Aerie user interface and application internal components proceeds in parallel. As a result, the user interface’s data needs imposes constraints on the definition of the system’s public API. The evolving nature of the user interface’s development makes it difficult to carry out an API design effort, as would be the case for a REST API architectural style. Further, the structure of resources needed by the highly configurable interface components within the user interface, makes defining an efficient set of resource endpoints prohibitively difficult. Such endpoints would require continuous editing and updating as development progressed.

**Multiple clients and multiple different workflows for clients.**

There exists a category of use cases in which customers develop custom Aerie client applications. Such customization requires the flexibility to easily define new data projections as simple queries constructed by a client. As a result, Aerie benefits from an API gateway that supports high query flexibility from both the external client and internal services perspective.

**Ability to dynamically reduce/transform response payloads.**

Within the planning, scheduling and sequencing domain are a number of common list like data structures/concepts which are often quite large in size (number of elements). It is inefficient to impose upon any client seeking a particular view/aspect of the data structure to request and process the entire structure. For example, certain resources can’t be made “smaller” without compromising their intent. A Plan can be filtered but not sensibly partitioned. It is desirable that any client requesting such data structures be provided with an easily accessible means to query the data structure for the elements/projection of interest.

**Custom queries and batch fetching.**

The Aerie stores a number of significant mission data sources (E.g. activity plan, simulation results, and constraint violation results). Aerie must provide users flexible access to this data to support an arbitrary space of use cases for reporting, auditing and interfacing with third-party customers.

### 4.3.2     Trade Study

A trade study was conducted to evaluate available API gateway products. This trade study can be found in Appendix A. A down selection of the tools left both the Tyk API gateway product and Apollo GraphQL Server product. The primary difference between these two products are their approach to exposing data. The Tyk gateway exposes system queries as REpresentational State Transfer (REST) endpoints while the Apollo GraphQL server exposes a single GraphQL query endpoint. The REST and GraphQL architectural styles present different approaches and embody contrasting capabilities. Representational State Transfer is an architectural style for distributed hypermedia systems. GraphQL is a query language for an API, exposed as a typed schema defined by a data graph. Table 3 presents a set of desirable API properties and the manifestation of each property for REST and GraphQL driven APIs. 



Table 3 Comparison of REST and GraphQL capabilities

| System  Property                                    | REST    | GraphQL            |
| --------------------------------------------------- | ------- | ------------------ |
| Modifiability                                       | y       | runtime inspection |
| Scalability                                         | y       | n                  |
| Portability                                         | y       | y                  |
| Reliability                                         | y       | y                  |
| Simplicity                                          | y       | y                  |
| Visibility                                          | y       | y                  |
| Performance                                         | y       | n                  |
| Discovery  and Introspection                        | limited | y                  |
| Consistency                                         | n       | y                  |
| Ease of  Server Development                         | n       | y                  |
| Ease of  Client Development                         | n       | y                  |
| Over-fetching  protection without proper API design | n       | y                  |
| Active  Community                                   | n       | y                  |
| Tooling  Server                                     | y       | y                  |
| Tooling  Client                                     | n       | y                  |
| Tooling  API Management                             | limited | n                  |
| Maturity                                            | y       | n                  |
| Works  with any data representation                 | y       | n                  |
| Printed  Books                                      | y       | n                  |
| Enterprise  Ready                                   | y       | y                  |

 

The following is a discussion of the particular API qualities which provide for Aerie’s needs

**Discovery and Introspection**: The GraphQL data graph schema provides a contract-like mechanism where requests and replies are inherently typed and can be directly validated and resolved based on those types. This contract like nature completely describes all possible requests/responses where a typed service provider won’t compile until it fully implements its contract. A typed service consumer will be type-checked at compile time, which helps to catch problems before deployment. Finally, it is unreasonable to expect that a well-performant API can be developed for every conceivable use case. As a result the improved introspection at the per field level in GraphQL allows for targeted optimization of common or slow queries.

**Consistency**: The API schema is typed and therefore either correct or not. As a result, there is an inherent consistency between client and server because both must abide by the generated schema. 

**Ease of Server Development**: It is easier (development time, complexity) to develop and maintain data source resolvers as part of a GraphQL server. Well designed, true REST APIs take time and resources and are therefore more difficult to design and maintain. GraphQL relieves the project of that unnecessary burden.

**Ease of Client Development**: A client can develop against the exposed contract. A client can develop custom queries targeted to its own use cases to limit both over and under fetching. In many cases this may reduce latency and increase performance by limiting client side data manipulation/filtering.

**Flexibility of API Design**: User and mission needs are constantly evolving. GraphQL decouples the API allowing the Aerie team to make adjustments to the API according to evolving customer needs. Additionally, the increased granularity and visibility when auditing the frequency and combinations with which certain fields are queried, allows for clearly validated deprecation, removal, and changes of fields available in the API schema.

By adopting GraphQL we knowingly forgo certain capabilities/constraints of a REST API. Three cases have been identified as possible risks and sufficient mitigation options are identified.

**Tooling API Management**: GraphQL is a newer technological approach to APIs (2012).

**Mitigation**: Aerie has chosen to use Apollo Server and Apollo Client, a major open source contributor to the GraphQL community.

**Caching**: REST over HTTP benefits from existing HTTP server caching and browsers client caching mechanisms.

**Mitigation**: Both the Apollo and Relay Clients libraries have caching mechanisms built in. Apollo server caching must be handled with annotations/directives on the graph definition.

**Client-API Loose Coupling**: Each new client application must make affordance at development time and hardcode custom queries and mutations as made possible by the Aerie GraphQL schema.

**Mitigation**: None. In the Aerie context this is not considered a benefit.

## 4.4	Merlin Server

The Merlin server supports the following capability areas

- Mission model management
- Plan management 
- Simulation execution and results management
- Constraints management and evaluation

There are two driving user stories which help define the core business logic of the Merlin server. The two user stories are,

1. A user wants to create and edit an activity plan.
2. A user wants to view the mission resource profiles of a simulated activity plan.

By providing for these two user stories the Merlin server is able to support many other more complex user stories. 

The Merlin server component diagram is show in Figure 2.  There exist strong data coupling between the data contained in a  Plan and the data defined in a mission model. To reduce the potential for significant data model duplication and intra container communication the server is designed as a single entity. 

The Merlin server is implemented as a Javalin application. Javalin is a lightweight web framework implemented as a layer atop Jetty. The underlying Jetty server is fully configurable, providing SSL and HTTP2 capabilities. Javalin was chosen because it focuses only on providing a web application framework, it's simple to integrated, and demonstrates satisfactory performance (performance of raw Jetty code). Compared to the myriad other web application frameworks, Javalin is extremely simple in its implementation and use. The Aerie project has chosen not to use frameworks such as Spring, due to their steep learning curves, lack of focused capabilities, and burdensome dependencies and size. 

The App component defines the configuration of the Javalin server and resolves calls to the Merlin server HTTP API to response handlers provided in the Plan Logic and Mission Model Logic components. The Plan Logic component encapsulates the business logic for managing and manipulating activity plans. The Mission Model Logic component manages mission models, simulation of those models, and the queries regarding results (resource profiles and constraints). The Mission Model Facade defines a set of queries that can be made of a mission model. These queries pertain to both, data defined by the mission model (activity types and resources), and data generated by simulating the mission model (resource profiles and constraint windows). The facade orchestrates the loading of a mission model, and makes transparent to the Mission Model Logic, the execution of a simulation by the Simulation Driver.

Both the Plan Logic and Mission Model Logic components read from and write to a single PostgreSQL database instance. The database maintains separate tables for each of the components. The Mission Model Logic stores the JAR files defining mission models in a file system.   

![Merlin Server Component Level](/Users/kenneall/Documents/aerie/figures/C4 Aerie Container Level/Merlin Server Component Level.png) 

Figure 2 The component diagram for the Merlin server

## 4.4	Datastores

***This section is a work-in-progress as design and validation of migration from MongoDB to PostgreSQL is in progress  (as of 21/5/21)***

Aerie's datastores include both relational databases and the file system. A large majority of Aerie's data is considered to be structured data with a small amount of semi/un-structured data. The semi-structured is often in JSON form. A relational database is the appropriate choice when dealing with structured data. Aerie also uses the filesystem to store mission model .JAR files uploaded to Aerie. 

### 4.4.3 Merlin Database


**Backups and Migration**

- What data is backed up
  - Mission model JARs are not. It is expected that the code base which is compiled to the JAR is un configuration management and that a JAR can be reproduced at any time by the user.
  - Plans, constraints, simulation resource profiles - all data in the Merlin PostgreSQL database should be backed up in case of system failure and migration between Aerie versions. 

### 4.4.4 User Interface Config Database

The user config data is not accessed through the graphql gateway so as not to mix the data domains of Merlin with unrelated data domains. A consistent access interface may be provided by stitching/federating graphql schemas, while still keeping them as separately defined schemas.

## 4.5	Graphical User Interface


## 4.5	Logging



## 4.7      Deployment

Aerie deployment is designed to accommodate two user groups; the individual installation on a local machine and the installation on hosted infrastructure. 

Each container is deployed as a Docker container with the deployment orchestrated by the Docker Compose utility. The Docker Compose utility creates up a single Docker [network](https://docs.docker.com/engine/reference/commandline/network_create/) which enables dependent Docker containers to exchange messages with each other. Each Docker container joins the network and is both reachable by other containers on that network, and discoverable by them at a hostname identical to the container name. Aerie service containers have their IP and port numbers statically assigned within the Docker Compose YAML configuration file. 

### 4.7.1	Container Configuration Management

A key-value store is the provider of system configuration values to the various Aerie containers. Such configuration values may include server port numbers, access manager service URLs, etc. A central key-value store provides a single entity to manage and facilitate administration of the multitude of service parameter values. Aerie integrates an Etcd [[2]](#_ftn2) server to perform this role. Etcd is a strongly consistent, distributed key-value store. Services read and write values using standard HTTP.

Each container that requires particular configuration values can be configured via one of two mechanisms. The first is that the container can be provided with the required key-value configuration at launch, often in the form of a JSON formatted file. The second mechanism is that containers are provided with the location of the central key-value store, from which the container requests the relevant configuration values.

This design allows Aerie to evolve to an architecture where services are distributed across infrastructure locations. Furthermore, the Etcd server can simply be replaced with a technology that provides the additional service mesh network management capabilities (such as Consul[[3]](#_ftn3)) required when horizontally scaling services while running.

## 4.9	Authentication and Authorization

Aerie provides authentication and authorization capabilities via the Common Access Manager. Currently, authentication requests from the Aerie UI are proxied through the aerie-ui-server. It is prudent that Aerie not handle (proxy/store) any credential information, for any duration of time. As a result, Aerie authentication will soon be amended so requests for an authentication token are made directly to a CAM server instance with the Cross-Origin Resource Sharing (CORS) capability enabled. 

Authorization is provided by configuring CAM policies. The Aerie GraphQL API Server manages authorization of API access and  limits access based on user roles per API field granularity.

## 4.10	Merlin Mission Modeling 

The Aerie approach to simulation aims to support both activity plan simulation (APGen) and sequence simulation (SeqGen). To do this the Aerie simulation architecture must build upon a general description of the effects posted by either activity modelling effects or sequences.

**Merlin** is a mission modeling environment and hybrid system simulator based on the Java programming language.

Because mission models are expressed in Java, rather than a custom DSL, Merlin has little to no ability to see the actual Java code comprising a mission model. Merlin must instead make inferences about the mission model based on its observable behavior.

Predecessors of Merlin, such as APGen and SEQGen, provided a domain-specific language for mission modeling, allowing them to obtain deep, fine-grained information about the composition of a mission model before performing any simulation. In some ways, this provides enhanced ergonomics, as a mission modeler can focus on expressing their model directly in the modeling language, without being concerned with the needs of the system that will be interpreting that model. The language itself captures all interesting aspects of the model.

Unlike the DSLs of APGen and SEQGen, Java is a general-purpose language with no explicit provisions for mission modeling. To serve mission modeling, these facilities must instead be built *on top* of Java, forming a bridge between the mission model and the simulation system. A mission model must explicitly use this bridge to expose modeling knowledge to the system interpreting their model. It is this *modeling interface*, not the *authoring language*, that must express all interesting aspects of the model.

> **Aside:** A language can be, and often is, construed as an interface in its own right. However, these "linguistic interfaces" are often so rich and complex that a difference in degree becomes a difference in kind. Most mainstream statically-typed languages, including Java, cannot faithfully embed linguistic interfaces in their type systems; any attempt quickly blows through the degree of expressivity provided by the type system.
>
> Languages like Haskell and Scala provide more expressive type systems, and dependently-typed languages like Idris are more expressive still. These programming languages allow a more faithful embedding of linguistic interfaces, so they are often used to support eDSLs (embedded domain-specific languages) in research and industry.

The dichotomy between the modeling interface and the authoring language bounds the design of the Merlin modeling experience between two extremes.

- At one extreme, the modeling interface dominates the experience of modeling, to the point that almost any authoring language could have been used as long as the interface could be embedded into it. This design is characterized by the intrusive presence of elements of the interface throughout the mission model, and is not much different from hand-writing the abstract syntax tree of a program in some domain-specific language.
- At the other extreme, the authoring language dominates the experience of modeling, and the interface avoids repeating capabilities that are already possessed by the authoring language. The interface is purely relegated to the role of "bridge", binding the relevant native entities to the intended domain concepts.

Merlin briefly explored the first extreme at its inception, with pervasive use of the Builder pattern to describe elements of the model. It quickly became apparent that this avoided most of the benefits of Java: common development tools like autocompletion could not be used to guide mission modelers, and the modeling experience was very unlike Java development in general. The early development of Merlin was characterized by a gradual shift away from this end of the design space.

Merlin has chosen to pursue the second extreme on principle, utilizing the authoring language to its greatest extent while augmenting it with domain-specific semantics where necessary. Among other reasons, Java was originally chosen as a modeling language because it would serve as a "transferable skill" for those both entering and exiting the "mission modeler" role. As a general-purpose language, Java provides a solid baseline for building a modular, maintainable system of any variety. High-performance Java runtimes already exist, and the oft-forgotten debugging experience is present out of the box. Merlin intends that mission modeling "taste" like development in Java more broadly, with the mission model "flavors" carefully integrated into that experience.

### 4.10.1    So what is the interface?

The Merlin interface must be minimal, to allow the authoring language to take center stage, while complete, to allow modeling knowledge to be transferred out of the mission model. A minimal interface can always be built upon in the authoring language to provide more natural ergonomics. To that end, there are three primary landmarks in the Merlin mission modeling interface.

- **Cells** allow a mission model to express **time-dependent state** in a way that can be tracked and managed by the host system.
- **Resources** allow a mission model to express the **time-dependent evolution** of quantities of interest to the mission.
- **Tasks** allow a mission model to describe **time-dependent processes** that affect mission state.

As a common theme, the interface augments Java with *time-dependence*, allowing the flow of simulation time to be decoupled from (and queried independently of) the flow of real time. As a rule, we are not interested only in the state a model finds itself in at the end of a period of time, but rather the succession of all states it transitions through over time.

### 4.10.2    Cells

In Java, every object begins in some state (upon construction); can be transitioned into another state by sending messages to it (via methods); and can be interrogated for information based on its current state (also methods). Even primitives in Java fit this mold: the value (state) of a primitive field may be replaced or retrieved wholesale. (Structures that behave like a primitive field are sometimes called "atomic registers".)

However, normal Java objects are not aware of the distinction between simulation time and real time. It is not possible to ask an arbitrary object about a state it previously inhabited, and it is even less possible to put an object into two states simultaneously, as occurs when simulation time splits and rejoins for concurrently-executing tasks.

**Cells** are a time-dependent generalization of mutable objects in Java supporting concurrent use across simultaneously-acting tasks, and retaining historical knowledge about its state at any simulation time. **All mutable state accessible during simulation must be manipulated through a containing cell.**

Like an object, a cell possesses an internal state and a set of operations to transition between states. These operations are called "effects", and are logged alongside the cell. The state of a cell at any simulation time is solely determined by its initial state and the effects upon it prior to that time.

Unlike an object, a cell possesses a simulation-aware semantics for combining sequential and concurrent effects and for explicitly transitioning the cell between states. **The state of a cell must not be affected except by applying effects to its containing cell.**

Through cells, a mission model may manage mutable state much as though it were a Java object, with behavior appropriate to the order of operations in simulation time, rather than the less predictable order of operations in real time. The concurrent semantics of Merlin simulation is confined to the internal behavior of cells, allowing for tight control of custom semantics while isolating the rest of the mission model from these concerns.

Through cells, the Merlin simulation system may observe when and which elements of simulation state are queried or affected as the simulation proceeds. This constitutes *the single most powerful tool* at Merlin's disposal to obtain insight into a mission model, as it allows Merlin to collect two different sets of knowledge over the course of simulation:

- A **simulation timeline** captures all effects on all cells in the order they     occur, even accounting for concurrent effects between two simultaneous     tasks. This structure completely captures the sense of the term     "simulation time": the state of the mission model at any time of     interest is fully determined by an index into this structure.
- A **dependency graph** captures all causal dependencies between cells, tasks, and     resources. This allows the runtime system to optimize system execution in     multiple ways, and it may also enable mission planners to, for instance,     better understand how an earlier activity influences a later one.

A mission model may create a cell by providing an initial state and an effect semantics through the Merlin interface. It receives a handle to the cell in the shape of a Java object, and may then use it idiomatically like any other Java object.

### 4.10.3    Tasks

In Java, an object transitions between states when a method is invoked on it. The methods of one object may recursively invoke the methods of other objects, causing an entire graph of objects to transition between states.

Methods in Java are not normally explicitly aware of the passage of time. They may ask the host system what time it is, but the amount of time that passes is not a functional element of the system -- rather, it is an incidental effect of the hardware and other software executing on the same host. Moreover, multiple methods in Java cannot proceed concurrently. At most one method is ever in progress, and it must complete before its caller -- and *only* its caller -- may proceed.

**Tasks** are a time-dependent generalization of methods in Java. A task may transition the model between states by performing effects upon its cells. A task may spawn other tasks, then proceed concurrently with its children -- concurrent effects are resolved by the cells to which they are posed. Tasks may explicitly await the passage of simulation time before continuing, or may await the completion of another task or the transition of the model into a particular state.

Like methods, tasks possess their own internal state, representing the work left to be completed by the task. Progress through a Java method is implicitly managed by the Java runtime (via the call stack); in order to use methods as a foundation for tasks, we must supplement this implicit state rather than replacing it.

The Merlin interface treats tasks in terms of *steps*. Every time a task is stepped forward, it updates its internal state, performs some effects, spawns some children, and then reports a *status* describing when to step the task again. The task's internal state is managed entirely on one side of the interface, and so does not need to be transmitted. In other words, a task is fundamentally treated as an opaque state machine.

However, *specifying* tasks as state machines requires interleaving modeling logic with tedious bookkeeping. This avoids many of the benefits of Java methods, and it isn't possible to pause a task while invoking other methods unless they are specified in the same way. To that end, we provide task specification platforms that centralize the tedious bookkeeping to a single context object against which task may invoke methods to spawn, delay, and perform effects. A task can be specified as a regular Java method that happens to have access to this context.

Note that these specification platforms are not part of the modeling interface itself; they merely adapt the state machine-oriented interface to the ergonomic expectations of users.

### 4.10.4	Directives

Mission models are used by interacting with them in some way, and observing the resulting impact on the model state over time. While tasks specify how the model state itself is changed, **directives** specify the external stimuli which may be posed against a model.

The concept of directives has a different name depending on how the model is being used. When used in an activity planning workflow, directives represent the **activities** performed by the mission system. When used in a sequencing workflow, directives represent the **sequences** and **commands** dispatched by the ground station. In all cases, they cause the mission system to respond in some way -- in other words, to spawn a task.

The Merlin interface allows a mission model to register the directives it supports, along with a task to be spawned when a directive is received. Directives also specify a set of **parameters**, allowing the behavior of a directive to be modulated. The arguments for a specific directive are provided directly to the task it spawns.

As with most concepts in Java, method arguments are themselves named objects of some type. However, the arguments to a directive are specified by a mission planner, typically via a UI rather than Java source code. Thus, directive arguments must be serializable and deserializable to a model-agnostic form that can be presented ergonomically to a planner. The modeling interface provides all arguments in this form, and does not hard-code support for arbitrary Java types.

Working with this constrained data type poses a burden on mission modelers, who would need to interleave processing of these argument representations with their modeling logic. Moreover, planners would generally like to know ahead of time whether the arguments they've provided are valid for a given directive, rather than waiting until simulation time to observe a failure. To that end, mission modelers may separately provide -- and reuse existing definitions of -- dedicated value mappers, converting between values of the general-purpose interchange type and values of the desired modeling type.

Finally, when executing in the context of a directive, the mission model may spawn *other directive*s. These directives are executed just like any other spawned task, but they can also be reported to the modeler as a product of simulation. This process, called **decomposition**, allows planners to better understand how a single directive breaks down into distinct behaviors, and the overall decomposition hierarchy is a primary input into the sequence generation workflow, which realizes an activity plan in a form suitable for execution by a physical system.

### 4.10.5	Resources

In Java, the state of an object is "encapsulated", meaning it cannot be observed directly from the outside. Instead, the object exposes methods that return different information depending on its current state. Moreover, an object may itself reference other objects, so the state of an object may depend on the state of many others. A method may depend upon these references by recursively invoking other methods.

In Merlin, a modeled system transitions between states by reacting to discrete stimuli at instantaneous times. However, even a system in a fixed state can continuously affect its environment: a rocket that imparts a constant force over time will see its position and velocity change over time. Thus, we need the ability to ask about the behavior of the system not just *at* discrete times, but *over* continuous regions of time.

A **resource** is a time-dependent generalization of getter methods in Java. Resources provide information describing the steady-state behavior of some quantity over time, starting at the time at which it is queried and continuing indefinitely. This information is called a **dynamics**, as it describes the autonomous dynamical behavior of the resource.

Merlin currently supports two kinds of resource: discrete and real resources. The behavior of a discrete resource is given by a single fixed value: a discrete resource does not change autonomously. The behavior of a real resource is given by an initial value and slope, i.e. a line: a real resource accrues over time. (We hope to support general polynomial resources in the future.)

Although a resource dynamics describes an autonomous behavior, that behavior may change when the mission system transitions between states. Merlin simply re-queries any resources affected by the state transition to obtain their new autonomous dynamics.

The process of simulation begins by queuing up Activities defined in the Plan. Activities are processed in order by calling their modelEffects() method. Events are emitted by the processing of the Activities and the simulation engine builds up a history of the events emitted during the processing of activities. As a result a “simulation” in Aerie is most accurately described as the generation of Events given a set of input Activities.

The Event graph is an intermediate form which provides the starting point from which a great number of features and functionality will be supported. This allows for a more expressive representations to be built upon the event graph, for each particular use case (activity simulation, sequence simulation, command decomposition)



## 4.11 Constraints

When analyzing a simulation's results, it is useful to detect time windows where certain conditions are met. An Aerie constraint is a condition based on the simulated activities and resources profiles which must hold true for some period of time. If a constraint  does not hold true at any point within the specified time period of interest, the constraint is a violation. 

A Constraint is defined as an expression (expression of expressions) which operate on resource profiles and activity instances. Allowed expressions are defined by the Aerie contraint grammar. Currently, the grammar is directly represented as specific types of nodes which are used to construct an Abstract Syntax Tree (AST) of the contraint expression.

In the Aerie constraint AST, the internal nodes represent the contraint expression operators, while the leaf nodes represent the operands. For example, operator nodes enable expressions such as 'or', 'and', 'less than', 'greater than', while the operands are simulated resource profiles and activity instances.

The AST is encoded as a JSON structure where each node in the AST has at minimum a `type` field specifying the expression's type (operator or operand). Complex constraint definition are built up by composing additional nodes. For example, one may wish to describe a constraint that a the value of a battery temperature resource, does not exceed a threshold of 340. This constraint is defined by defining a `LessThanOrEqual` operator node with operand nodes `RealResource` and `RealValue`, corresponding to the  BatteryTemperature resource and real number value 340, respectively.

```json
{
  "type": "LessThanOrEqual",
  "left": {
    "type": "RealResource",
    "name": "BatteryTemperature"
  },
  "right": {
    "type": "RealValue",
    "value": 340
  }
}
```

Activity constraints are special in that the activity types involved must be declared at the start of the definition using the `ForEachActivity` node. This node requires three arguments: the activity type, an alias,  and a constraint expression. The activity type should be the type of the activity being constrained, and the expression should be either another `ForEachActivity` or an expression that yields violation  windows. The alias, however, is a string that is used to represent an  instance of the activity type while defining the rest of the constraint  expression. When evaluating constraints, this alias is replaced with  each instance of the activity type and evaluated. 

AST, parsing, extensible nodes, extensible by mission to the provided constraints library

Future work will focus on extending the user interface to constraints with a constraints language and graphical constraints language. 

### 4.11.1	Defining Constraints

Constraints can be defined via JSON using GraphQL in the Aerie UI. To define a constraint, a json object must be constructed matching the format of the various nodes defined (see our [comprehensive list of constraint definition nodes](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Constraints#constraint-definition-nodes)). Each node has a set of required fields, and a return type. For example, the `Transition` node requires a discrete resource, an "old" state and a "new" state,  and returns a set of windows where that resource transitions from the  "old" state to the "new" state.

**Constraint Example 2**

Now we examine a more complex constraint. Let's imagine a solar panel that rotates the panels to a certain angle. Suppose the panels can  rotate as fast as 5 degrees per second, but are not allowed to go more  than 3 degrees per second unless the spacecraft is operating in IDLE  mode. For this we will use a real resource, PanelAngle, and a discrete  resource, OpMode.

Note that this breaks down to two conditions, either of which must be true the entire simulation. This constraint should be satisfied as as  either:

1. The OpMode is "IDLE"
2. The rate of the PanelAngle is no more than 3 degrees per second

```json
{
  "type": "Or",
  "expressions": [
    {
      "type": "EqualTo",
      "left": {
        "type": "DiscreteResource",
        "name": "OpMode"
      },
      "right": {
        "type": "DiscreteValue",
        "value": "IDLE"
      }
    },
    {
      "type": "LessThan",
      "left": {
        "type": "Rate",
        "profile": {
          "type": "RealResource",
          "name": "PanelAngle"
        }
      },
      "right": {
        "type": "RealValue",
        "value": 3
      }
    }
  ]
}
```

**Constraint Example 3**

The first example of an activity constraint we present says that  whenever an instance of ActivityTypeA occurs, the value of ResourceX  must be less than 10.0. Notice the top level expression inside the `ForEachActivity` is an `Or` with the first expression meaning "not during an instance of activity  A". This crucial step is what says that when the instance is not active, the reset of the constraint doesn't apply. If this part were left out,  the constraint would say that ResourceX must be less than 10.0  throughout the entire simulation.

```json
{
  "type": "ForEachActivity",
  "activityType": "ActivityTypeA",
  "alias": "actA",
  "expression": {
    "type": "Or",
    "expressions": [
      {
        "type": "Not",
        "expression": {
          "type": "During",
          "alias": "actA"
        }
      },
      {
        "type": "LessThan",
        "left": {
          "type": "RealResource",
          "name": "ResourceX"
        },
        "right": {
          "type": "RealValue",
          "value": 10.0
        }
      }
    ]
  }
}
```



**Violation Examples**

Constraint violations contain two sets of information describing  where constraints are violated. First, a list of associated activity  instance IDs representing the activity instances in violation (this will be an empty list for constraints that don't involve activities).  Second, the list of violation windows themselves tells when during the  simulation violations occur.

Constraint violations are reported per activity instance, so it is  entirely possible for multiple violations to be produced by a single  constraint. This unambiguous representation clearly indicates activity  instances that violate a constraint despite the constraint being defined at the type-level.

Below are several examples of constraint violations:

A single activity instance with ID "2" is in violation from time 5 to 7:

```
{
  "activityInstanceIds": [ "2" ],
  "windows": [ [5, 7] ]
}
```

A constraint is violated from 2 to 4 and also from 5 to 8. No activities are involved in this violation.

```
{
  "activityInstanceIds": [],
  "windows": [ [2, 4], [5, 8] ]
}
```

### 4.11.2 Abstract Syntax Tree Nodes

Below we list all constraint definition nodes currently implemented  in Aerie along with their required fields and return type. When defining a constraint, use names exactly as they appear here:

#### Activity Related Nodes

Activity constraint related nodes make use of an `alias`  field to represent individual activity instances. At constraint  evaluation time, this alias is replaced with each instance of an  activity type one at a time to determine which instances violate the  provided constraint on an individual basis.

`ForEachActivity`

- **Return Type:** List of lists of violation windows
- **Return Value:** One list of violation windows for each activity instance in violation of a constraint
- Required Fields:
  - `activityType`: String representation of the activity type of interest
  - `alias`: String to represent instances of the provided activity type in the provided expression
  - `expression`: Either `ForEachActivity` node or any node that returns a set of windows



`During`

- **Return Type:** Set of windows
- **Return Value:** The window from start to end of an activity instance
- Required Fields:
  - `alias`: String representing an activity instance as defined in a `ForEachActivity` node



`StartOf`

- **Return Type:** Set of windows
- **Return Value:** The start time of an activity instance
- Required Fields:
  - `alias`: String representing an activity instance as defined in a `ForEachActivity` node



`EndOf`

- **Return Type:** Set of windows
- **Return Value:** The end time of an activity instance
- Required Fields:
  - `alias`: String representing an activity instance as defined in a `ForEachActivity` node



`DiscreteParameter`

- **Return Type:** `DiscreteProfile`
- **Return Value:** Discrete profile of the specified parameter's value over the simulation bounds
- Required Fields:
  - `alias`: String representing an activity instance as defined in a `ForEachActivity` node
  - `name`: String name of activity parameter to get the value of



`RealParameter`

- **Return Type:** `LinearProfile`
- **Return Value:** Linear profile of the specified parameter's value over the simulation bounds
- Required Fields:
  - `alias`: String representing an activity instance as defined in a `ForEachActivity` node
  - `name`: String name of a real-valued activity parameter to get the value of



#### Resource Profile Nodes

Resource constraint related nodes are generally used to define  constraints on resources, though there are cases when they can be used  in other ways i.e. constraining an activity parameter be less than some  value.

`RealResource`

- **Return Type:** Linear profile
- **Return Value:** The profile of a real resource, or linear profile sourced from a real-valued discrete profile
- Required Fields:
  - `name`: String name of the resource to get the profile of



`RealValue`

- **Return Type:** Linear profile
- **Return Value:** A profile across the simulation bounds with constant value as provided
- Required Fields:
  - `value`: Real number to build a profile from



`Plus`

- **Return Type:** Linear profile
- **Return Value:** The sum of two linear profiles
- Required Fields:
  - `left`: An expression that yields a linear profile
  - `right`: An expression that yields a linear profile



`Times`

- **Return Type:** Linear profile
- **Return Value:** The profile achieved by multiplying a given profile by a real number
- Required Fields:
  - `profile`: An expression that yields a linear profile
  - `multiplier`: Real number to multiply the profile by



`Rate`

- **Return Type:** Linear profile
- **Return Value:** Linear profile representing the rate of change of another linear profile
- Required Fields:
  - `profile`: An expression that yields a linear profile



`DiscreteResource`

- **Return Type:** Discrete profile
- **Return Value:** The profile of a  resource
- Required Fields:
  - `name`: String name of the resource to get the profile of



`DiscreteValue`

- **Return Type:** Discrete profile
- **Return Value:** A profile across the simulation bounds with constant value as provided
- Required Fields:
  - `value`: Any value that can be [serialized](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Activity-Mappers#what-is-a-serializedvalue)



#### Window Supplier Nodes

`Transition`

- **Return Type:** Set of windows
- **Return Value:** Set of points where a discrete profile exhibits transition from one state to another
- Required Fields:
  - `profile`: Any expression that yields a discrete profile
  - `from`: A [serializable](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Activity-Mappers#what-is-a-serializedvalue) value representing the state the profile must transition from
  - `to`: A [serializable](https://github.jpl.nasa.gov/Aerie/aerie/wiki/Activity-Mappers#what-is-a-serializedvalue) value representing the state the profile must transition from



`Changed`

- **Return Type:** Set of windows
- **Return Value:** All windows where a given profile is not constant
- Required Fields:
  - `expression`: Any expression yielding a profile



`Equal`

- **Return Type:** Set of windows
- **Return Value:** Windows where a one profile is equal to another
- Required Fields:
  - `left`: Expression yielding a profile to be equal to another
  - `right`: Expression yielding a profile to compare `left` against (must be same type of profile)



`NotEqual`

- **Return Type:** Set of windows
- **Return Value:** Windows where a one profile is not equal to another
- Required Fields:
  - `left`: Expression yielding a profile to be not equal to another
  - `right`: Expression yielding a profile to compare `left` against (must be same type of profile)



`LessThan`

- **Return Type:** Set of windows
- **Return Value:** Windows where a linear profile is less than another linear profile
- Required Fields:
  - `left`: Expression yielding a linear profile to be less than another
  - `right`: Expression yielding a Linear profile to compare `left` against



`GreaterThan`

- **Return Type:** Set of windows
- **Return Value:** Windows where a linear profile is greater than another linear profile
- Required Fields:
  - `left`: Expression yielding a linear profile to be greater than to another
  - `right`: Expression yielding a linear profile to compare `left` against



`LessThanOrEqual`

- **Return Type:** Set of windows
- **Return Value:** Windows where a linear profile is less than or equal to another linear profile
- Required Fields:
  - `left`: Expression yielding a linear profile to be less than or equal to another
  - `right`: Expression yielding a linear profile to compare `left` against



`GreaterThanOrEqual`

- **Return Type:** Set of windows
- **Return Value:** Windows where a linear profile is greater than or equal to another linear profile
- Required Fields:
  - `left`: Expression yielding a linear profile to be greater than or equal to another
  - `right`: Expression yielding a linear profile to compare `left` against



`And`

- **Return Type:** Set of windows
- **Return Value:** Intersection of windows from all provided expressions
- Required Fields:
  - `expressions`: List of expressions that yield sets of windows



`Or`

- **Return Type:** Set of windows
- **Return Value:** Union of windows from all provided expressions
- Required Fields:
  - `expressions`: List of expressions that yield sets of windows



`Not`

- **Return Type:** Set of windows
- **Return Value:** The subtraction of windows from an expression from simulation bounds
- Required Fields:
  - `expression`: Expression yielding sets of windows



`IfThen`

- **Return Type:** Set of windows
- **Return Value:** The `Not` of the condition `Or`'d with the expression
- Required Fields:
  - `condition`: Expression yielding a set of windows
  - `expression`: Expression yielding a set of windows



## 4.12	Scheduling 

***This section is a work-in-progress as scheduling design and development is nascent (as of 21/5/21)***

Just as a human operator places and edits activities in a mission plan, so too can an algorithmic agent can make automated decisions about activity plan editing. An automated scheduling agent enables missions to make a large volume of plan mutations and perform the complex evaluations as to how well such mutations achieve a mission's goals.

In Aerie the scheduling agent "Automated Scheduler" exists as a separate entity and makes queries and mutation against the Aerie API.  As shown in the Figure below, an Aerie developed and maintained automated scheduler is a part of the standard Aerie deployment. The Aerie Automated Scheduler makes queries of simulation results, constraint evaluations, and makes plan mutations via the Aerie API. This loose coupling is the same as any third party entity which may query the Aerie API gateway. As a result, a mission can choose to forgoe the Aerie Automated Scheduler and implement their own scheduler and scheduling algorithm, which makes use of the same Aerie API.

Previous activity planning and simulation systems chose to embed scheduling logic within the mission model code base. Such tight coupling of scheduling logic with the mission model code introduced particularly burdensome resctrictions. The loose coupling of the Aerie design alleviates these burdens and is characterized by the following aspects.  

**Expressivity** - restrictions on expressivity (using other programming paradigms to develop scheduling algorithms and evaluate scheudling rules), 

What does Aerie's approach achieve

**Extensibility** - extensibility (definition of new constraint concepts without having to modify any part of Aerie or a mission model)     

What does Aerie's approach achieve

**Maintainability** - disconnnect the mission model and scheduling  editing CM process

**Process independence/async** - run on different infrastructure providing performs, and more dynamic execution workflows

<img src="/Users/kenneall/Documents/aerie/figures/C4 Aerie Container Level/Container_Scheduler.png" style="zoom:40%;" />

When executing the Automated Scheduler is likely to make many calls to the Aerie API. The Automted Scheduler will sensibly batch API calls to reduce unecessary communication round trips. A scheduler will need to be able to make the following requests of the Aerie API:

- Query for activity instances in a plan
- Add, edit, delete activity instance from a plan
- Simulate an activity plan for some duration from some start time
- Query simulated resource profiles 
- Add/edit/delete constraints for a plan
- Query constraint windows for a plan
- Submit a constraint definition for its windows for a plan

# A.        The C4 Model

The architectural diagramming approach taken in this document follows the C4 Model[[3\]](#_ftn3) for visualizing and discussing software architecture. This approach abstracts a software system into roughly four level, Context, Containers, Components, and Code. A brief overview of the first three levels of abstraction is given below to help the reader of this document better understand what is being communicated in the various diagrams.

The Context diagram shows the software system (Aerie) in its broadest scope. 

**Scope**: A single software system. 
**Primary elements**: The software system in scope. 
**Supporting elements**: People (e.g., users, actors, roles, or personas) and software systems (external dependencies) that are directly connected to the software system in scope. Typically, these other software systems sit outside the scope or boundary of your own software system, and you don’t have responsibility or ownership of them. 
**Intended audience**: Everybody, both technical and non-technical people, inside and outside of the software development team. 

The Container diagram shows the high-level shape of the software architecture and how responsibilities are distributed across it. It also shows the major technology choices and how the containers communicate with one another. A container is a separately runnable/deployable unit (e.g., a separate process space) that executes code or stores data. 

**Scope**: A single software system. 
**Primary elements**: Containers within the software system in scope. 
**Supporting elements**: People and software systems directly connected to the containers. **Intended audience**: Technical people inside and outside of the software development team; including software architects, developers and operations/support staff.  **Notes**: This diagram says nothing about deployment scenarios, clustering, replication, failover, etc. 

The Component diagram specifies the "components" which comprise a Container, what each of those components are, their responsibilities and the technology/implementation details. 

**Scope**: A single container. 
**Primary elements**: Components within the container in scope. 
**Supporting elements**: Containers (within the software system in scope) plus people and software systems directly connected to the components. 
**Intended audience**: Software architects and developers. 

------

[[1\]](#_ftnref1) https://c4model.com/

[[2\]](#_ftnref2) https://etcd.io

[[3\]](#_ftnref2) https://www.consul.io/

[[4\]](#_ftnref3) https://c4model.com/