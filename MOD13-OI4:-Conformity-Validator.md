Table of Contents

- [1. Introduction](#intro)
- [2. Requirements](#req)
- [3. Prerequisits](#prereq)
- [4. Dependecies](#dep)
- [5. Technical Overview](#tech)


<a name="intro"></a>
# 1. Introduction
This File offers functionality to chack whether TXT-Records are conform with the OI$-Specifications
[INSERT TEXT]

<a name="req"></a>
# 2. Requirements
The following requirements are covered by this module:
- [LF40](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification#44-lf40-listening-to-services-registered-at-the-oi4-service-registry)

<a name="prereq"></a>
# 3. Prerequisites
In order to use this module the following prerequisites should be met:

* The developer should have a working computer that can access the internet
* The developer should use a _Linux-based OS_
* The developer should have _Node.js version 12.14.1_ or higher installed
* The developer should have _NPM version 7.10.0_ or higher installed
* The developer should have at least some basic experience with Node.js

<a name="dep"></a>
# 4. Dependencies
This module has no dependencies.

<a name="tech"></a>
# 5. Technical overview
The [oi4ConformityValidator.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_10_DNS-SD-to-OI4-Service-Registry-Interface/MOD_13_OI4-Conformity-Validator/oi4ConformityValidator.js):

- _setConfig_: Sets the configuration of the module

- _check_: Checks whether the passed txtrecords should be registered at the OI4-Registry; "True" when "oi4=true", otherwise false

- _buildmam_: Uses _check_ to determine whether the records are destined for the OI4 - if yes, it returns a complete Master-Asset-Model, otherwise undefined