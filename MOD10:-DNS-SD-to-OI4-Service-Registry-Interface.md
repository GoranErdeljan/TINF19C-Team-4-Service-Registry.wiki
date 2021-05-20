### Created by Benedict Wetzel

- [1. Introduction](#intro)
- [2. Requirements](#req)
- [3. Prerequisits](#prereq)
- [4. Dependecies](#dep)
- [5. Technical Overview](#tech)


<a name="intro"></a>
# 1. Introduction
This module binds the submodules [MOD11](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD11:-DNS-SD-listener), [MOD12](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD12:-OI4-Service-Registry-listener) and [MOD13](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD13-OI4:-Conformity-Validator). It contains the main.js file, which is the entrypoint of the application and the Dockerfile, which is used to build the Docker-Image of the application.

<a name="req"></a>
# 2. Requirements
The following requirements are covered by this module:
- [LF10](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification#41-lf10-running-in-docker)
- [LF20](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification#42-lf20-listening-to-dns-sd-entries)
- [LF40](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification#44-lf40-listening-to-services-registered-at-the-oi4-service-registry)

<a name="prereq"></a>
# 3. Prerequisites
In order to use this module the following prerequisites should be met:

* The developer should have a working computer that can access the internet
* The developer should use a _Linux-based OS_
* The developer should have _Docker version 20.10.2_ or higher installed
* The developer should have _NPM version 7.10.0_ or higher installed
* The developer should have at least some basic experience with Node.js

<a name="dep"></a>
# 4. Dependencies
This module depends on the following sub-modules:
- [MOD11: DNS-SD-Listener](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD11:-DNS-SD-listener)
- [MOD12: OI4-Service-Registry-Listener](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD12:-OI4-Service-Registry-listener)
- [MOD13: OI4-Conformity-Validator](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD13-OI4:-Conformity-Validator)

<a name="tech"></a>
# 5. Technical overview

The file [main.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_10_DNS-SD-to-OI4-Service-Registry-Interface/main.js) is the entry point of the main docker application. It imports the sub-modules [MOD11](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD11:-DNS-SD-listener), [MOD12](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD12:-OI4-Service-Registry-listener) and [MOD13](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD13-OI4:-Conformity-Validator) using the _require_ operator.

The module is responsible for reading the configuration from the environment variables and starts the sub-modules depending on the configuration.
The _addCallback_-function is used to pass found DNS-SD entries from the DNS-SD-Listener to the sub-module that adds the the services to the OI4-Service-Registry. To do so, [MOD13](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD13-OI4:-Conformity-Validator) is used to build the Master-Asset-Model from the TXT-Records.

The Dockerfile builds a Docker-Image based on main.js and the modules [MOD11](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD11:-DNS-SD-listener), [MOD12](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD12:-OI4-Service-Registry-listener) and [MOD13](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD13-OI4:-Conformity-Validator). When building the Docker-Image, the docker build command will run `npm install` for each submodule that requires NPM-packages, to install the needed dependencies.