# Product Installation

## Installation Instructions
Installation instructions are found in the Aerie repository at [Deployment Documentation](https://github.jpl.nasa.gov/MPS/aerie/blob/develop/docs/deployment.md)

## Current Release

Viewable at (must be logged-in)
[Artifactory Aerie repository](https://cae-artifactory.jpl.nasa.gov/artifactory/webapp/#/artifacts/browse/tree/General/docker-release-local/gov/nasa/jpl/ammos/mpsa/aerie)

**Docker Containers**

```
docker-release-local/gov/nasa/jpl/ammos/mpsa/aerie/adaptation/release-0.3.0
docker-release-local/gov/nasa/jpl/ammos/mpsa/aerie/plan/release-0.3.0
docker-release-local/gov/nasa/jpl/ammos/mpsa/aerie-apollo/release-0.3.0
docker-release-local/gov/nasa/jpl/ammos/mpsa/aerie-ui/release-0.3.0
```
**JARs**

```general/gov/nasa/jpl/ammos/mpsa/aerie/aerie-release-0.3.0.tar.gz```

**Example Docker-Compose** file (not part of release, recently added to develop)

```general-develop/gov/nasa/jpl/ammos/mpsa/aerie/aerie-docker-compose.tar.gz```

# System Requirements
## Software Requirements 

Name | Version 
--- | --- 
DOCKER | 19.X 
*NODEJS	| 12.16.3 LTS
*NPM | 6.10.0
*OPEN JDK | 11.X

*For build purposes only. Not needed for installing the application.

## Supported Browsers
Name | Version 
--- | --- 
CHROME | LATEST
FIREFOX | LATEST

## Hardware Requirements
Hardware | Details 
--- | --- 
CPU | 2 GIGAHERTZ (GHZ) FREQUENCY OR ABOVE
RAM | 4 GB AT MINIMUM
DISPLAY RESOLUTION | 2560-BY-1600, RECOMMENDED
INTERNET CONNECTION | HIGH-SPEED CONNECTION, AT LEAST 10MBPS

## TCP Port Requirements
Service | Port 
--- | --- 
Aerie UI | 8080
Adapataion | 27182
Plan | 27183
RabittMQ | 15762
Aerie Apollo | 27184

# Administration
This product is using Docker containers to run the application. There are total of five Docker containers that are internally bridged (connected) to run the application. Containers can be restarted in case of any issues using Docker CLI. Only port 8080 from the UI container is exposed to outside. 

## Environment Variables
Aerie software does not have any environment variables at this point in time. 
		
## Network Communications
The following ports are required for the application to run. The ports can be changed inside docker-compose.yaml file. Note in docker-compose file, there is an entry for each docker container which is called Port. The number that is needed to change is the first port number. The second number represents the port number within the container itself.  An example of this would be ports: ["8080:80"]. The number that needs to be changed is the first port which is 8080. 

## Environment Variables
Port Type | Default Port Number | Description
--- | --- | ---
TCP | 8080 | UI Port
TCP | 27182 | Adaptation
TCP | 27183 | Plan

## Administration Procedures
Aerie is architected and orchestrated in Docker environment. Each of the software components are packaged and run in an isolated Docker Container independently from another. Currently, we have five docker containers for Aerie. 
- Aerie-UI: Hosts the web application and communicated via REST API with Adaptation and Plan Docker Containers. 
- Adaptation: Handles all the logic and functionality for the model Adaptation for activity planning.
- Adaptation-mongo: Holds the data for Adaptation container.
- Plan: Handles all the logic and functionality for activity planning. 
- Plan-mongo: Holds the data for Plan container.

The main three Docker Containers, Aerie-UI, Adaptation and Plan communicate to each other via rest API with the ports specified in the Docker Compose file. The database containers, Adaptation-mongo and Plan-mongo are isolated to only with the respected container, Adaptation or Plan.

# Product Support

## Defect Reporting Procedure
All defect reports should go to aerie_support@jpl.nasa.gov. 

## Points of Contact
- Adaptation: Kenneally, Patrick W, Development Lead
- Administration: Kenneally, Patrick W, Development Lead
- General Help: Alper Ramaswamy, Emine Basak, Product Lead
