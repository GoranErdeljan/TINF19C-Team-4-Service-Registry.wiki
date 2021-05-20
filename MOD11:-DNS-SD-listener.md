### Created by Benedict Wetzel

- [1. Introduction](#intro)
- [2. Requirements](#req)
- [3. Prerequisits](#prereq)
- [4. Dependencies](#dep)
- [5. Technical Overview](#tech)


<a name="intro"></a>
# 1. Introduction
The module searches for DNS-SD entries in the network and publishes their information at the MQTT-Broker so that they are registered at the OI4-Registry. To register a device at the OI4-registry, the Master-Asset-Model of the device is published on the MQTT-Broker.
This module is a sub-module of [MOD10](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD10:-DNS-SD-to-OI4-Service-Registry-Interface), which is the main interface between the mDNS based service-discovery with DNS-SD and the MQTT based specifications used by the OI4.

<a name="req"></a>
# 2. Requirements
The following requirements are covered by this module:
- [LF10](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification#41-lf10-running-in-docker)


<a name="prereq"></a>
# 3. Prerequisites
In order to use this module the following prerequisites should be met:

* The developer should have a working computer that can access the internet
* The developer should use a _Linux-based Operating-System_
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
This module is used to listen to DNS-SD services that might be announced in the Network and publish their information on the MQTT-Broker. To do so, it is needed to add a callback through the dnssdListener file, that calls the addDevice function of the addToRegistry file. In this callback you can use MOD13 to validate the TXT-Records and call addDevice accordingly. MOD13 can also be used to build the Master-Asset-Model, that is required by addDevice, from the TXT-Records.

## 5.1 [dnssdListener.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_10_DNS-SD-to-OI4-Service-Registry-Interface/MOD_11_DNS-SD-Listener/dnssdListener.js)
This file handles discovery of DNS-SD services. To do that it sends a mDNS-Query requesting information on any services every 30 seconds. It also has functionalities to add callbacks that are called for every discovered service. It depends on the NPM package _mqttjs_.
| Function | Description |
| -- | -- |
| _start_ | This function is used to start the module. It registers a function to be called at an intervall of 30 seconds. That function sends a mDNS-Query requesting information on any services. For each service that is found, the registered callbacks are called. |
| _addCallback_ | Register a function as a callback |

## 5.2 [addToRegistry.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_10_DNS-SD-to-OI4-Service-Registry-Interface/MOD_11_DNS-SD-Listener/addtoRegistry.js)
This file handles registering services at the OI4-Registry by publishing their information on the MQTT-Broker. It also simulates Health, MAM and Profile-messages for those services. Added to that it publishes information about the application itself and sends Health, Profile, License, LicenseText, Config and PublicationList-messages for the application. This file depends on the NPM package multicast-dns.
| Function | Description |
| -- | -- |
| _setConfig_ | Set the configuration of this module |
| _start_ | Starts the module. If the configuration needs to be changed, _setConfig_ must be called before _start_. Subscribes to all topics concerning this Application at the MQTT-Broker and registers a Handler function for messages on the MQTT-Broker that responds to those messages |
| _addDevice_ | Adds a new device, for which information should be published an the MQTT-Broker and therefore be added to the OI4-Registry |
| _pubHealth_ | This function is used to publish responses to Health-requests concerning the interface itself on the MQTT-Broker |
| _pubProfile_ | This function is used to publish responses to Profile-requests concerning the interface itself on the MQTT-Broker |
| _pubLicense_ | This function is used to publish responses to License-requests concerning the interface itself on the MQTT-Broker |
| _pubLicenseText_ | This function is used to publish responses to LicenseText-requests concerning the interface itself on the MQTT-Broker |
| _pubConfig_ | This function is used to publish responses to Config-requests concerning the interface itself on the MQTT-Broker |
| _pubPublicationList_ | This function is used to publish responses to PublicationList-requests concerning the interface itself on the MQTT-Broker |
| _buildmammessage_ | Builds the payload of the message which is used to publish the Master-Asset-Model |
| _buildmsg_ | Builds an OI4 compliant message which can be published on the MQTT-Broker |

## 5.3 [package.json](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_10_DNS-SD-to-OI4-Service-Registry-Interface/MOD_11_DNS-SD-Listener/package.json)
Sets the dependencies and is used by NPM to install the required NPM packages