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

- [mqttjs / MQTT.js v4.2.1](https://github.com/mqttjs/MQTT.js)
- [mafintosh / multicast-dns v7.2.2](https://github.com/mafintosh/multicast-dns)

<a name="tech"></a>
# 5. Technical overview
The module searches for DNS-SD entries in the network and register the services in the OI4-Registry. To achieve this, the modul subscribes the topics which are 

Sucht nach dns-sd Einträgen im Netzwerk und registriert die Services dementsprechend an der oi4-Registry, um dies zu erreichen, abonniert das modul die Topics, die alle anfragen enthalten, die die per DNS-SD gefundenen Geräte betreffen, und auch anfragen, die das interface selber betreffen

- dnssdListener.js:
- start: Starte das modul, setzt einen 30 Sekunden intervall zum anfragen von dns-sd Einträgen, für jede response werdfen die registrierten callbacks aufgerufen
- addCallback: fügt eine Funktion zur Liste von Callbacks hinzu
- addToRegistry.js:
- setConfig: Legt die konfiguration für dieses Modul fest
- start: Startet das Modul, setConfig sollte vorher aufgerufen werden, wenn die Konfiguration geändert werden soll, abonniert die Topics am mqtt broker
- addDevice: Fügt ein neues Gerät hinzu, dessen informationen über mqtt an die OI4-Registry übermittelt werden sollen
- pubHealth, pubProfile, pubLicense, pubLicenseText, pubConfig, pubPublicationList sind funktionen zum publishen von antworten auf anfragen, die das interface selber betreffen
- buildmammessage: Baut die Payload der nachricht zusammen, die zur Veröffentlichung des Master-Asset-Models verwendet wird
- buildmsg: Baut eine OI4-konforme nachricht auf, die am mqtt Broker veröffentlicht werden kann 
 
- package.json:
- legt die dependencies fest, wird von npm install verwendet um die benötigten npm pakete zu installieren
