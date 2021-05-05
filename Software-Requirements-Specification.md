https://dhbwstg-my.sharepoint.com/:w:/g/personal/inf19188_lehre_dhbw-stuttgart_de/EZY_easTxlpLlMKPiiPFFGIByjjLW3GIVl3aguyFfLWvUg?e=63lWY6


- [1. Introduction](#introduction)
- [2. Use Case](#usecase)
  - [2.1. UA-001 Registering Services, that are found using DNS-SD ](#ua-001)
  - [2.2. UA-002 Announcing registered Services on the network](#ua-002)
- [3. Non-Functional Requirements](#non-functional)
  - [3.1. /NF10/ User Documentation](#nf-10)
  - [3.2. /NF20/ Easy Deployment](#nf-20)
- [4. Functional Requirements](#Functionalreq)
  - [4.1. /F10/ Running in Docker](#f-10)
  - [4.2. /F20/ Listening to DNS-SD Entries](#f-20)
  - [4.3. /F30/ Registering Services at the OI4-Registry ](#f-30)
  - [4.4. /F40/ Exemplary Docker Test-Applications](#f-40)
  - [4.5. /F50/ Listening to Services registered at the OI4-Service-Registry](#f-50)
- [5. References](#refer)



<a name="introduction"></a>
# 1. Introduction
The goal of the project is to add service discovery functionalities to the existing Oi4-Service-Registry, developed by the OI4-Alliance. To be added features are the registration of devices, which are announced via DNS-SD but also to take the services, which are already registered at the OI4-Service-Registry and announce them to the network using the DNS-SD mechanism. These features shall be implemented in an application running in a Docker-Container. The project shall also contain a Docker-Application for testing the functionalities of the system

<a name="usecase"></a>
# 2. Use Cases
<a name="ua-001"></a>
## 2.1 UA-001 Registering Services, that are found using DNS-SD 
| Related Business Process: | - | 
| ---------- | ----------- |
| Use Cases Objective: | Registering all available services at the OI4-Service-Registry |
| System Boundary: | OI4-Service-Registry, Services, which announce themselves using DNS-SD, Docker-Application |
| Precondition: | The to be registered services must use TXT-records conform with the specification published by the OI4-Alliance |
| Postcondition on success: | The services will be registered at the OI4-Service-Registry |
| Users: | - | 
| Triggering Event: | Any new DNS-SD entries on the network. |
<a name="ua-002"></a>
## 2.2 UA-002 Announcing registered Services on the network
| Related Business Process: | - |
| ---------- | ----------- |
| Use Cases Objective: | Announcing registered Services on the network |
| System Boundary: | OI4-Service-Registry, Services registered at the OI4-Service-Registry, Docker-Application |
| Precondition: | The services have to be registered at the OI4-Service-Registry |
| Postcondition on success: | The services will be announced to the network using the DNS-SD mechanism. |
| Users: | - |
| Triggering Event: | Any new service registered at the OI4-Service-Registry |

<a name="non-functional"></a>
# 3. Non-Functional Requirements
<a name="nf-10"></a>
## 3.1 /NF10/ User Documentation
The Project should contain extensive Documentation for all parts of it. Using this Documentation a user should be able to install and use all components and features, the application provides. The documentation shall be distributed using a PDF file contained in the GitHub-Repository.
<a name="nf-20"></a>
## 3.2 /NF20/ Easy Deployment
An easy deployment shall be targeted, as the system is based on Docker-Containers. The Docker-Images needed to start the Docker Container from shall either be built from the source-code that is contained in the GitHub-Repository or be downloadable from the 'docker-hub'.
<a name="Functionalreq"></a>
# 4. Functional Requirements
<a name="f-10"></a>
## 4.1 /LF10/ Running in Docker
The Application has to be able to run in the context of a Docker Container. The instructions to build and configure such a container shall be included in the User Documentation.
<a name="f-20"></a>
## 4.2 /LF20/ Listening to DNS-SD Entries
The Main Docker Application should listen to any upcoming DNS-SD Services. It should then decide, whether the Entries are from Services, which need to be published to the OI4-Service Registry.
<a name="f-30"></a>
## 4.3 /LF30/ Registering Services at the OI4-Registry
The Data that is collected from the DNS-SD entries should be taken and published on the OI4-MessageBus.
Published Messages have to fulfill the Specifications put up by the OI4-Alliance.
<a name="f-40"></a>
## 4.4 /LF40/ Exemplary Docker Test-Applications
The Project should contain simple Docker Applications, which use and test the basic functionalities of the system.
<a name="f-50"></a>
## 4.5 /LF50/ Listening to Services registered at the OI4-Service-Registry
The Main Docker application shall listen to any changes in the Services registered at the OI4-Service-Registry. When there are new Services registered it shall announce them to the network via DNS-SD.
<a name="refer"></a>
# 5. References
[Customer Requirements Specification](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/tree/master/PROJECT/CRS)