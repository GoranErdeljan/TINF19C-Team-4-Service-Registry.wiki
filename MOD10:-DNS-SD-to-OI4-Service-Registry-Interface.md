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
- main.js: 
- bündelt die Module 11-13 und verknüpft sie miteinander und ist das Hauptprogramm der Schnittstellenanwendung
- Submodule werden mit require eingebunden
- Umgebungsvariablen werden eingelesen und die konfiguration dementsprechend angepasst
- je nach konfiguration werden die submodule gestartet
- Es wird die addCallback funktion des MOD11 verwendet um gefundene DNS-SD Einträge an die Registry weiterzugeben, dabei wird auch das MOD13 verwendet um das Master-Asset-Model aus den TXT-Records zu bauen 
- Dockerfile: baut ein Docker-Image auf Basis des codes in den modulen 11-13 und der main.js, dabei werden in den jeweiligen modulen mit "npm install" die jeweils verwendeten npm pakete installiert. Die docker images basieren auf dem node:12 Basis-image