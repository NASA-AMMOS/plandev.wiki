* [Product Installation](#product-installation)
* [Administration](#administration)
* [System Requirements](#system-requirements)
* [Product Support](#product-support)

# Product Installation

Installation instructions are located in the Aerie repository [deployment documentation](https://github.com/NASA-AMMOS/aerie/blob/develop/deployment). There you can also find an example [docker-compose.yml](https://github.com/NASA-AMMOS/aerie/blob/develop/deployment/docker-compose.yml) file.

## Docker Images

Aerie Docker images are available at [GitHub packages](https://github.com/orgs/NASA-AMMOS/packages?tab=packages&ecosystem=container&q=aerie). 

## Known Issues

1. Using a custom base URL path for Aerie UI 
    * Follow the instructions linked at [Custom Base Path](https://github.com/NASA-AMMOS/aerie/wiki/UI-Custom-Base-Path-Docker-Image) to deploy Aerie UI at a custom base path.
2. Annotations processing being used for Activity Mapping
    * When using the IntelliJ IDE, upon a source file change, only the affected source files will be recompiled. This causes conflicts with the annotations processing being used for Activity Mapping. For now manually rebuilding every time is the solution.

# Administration

This product is using Docker containers to run the application. The Docker containers are internally bridged (connected) to run the application. Containers can be restarted in case of any issues using Docker CLI. See the [TCP Port Requirements](#TCP-Port-Requirements) for which containers should be exposed publicly/outside the Docker network.

## Configuration

Each Aerie service is configured with environment variables. A description of those variables is found in the [Environment Variable Documentation](https://github.com/NASA-AMMOS/aerie/blob/develop/deployment/Environment.md)

Of note, the aerie-merlin, aerie-scheduler, and aerie_merlin_worker(s) can be provided additional JVM arguments as environment variables. For example one may choose to configure the JVM allocated heap size. On must provide any desired JVM flags to the `JAVA_OPTS` environment variable for the container being configured.

## Network Communications

The Aerie deployment configures the port numbers for each container via docker-compose. The port numbers must match those declared within the services' config.json. In a large majority of Aerie deployments no change to these port numbers will be needed, nor should one be made. The only port number that might be desired to change is the Aerie-UI port (80). In this case the number to change is the first port number of the pair [XXXX:XXXX]. The second number represents the port number within the container itself.

## Administration Procedures

Aerie employs an orchestrated containerized architecture. Each of the software components are independently packaged and run in a container. 
- aerie-commanding: Provides activity to command expansion authoring and processing. 
- aerie-gateway: Main API gateway for Aerie
- aerie-merlin: Handles all the logic and functionality for activity planning.
- aerie-merlin-worker: Runs simulation jobs requested of the aerie-merlin service.
- aerie-scheduler: Provides automated activity plan scheduling. 
- aerie-ui: Hosts the web application and communicates with Aerie via the GraphQL Apollo Server.
- postgres: Holds the data for the Merlin server container. This container is optional and included in many of the aerie docker compose files for convenience. Long term deployments will want to integrate a Postgres database not running within a container. 
- hasura: Serves the Aerie GraphQL API.

Aerie database containers are isolated and connect only with service containers internal to the application (Merlin server, UI server, Aerie gateway server). Aerie databases are not (and should not be made to be) accessible from outside the Aerie application. 

## Network File System Deployment

You can install and use a Network File System with Aerie. Please see the [deployment documentation](https://github.com/NASA-AMMOS/aerie/blob/develop/deployment/NFS.md) for complete instructions.

# System Requirements

## Software Requirements

Name | Version
--- | ---
Docker | 19.X
PostgreSQL | 14.X

## Supported Browsers

Name | Version
--- | ---
Chrome | Latest
Firefox | Latest

## Hardware Requirements

Hardware | Details
--- | ---
CPU | 2 Gigahertz (GHZ) or above
RAM | 8 GB at minimum
Storage | 15 GB (the system should have access to additional storage as system databases grow according to mission operations) 
Display resolution | 2560-BY-1600, recommended
Internet connection | High-Speed connection, at least 10MBPS

### AWS EC2 Instance Type

The workload that can be submitted to Aerie is highly dependent on the computational complexity of the mission model being simulated. An [m4.large](https://aws.amazon.com/ec2/instance-types/) or greater EC2 instance will satisfy generic usage of Aerie with simple mission model. For missions that develop more complex mission models, operations such as performing simulation will benefit from the increased CPU of a [c4.xlarge](https://aws.amazon.com/ec2/instance-types/) or greater instance.

## TCP Port Requirements

| Service | Default Port | Public |
| --- | --- | --- |
| Aerie Commanding | 27184 | No |
| Aerie Gateway | 9000 | Yes |
| Aerie Merlin | 27183 | No |
| Aerie Merlin Worker | 27187 | No |
| Aerie Scheduler | 27185 | No |
| Aerie UI | 80 | Yes |
| Hasura | 8080 | Yes |
| Postgres | 5432 | No |

# Product Support

## Defect Reporting Procedure

All defect reports should go to aerie_support@jpl.nasa.gov.

## Points of Contact

- Deployment and Integration: Kenneally, Patrick W, Development Lead
- Administration: Kenneally, Patrick W, Development Lead
- General Help: Alper Ramaswamy, Emine Basak, Product Lead
