* [Product Installation](#product-installation)
* [System Requirements](#system-requirements)
* [Administration](#administration)
* [Product Support](#product-support)

# Product Installation

## Installation Instructions

Installation instructions are located in the Aerie repository [deployment documentation](https://github.com/NASA-AMMOS/aerie/blob/develop/deployment). There you can also find an example [docker-compose.yml](https://github.com/NASA-AMMOS/aerie/blob/develop/deployment/docker-compose.yml) file.

## Docker Images

### External

Aerie Docker images are stored in [GitHub packages](https://github.com/orgs/NASA-AMMOS/packages?tab=packages&ecosystem=container&q=aerie). The currently available images are:

```sh
ghcr.io/nasa-ammos/aerie-gateway:latest
ghcr.io/nasa-ammos/aerie-merlin:latest
ghcr.io/nasa-ammos/aerie-scheduler:latest
ghcr.io/nasa-ammos/aerie-commanding:latest
ghcr.io/nasa-ammos/aerie-ui:latest
```

## Known Issues

1. When using the IntelliJ IDE, upon a source file change, only the affected source files will be recompiled. This causes conflicts with the annotations processing being used for Activity Mapping. For now manually rebuilding every time is the solution.
1. Hasura requires Postgres 14+
A known issue with [older versions of Postgres < 14](https://www.postgresql.org/message-id/fb37ce63-ca08-f55c-2e85-a95a679bf85a%402ndquadrant.com), interacts with Hasura to create the following. For fields absent in a query, Hasura passes the DEFAULT token into the generated SQL. For these older Postgres versions, when a database field that is defined as GENERATE ALWAYS, an SQL query cannot pass any token for the generated field. Yet  Hasura provides one, trying to be helpful, and because of the Postgres bug linked above the database doesn’t want the value. Hence we get an error message of the variety
`"message": "cannot insert into column \"id\"",`
            `"description": "Column \"id\" is an identity column defined as GENERATED ALWAYS."`
This is a [bug being tracked by Hasura](https://github.com/hasura/graphql-engine/issues/4633). All this being said Aerie will require Postgres 14 and up so we absolve ourselves of having to track the issue.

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

| Service | Port | Public |
| --- | --- | --- |
| Aerie Commanding | 3000 | No |
| Aerie Gateway | 9000 | Yes |
| Aerie Merlin | 27183 | No |
| Aerie Scheduler | 27193 | No |
| Aerie UI | 80 | Yes |
| Postgres | 5432 | No |
| Hasura | 8080 | Yes |

# Administration

This product is using Docker containers to run the application. The Docker containers are internally bridged (connected) to run the application. Containers can be restarted in case of any issues using Docker CLI. See the above [TCP Port Requirements](#TCP Port Requirements) for which containers should be exposed publicly/outside the docker network.

## Configuration

The `merlin` Docker image can be configured by mounting a JSON configuration file and providing the path to that file as a command-line argument to the container.
For instance, if using Docker Compose and assuming the file is mounted at `/srv/config.json`, the line `command: /srv/config.json` can be added to the `merlin` container definition.


## Environment Variables

The `merlin` Docker image can be provided additional JVM arguments, such as to configure the JVM allocated heap size. Add any desired JVM flags to the `JAVA_OPTS` environment variable for this container.

## Network Communications

The Aerie deployment configures the port numbers for each container via docker-compose. The port numbers must match those declared within the services' config.json. In a large majority of Aerie deployments no change to these port numbers will be needed, nor should one be made. The only port number that might be desired to change is the Aerie-UI port (80). In this case the number to change is the first port number of the pair [XXXX:XXXX]. The second number represents the port number within the container itself.

## Administration Procedures

Aerie is orchestrated as a set of Docker containers. Each of the software components are packaged and run in an isolated docker container independently from one another. There exists seven docker containers:
- Aerie UI: Hosts the web application and communicates with Aerie via the GraphQL Apollo Server.
- Aerie Gateway: Main API gateway for Aerie
- Merlin Server: Handles all the logic and functionality for activity planning.
- Postgres: Holds the data for the Merlin server container.
- Hasura: Serves the Aerie GraphQL API.

Aerie database containers are isolated to connect only with service containers internal to the application (Merlin server, UI server, Aerie gateway server). Aerie databases are not accessible directly from outside the Aerie application. 

## Network File System Deployment

You can install and use a Network File System with Aerie. Please see the [deployment documentation](https://github.com/NASA-AMMOS/aerie/blob/develop/deployment/NFS.md) for complete instructions.

# Mission Model Development

Aerie provides seven libraries that can be imported by a project. They are:
* [contrib](https://github.com/NASA-AMMOS/aerie/packages/1171107)
* [merlin-framework] (https://github.com/NASA-AMMOS/aerie/packages/1171109)
* [merlin-framework-processor] (https://github.com/NASA-AMMOS/aerie/packages/1171111)
* [merlin-framework-junit](https://github.com/NASA-AMMOS/aerie/packages/1171110)
* [merlin-sdk] (https://github.com/NASA-AMMOS/aerie/packages/1171112)
* [merlin-driver](https://github.com/NASA-AMMOS/aerie/packages/1171108)
* [parsing-utilities](https://github.com/NASA-AMMOS/aerie/packages/1171113)

## Software Requirements

Name | Version
--- | ---
*Node.js | 16.X LTS
*Open JDK | 17.X

*For build purposes only. Not needed for installing the application.

# Product Support

## Defect Reporting Procedure

All defect reports should go to aerie_support@jpl.nasa.gov.

## Points of Contact

- Deployment and Integration: Kenneally, Patrick W, Development Lead
- Administration: Kenneally, Patrick W, Development Lead
- General Help: Alper Ramaswamy, Emine Basak, Product Lead
