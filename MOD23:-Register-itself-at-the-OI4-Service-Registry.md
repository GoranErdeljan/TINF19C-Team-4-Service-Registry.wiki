Table of Contents

- [1. Introduction](#intro)
- [2. Requirements](#req)
- [3. Prerequisits](#prereq)
- [4. Dependecies](#dep)
- [5. Technical Overview](#tech)


<a name="intro"></a>
# 1. Introduction
This File creates a mqtt client, that is used to register the application at the oi4-Service-Registry
[INSERT TEXT]

<a name="req"></a>
# 2. Requirements
The following requirements are covered by this module:
- [NF20](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification#32-nf20-exemplary-docker-test-applications)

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
- [mqttjs / MQTT.js v4.2.6](https://github.com/mqttjs/MQTT.js)

<a name="tech"></a>
# 5. Technical overview
- registeratOI4.js:
- setConfig: Legt die konfiguration für dieses Modul fest
- start: Startet das Modul, setConfig sollte vorher aufgerufen werden, wenn die Konfiguration geändert werden soll, abonniert die Topics am mqtt broker und setzt die handler Funktionen für die unterschiedlichen anfragen
- pubHealth, pubProfile, pubLicense, pubLicenseText, pubConfig, pubPublicationList sind funktionen zum publishen von antworten auf anfragen, die die Test-Anwendung
- buildmammessage: Baut die Payload der nachricht zusammen, die zur Veröffentlichung des Master-Asset-Models verwendet wird
- buildmsg: Baut eine OI4-konforme nachricht auf, die am mqtt Broker veröffentlicht werden kann 
 
- package.json legt die dependencies fest, wird von npm install verwendet um die benötigten npm pakete zu installieren
[INSERT TEXT]