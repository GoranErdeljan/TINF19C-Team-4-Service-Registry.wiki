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
The module searches for DNS-SD entries in the network and register the services in the OI4-Registry. To register a device to the OI4-registry, the Master-Asset-Model of the device is published on the MQTT-Broker.

The [dnssdListener.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_10_DNS-SD-to-OI4-Service-Registry-Interface/MOD_11_DNS-SD-Listener/dnssdListener.js):

- _start_: Starts the module; Sets an interval of 30 seconds for requests of DNS-SD entries; For each response the registered callbacks are called

- _addCallback_: Adds a function to the list of callbacks

The [addToRegistry.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_10_DNS-SD-to-OI4-Service-Registry-Interface/MOD_11_DNS-SD-Listener/addtoRegistry.js):

- _setConfig_: Sets the configuration of this module

- _start_: Starts the module; _setConfig_ should be called before the configuration is changed; Subscribes the topics on the MQTT-Broker

- _addDevice_: Adds a new device whose information should be transfered with the MQTT on the OI4-Registry

- The functions _pubHealth_, _pubProfile_, _pubLicense_, _pubLicenseText_, _pubConfig_, _pubPublicationList_ are used to publish answers from requests which ask about the information in the interface

- _bildmammessage_: Builds the payload of the message which is used for the publishment of the Master-Asset-Model

- _buildmsg_: Builds an OI4 compliant message which can be published on the MQTT-Broker

The [package.json]:

- Sets the dependencies and is used by NPM to install the required NPM packages



- _addDevice_: Fügt ein neues Gerät hinzu, dessen informationen über mqtt an die OI4-Registry übermittelt werden sollen
- _pubHealth_, _pubProfile_, _pubLicense_, _pubLicenseText_, _pubConfig_, _pubPublicationList _sind funktionen zum publishen von antworten auf anfragen, die das interface selber betreffen
- _buildmammessage_: Baut die Payload der nachricht zusammen, die zur Veröffentlichung des Master-Asset-Models verwendet wird
- _buildmsg_: Baut eine OI4-konforme nachricht auf, die am mqtt Broker veröffentlicht werden kann 
 
The [package.json](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_10_DNS-SD-to-OI4-Service-Registry-Interface/MOD_11_DNS-SD-Listener/package.json):
- legt die dependencies fest, wird von npm install verwendet um die benötigten npm pakete zu installieren