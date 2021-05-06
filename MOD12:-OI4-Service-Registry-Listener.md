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

The [oi4Lister.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_10_DNS-SD-to-OI4-Service-Registry-Interface/MOD_12_OI4-Service-Registry-listener/oi4Listener.js):

- _setConfig_: Sets the configuration of the module

- _setValidator_: Is used to set the validator; the validator should be set in the main application on [MOD13](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD13-OI4:-Conformity-Validator)

- _start_: Starts the module; it connects with the MQTT-Broker and subscribes the Topic "oi4/+/+/+/+/+/pub/mam/#" to find all new devices on the OI4-MessageBus; register an _event handler_ in the MDNS-Module to be informed by the DNS-SD Queries and to answer for all known devices

- _monitorHealthOfDevices_: It is called once with the _start_-function to create its own MQTT-Client which listens to all Health-Messages. Since all devices are required by the OI4 specification to send a health message every 60 seconds, the status of the devices is checked in this way. If a device does not send a health message within the 60-second interval, it is removed from the list of devices and is no longer advertised via DNS-SD. If a health message is received from a device that does not appear in the device list, it will be requested to publish its master asset model so that it can then also be included in the list

- _buildTXTOfMAM_: It builds TXT records based on a MAM, adds oi4=true as a record, because this is a device connected to the OI4-Message-Bus. It is also a record set for the _DataSetWriterId_, so that this application knows that these records come from it and therefore don't need to be added to the OI4-Message-Bus anymore

The [package.json](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_10_DNS-SD-to-OI4-Service-Registry-Interface/MOD_11_DNS-SD-Listener/package.json):

- Sets the dependencies and is used by NPM to install the required NPM packages