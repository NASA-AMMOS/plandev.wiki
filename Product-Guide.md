
* [Product Installation](#product-installation)
* [System Requirements](#system-requirements)
* [Administration](#administration)
* [Product Support](#product-support)

# Product Installation

## Installation Instructions

Installation instructions are found in the Aerie repository [deployment documentation](https://github.jpl.nasa.gov/Aerie/aerie/blob/develop/docs/deployment.md). If you have any questions or issues, don't hesitate to ask on [#mpsa-aerie-users](https://app.slack.com/client/T024LMMEZ/C0163E42UBF).

## Docker Containers

Goto the [Artifactory Aerie Docker repository](https://artifactory.jpl.nasa.gov/artifactory/webapp/#/artifacts/browse/tree/General/docker-release-local/gov/nasa/jpl/aerie) and log in with your JPL credentials. The latest released containers are:

```
docker-release-local/gov/nasa/jpl/aerie/merlin/release-0.8
docker-release-local/gov/nasa/jpl/aerie-apollo/release-0.8
docker-release-local/gov/nasa/jpl/aerie-ui/release-0.8
docker-release-local/gov/nasa/jpl/aerie-editor/release-0.8
```

## Example Docker-Compose

An example Docker Compose file is available for deployment. You can use [these instructions](https://github.jpl.nasa.gov/Aerie/aerie/blob/develop/docs/deployment.md#customer-deployment) to help you deploy.

`general-develop/gov/nasa/jpl/aerie/aerie-docker-compose.tar.gz`

## TARs

If you just want the Aerie JAR files you can find them at:

```
general/gov/nasa/jpl/aerie/aerie-release-0.8.tar.gz
```

The Aerie Editor (Falcon) can be found at:

```
general/gov/nasa/jpl/aerie/aerie-editor-release-0.8.tar.gz
```

## Known Issues

1. When using the IntelliJ IDE, upon a source file change, only the affected source files will be recompiled. This causes conflicts with the annotations processing being used for Activity Mapping. For now manually rebuilding every time is the solution.

# System Requirements

## Software Requirements

Name | Version
--- | ---
DOCKER | 19.X

## Supported Browsers

Name | Version
--- | ---
CHROME | LATEST
FIREFOX | LATEST

## Hardware Requirements

Hardware | Details
--- | ---
CPU | 2 GIGAHERTZ (GHZ) FREQUENCY OR ABOVE
RAM | 8 GB AT MINIMUM
STORAGE | 15 GB (the system should have access to additional storage as system databases grow according to mission operations) 
DISPLAY RESOLUTION | 2560-BY-1600, RECOMMENDED
INTERNET CONNECTION | HIGH-SPEED CONNECTION, AT LEAST 10MBPS

### AWS EC2 Instance Type
The workload that can be submitted to Aerie is highly dependent on the computational complexity of the mission model being simulated. An [m4.large](https://aws.amazon.com/ec2/instance-types/) or greater EC2 instance will satisfy generic usage of Aerie with simple mission model. For missions that develop more complex mission models, operations such as performing simulation will benefit from the increased CPU of a [c4.xlarge](https://aws.amazon.com/ec2/instance-types/) or greater instance.

## TCP Port Requirements
Service | Port
--- | ---
Merlin Server | 27183
Aerie UI | 80
Aerie Apollo | 27184

# Administration

This product is using Docker containers to run the application. There are total of five Docker containers that are internally bridged (connected) to run the application. Containers can be restarted in case of any issues using Docker CLI. Only port 80 from the UI container is exposed to outside.

## Configuration

The `merlin` Docker image can be configured by mounting a JSON configuration file and providing the path to that file as a command-line argument to the container. For instance, if using Docker Compose and assuming the file is mounted at `/srv/config.json`, the line `command: /srv/config.json` can be added to the `merlin` container definition.

The default configuration (as of 2021-07-26) is given below as an example.
```json
{ "server":
    { "port": 27183,
      "logging": true,
      "model-config": "/usr/src/app/mission_config.json" },
  "store":
    { "type": "mongo",
      "uri": "mongodb://merlin_mongo:27020",
      "database": "merlin",
      "collections":
        { "mission-models": "adaptations",
          "plans": "plans",
          "activities": "activities",
          "results": "simulationResults" } } }
```

## Environment Variables

The `merlin` Docker image can be provided additional JVM arguments, such as to configure the JVM allocated heap size. Add any desired JVM flags to the `JAVA_OPTS` environment variable for this container.

## Network Communications

The Aerie deployment configures the port numbers for each container via docker-compose. The port numbers must match those declared within the services' config.json. In a large majority of Aerie deployments no change to these port numbers will be needed, nor should one be made. The only port number that might be desired to change is the Aerie-UI port (80). In this case the number to change is the first port number of the pair [XXXX:XXXX]. The second number represents the port number within the container itself.

## Administration Procedures

Aerie is orchestrated as a set of Docker containers. Each of the software components are packaged and run in an isolated docker container independently from one another. There exists seven docker containers:
- Aerie UI: Hosts the web application and communicates with Aerie via the GraphQL Apollo Server.
- Aerie Apollo: The GraphQL Apollo Server which functions as the Aerie API Gateway against which clients can submit GraphQL queries and mutations.
- Merlin Server: Handles all the logic and functionality for activity planning.
- Merlin MongoDB: Holds the data for the Merlin server container.

The Merlin and Apollo servers communicate to each other via a REST API (internal to Aerie) with the ports specified in the docker-compose file. Any database containers (currently Merlin-mongo) are isolated to connect only with service containers internal to the application (Merlin server and UI server). Aerie databases are not accessible directly from outside the Aerie application. 

## NFS Deployment

The provided `docker-compose.yml` configuration deploys all Aerie components on the same physical machine.
This is sufficient for small Aerie deployments, such as for mission model development, but any running simulations will compete for system resources, potentially degrading the entire system significantly.

Other container deployment systems, like Kubernetes or AWS, can support containers deployed across multiple physical machines.
However, simulations may require access to input files (such as SPICE kernels) that are managed by the Merlin API server.
These files will need to be shared between physical machines.

Aerie supports the use of NFS ([Network File System](https://en.wikipedia.org/wiki/Network_File_System)) to "seamlessly" share these files between multiple hosts. Below, we describe one way to deploy NFS using an additional docker-compose stack. This example is suitable for demonstration purposes, but a production deployment will vary depending on need and the environment -- we recommend consulting with an experienced system administrator for specifics.

### NFS Clients

Clients may mount the shared directory by making use of a Docker volume:
```yaml
volumes:
  merlin_mongo_data:
  adaptation_files:
  postgres_data:
  model_data:
    driver: local
    driver_opts:
      type: nfs4
      o: addr=172.27.0.2,rw,noatime
      device: ":/"
```
In this case, the IP (`172.27.0.2`) is the static IP of the NFS server.

The volume may now be attached to an existing service's `volumes` list with:
```yaml
volumes:
  - model_data:/usr/src/app/data
```

# Mission Model Development
Aerie provides four libraries that can be imported by a project from JPL Artifactory. They are,
* **contrib** at maven-libs-release-local/gov/nasa/jpl/aerie/contrib/0.8/
* **merlin-framework** at maven-libs-release-local/gov/nasa/jpl/aerie/merlin-framework/0.8/
* **merlin-framework-processor** at maven-libs-release-local/gov/nasa/jpl/aerie/merlin-framework-processor/0.8/
* **merlin-framework-junit** at maven-libs-release-local/gov/nasa/jpl/aerie/merlin-framework-junit/0.8/
* **merlin-sdk** at maven-libs-release-local/gov/nasa/jpl/aerie/merlin-sdk/0.8/
* **merlin-driver** at maven-libs-release-local/gov/nasa/jpl/aerie/merlin-driver/0.8/

## Software Requirements

Name | Version
--- | ---
*NODEJS	| 14.X LTS
*NPM | 6.X
*OPEN JDK | 16.X

*For build purposes only. Not needed for installing the application.

# Product Support

## Defect Reporting Procedure

All defect reports should go to aerie_support@jpl.nasa.gov.

## Points of Contact

- Deployment and Integration: Kenneally, Patrick W, Development Lead
- Administration: Kenneally, Patrick W, Development Lead
- General Help: Alper Ramaswamy, Emine Basak, Product Lead
- [#mpsa-aerie-users](https://app.slack.com/client/T024LMMEZ/C0163E42UBF): User help Slack channel
