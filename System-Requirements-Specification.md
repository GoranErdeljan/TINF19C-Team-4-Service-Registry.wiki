# 1. Introduction


# 2. Use Cases

# 3. Non-Functional Requirements
## 3.1 /NF10/ 


# 4. Functional Requirements
## 4.1 /F10/ User Documentation
The Project should contain extensive Documentation for all parts of it. Using this Documentation a user should be able to install and use all components and features, the application provides.
## 4.2 /F20/ Running in Docker
The Application has to be able to run in the context of a Docker Container. The instructions to build and configure such a container shall be included in the User Documentation.
## 4.3 /F30/ Listening to DNS-SD Entries
The Main Docker Application should listen to any upcoming DNS-SD Services. It should then decide, whether the Entries are from Services, which need to be published to the OI4-Service Registry.
## 4.4 /F40/ Registering Services at the OI4-Registry
The Data that is collected from the DNS-SD entries should be taken and published on the OI4-MessageBus.
Published Messages have to fulfill the Specifications put up by the OI4-Alliance.
## 4.5 /F50/ Exemplary Docker Test-Applications
The Project should contain simple Docker Applications, which use and test the basic functionalities of the system.

# 5. References
