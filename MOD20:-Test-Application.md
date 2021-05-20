### Created by Benedict Wetzel

- [1. Introduction](#intro)
- [2. Requirements](#req)
- [3. Prerequisits](#prereq)
- [4. Dependecies](#dep)
- [5. Technical Overview](#tech)


<a name="intro"></a>
# 1. Introduction
This module puts all its sub-modules together and creates the test application itself. It also contains the Dockerfile, that can be used to build a docker-image.

<a name="req"></a>
# 2. Requirements
The following requirements are covered by this module:
- [LF30](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification#43-lf30-registering-services-at-the-oi4-registry)
- [NF20](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification#32-nf20-exemplary-docker-test-applications)
- [LF40](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification#44-lf40-listening-to-services-registered-at-the-oi4-service-registry)


<a name="prereq"></a>
# 3. Prerequisites
In order to use this module the following prerequisites should be met:

* The developer should have a working computer that can access the internet
* The developer should use a _Linux-based OS_
* The developer should have _Docker version 20.10.2_ or higher installed
* The developer should have _Node.js version 12.14.1_ or higher installed
* The developer should have at least some basic experience with Node.js

<a name="dep"></a>
# 4. Dependencies
This module depends on the following sub-modules:
- [MOD21: Web-Inteface](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD21:-Web-Interface)
- [MOD22: Announce Service via DNS-SD](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD22:-Announce-Service-via-DNS-SD)
- [MOD23: Register itself at the OI4-Service-Registry](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD23:-Register-itself-at-the-OI4-Service-Registry)
- [MOD24: DNS-SD-Listener](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD24:-DNS-SD-listener)

<a name="tech"></a>
# 5. Technical overview
The file [main.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_20_Test-Application/main.js) is the entry point of the main docker application. It imports the sub-modules [MOD21](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD21:-Web-Interface), [MOD22](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD22:-Announce-Service-via-DNS-SD), [MOD23](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD23:-Register-itself-at-the-OI4-Service-Registry) and [MOD24](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD24:-DNS-SD-listener) using the require operator.

This module also controls the configuration of the application. To do so, it reads environment variables and creates a configuration object, that is then passed to the sub-modules. It also registers a callback with [MOD24](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD24:-DNS-SD-listener) to add found DNS-SD entries to the Web Interface ([MOD21](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD21:-Web-Interface)).
The sub-modules are started with their respective _start_-functions.

The Dockerfile builds a docker-image, that includes this module and its sub-modules. For every sub-module 'npm install' is run to install their dependencies.