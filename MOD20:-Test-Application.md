Table of Contents

- [1. Introduction](#intro)
- [2. Requirements](#req)
- [3. Prerequisits](#prereq)
- [4. Dependecies](#dep)
- [5. Technical Overview](#tech)


<a name="intro"></a>
# 1. Introduction
[INSERT TEXT]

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
The file [main.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_20_Test-Application/main.js) is the entry point of the main docker application. It contains the sub-modules MOD21-MOD24, which are implemented with the _require_-operator.

The configuration is defined depending on the read environment variables and if necessary starts the sub-modules.
The _addCallback_-function is used to pass on found DNS-SD entries to the registry. 

Sub-modules are started and configured with each _setConfig_ and _start_-functions.

The docker file builds a docker image based on the codes of [main.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_20_Test-Application/main.js) and its sub-modules. With `npm install` the used NPM packages are installed in the modules.