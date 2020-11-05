# 1. Introduction
The goal of the project is to add service discovery functionalities to the existing Oi4-Service-Registry, developed by the OI4-Alliance. To be added features are the registration of devices, which are announced via DNS-SD but also to take the services, which are already registered at the OI4-Service-Registry and announce them to the network using the DNS-SD mechanism. These features shall be implemented in an application running in a Docker-Container. The project shall also contain a Docker-Application for testing the functionalities of the system.

# 2. System Overview
## 2.1 System Environment
The Project shall be run on any server or computer in a Industry 4.0 environment. In this environment there may be any number of devices, which offer services over a network. These services shall either announce themselves using the DNS-SD mechanism or be directly connected to the OI4-MessageBus running on the MQTT-Broker. 

## 2.2 Software Environment
All parts of the project shall run in Docker-Containers. The software will be implemented using NodeJS. Therefore the Docker-Containers will be based on the 'node'-Docker-Image. It is also required that the OI4-Service-Registry is running on the same Network. To communicate with the registry the network shall also contain a MQTT-Broker like 'Mosquitto'. 

## 2.3 Hardware Environment
The Project shall be run on any server or computer running docker. Preferably the system shall run a distribution of Linux.

## 2.4 Quality Goals
### 2.4.1 Maintainability
As the system is split into multiple Docker-Container each one of them can be easily replaced. The application shall be highly configurable and be documented in an extensive user guide, making it easy to adapt and maintain.

### 2.4.2 Efficiency
The system will work in real-time. Therefore it doesn't require persisting data between sessions. This opens up the possibility of a very lightweight approach and allows the system to work without any dedicated storage, except for the program itself.  

### 2.4.3 Portability
Utilising the Containering provided by Docker shall make the system easily portable to any computer capable of running Docker-Containers.

# 3. Architectural Concept
The project consists of two main parts: the Docker-Container connecting the DNS-SD mechanism with the OI4-Service-Registry and the Docker-Container, which tests and showcases the functionalities of the system.
 
## 3.1 Architectural Model

## 3.2. System Design

# 4. Subsystem Specifications
## 4.2 /MOD10/ 
 
## 4.3 /MOD20/ 

# 5. Technical Concepts

## 5.1 Communication with other IT-Systems
The main Docker-Container shall communicate with the OI4-Service-Registry and use DNS-SD to receive information about previously unknown services. It shall also use DNS-SD to announce services, that are registered at the OI4-Service-Registry, to the network.
The Docker-Container for testing purposes shall use DNS-SD to announce itself to the system and use DNS-SD to list all available services in the network.

## 5.2 Deployment
The Docker-Images used to create the Docker-Containers can be built from the source-code or downloaded via the 'docker-hub'.

## 5.3 Data Validation
The system shall validate whether the data it receives is conform with the specifications published by the OI4-Alliance and only use valid data.

## 5.4 Exception Handling
Exceptions shall be logged to the console. If the Exceptions are fatal, the system shall restart to maximize availability.

## 5.5 Logging
All main events shall be logged to the console. The output on the console could be directed to a file.

## 5.6 Configurability
## 5.7 Internationalisation
## 5.8 Testability
## 5.9 Availability

# 6. References