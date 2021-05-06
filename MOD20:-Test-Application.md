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
- main.js: 
- bündelt die Module 21-24 und verknüpft sie miteinander und ist das Hauptprogramm der Schnittstellenanwendung
- Submodule werden mit require eingebunden
- Umgebungsvariablen werden eingelesen und die konfiguration dementsprechend angepasst
- Submodule werden mit ihren jeweiligen setConfig und start funktionen gestartet und konfiguriert
- Es wird die addCallback funktion des MOD24 verwendet um gefundene DNS-SD Einträge an das webinterface(MOD21) weiterzugeben

- Dockerfile: baut ein Docker-Image auf Basis des codes in den modulen 21-24 und der main.js, dabei werden in den jeweiligen modulen mit "npm install" die jeweils verwendeten npm pakete installiert. Die docker images basieren auf dem node:12 Basis-image
[INSERT TEXT]