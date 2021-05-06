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
This module depends on the following items:

- [expressjs / express v4.17.1](https://github.com/expressjs/express)
- [expressjs / serve-static v1.14.1](https://github.com/expressjs/serve-static)

<a name="tech"></a>
# 5. Technical overview
- wwwroot: enthält die Dateien die Teil des Frontends sind
- webInterface.js: 
- Backend des WebInterfaces
- setConfig: Setze die Konfiguration des Moduls
- start: Starte den Webserver, sodass anfragen beantwortet werden, nutze serve-static um die statischen dateien des frontend bereitzustellen 
 - nutze setInterval um alle 10 Sekunden zu überprüfen, ob DNS-SD Entries abgelaufen sind und sie dementsprechend aus der Liste zu entfernen
- addDNS_SDEntries: Füge DNS_SD Entries zur Liste hinzu
- package.json legt die dependencies fest, wird von npm install verwendet um die benötigten npm pakete zu installieren
[INSERT TEXT]