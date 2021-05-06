Table of Contents

- [1. Introduction](#intro)
- [2. Requirements](#req)
- [3. Prerequisits](#prereq)
- [4. Dependecies](#dep)
- [5. Technical Overview](#tech)


<a name="intro"></a>
# 1. Introduction
This File handles new Devices on the OI4-MessageBus and answers dns-sd queries to announce these Devices
[INSERT TEXT]

<a name="req"></a>
# 2. Requirements
The following requirements are covered by this module:
- [LF20](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification#42-lf20-listening-to-dns-sd-entries)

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

- [mqttjs / MQTT.js v4.2.1](https://github.com/expressjs/express)
- [mafintosh / multicast-dns v7.2.2](https://github.com/mafintosh/multicast-dns)

<a name="tech"></a>
# 5. Technical overview

- oi4Listener.js: 
- setConfig: legt die konfiguration des moduls fest
- setValidator: wird verwendet um den Validator festzulegen, dieser sollte im Hauptprogramm auf das MOD13 festgelegt werden
- start: startet das modul, verbindet sich mit dem mqtt-broker und subscribed das Topic "oi4/+/+/+/+/+/pub/mam/# um alle neuen Geräte am OI4-MessageBus zu finden, registriert einen eventhandler beim mdns-modul um über dns-sd queries informiert zu werden und diese für jedes bekannte gerät zu beantworten
- monitorHealthOfDevices: wird einmal in der start funktion aufgerufen um einen eigenen mqtt-client zu erstellen, der auf alle Health-Messages hört. Da alle Geräte nach oi4-Specification dazu verpflichtet sind alle 60 sekunden eine Health message zu senden wird so der status der Geräte überprüft, sendet ein gerät keine health message in dem zeitintervall von 60 sekunden, wird dieses aus der liste der geräte entfernt und damit nicht mehr per dns-sd beworben. Wird eine Health message empfangen von einem gerät das nicht in der geräteliste auftaucht, wird dieses dazu aufgefordert sein Master-Asset-Model zu publishen, sodass dieses dann auch in die Liste aufgenommen werden kann
- buildTXTOfMAM: baut TXT-Records auf Basis eines MAM, fügt oi4=true als Record hinzu, da es sich hier um ein Gerät mit anbindung an den oi4-MessageBus handelt, außerdem wird ein Record für die DataSetWriterId festgelegt, sodass dieses Anweendung weiß, dass diese Records von ihr kommen nud somit nichjt mehr dem OI4-MessageBus hinzugefügt werden müssen
- package.json legt die dependencies fest, wird von npm install verwendet um die benötigten npm pakete zu installieren
[INSERT TEXT]