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
- oi4ConformityValidator.js:
- setConfig: setzt die Konfiguration des modules
- check: überprüft ob die übergebenen txtrecords, liefert true wenn "oi4=true" vorkommt sonst false
- buildmam: nutzt check um festzustellen ob die records für die oi4 bestimmt sind, gibt wenn ja ein vollständiges Master-Asset-Model zurück, wenn nein undefined
[INSERT TEXT]