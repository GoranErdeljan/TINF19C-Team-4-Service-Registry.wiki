### Created by Benedict Wetzel

- [1. Introduction](#intro)
- [2. Requirements](#req)
- [3. Prerequisits](#prereq)
- [4. Dependecies](#dep)
- [5. Technical Overview](#tech)


<a name="intro"></a>
# 1. Introduction
This module can be used to publish information about the service on the MQTT-Broker and by doing so register it at the OI4-Service-Registry.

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
This module has the functionality to publish information about the service on the MQTT-Broker. It is able to listen to requests that concern the service and answer them respectively.
## 5.1 [registeratOI4.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_20_Test-Application/MOD_23_Register-itself-at-the-OI4-Service-Registry/registeratOI4.js)
This file contains all functionality of the module. It depends on the mqttjs NPM package.
| Function | Description |
| -- | -- |
| _setConfig_ | Sets the configuration of this module. Should be called before _start_. |
| _start_ | This function starts the module. It subscribes to the topic on the MQTT-Broker, where all messages concerning this service are published. It then registers a ebent handler that listens to those messages and replies to them using the following functions. It also publishes Health-Messages every sixty seconds, as specified by the OI4.  |
| _pubHealth_ | This function is used to publish responses to Health-requests concerning the service on the MQTT-Broker |
| _pubProfile_ | This function is used to publish responses to Profile-requests concerning the service on the MQTT-Broker |
| _pubLicense_ | This function is used to publish responses to License-requests concerning the service on the MQTT-Broker |
| _pubLicenseText_ | This function is used to publish responses to LicenseText-requests concerning the service on the MQTT-Broker |
| _pubConfig_ | This function is used to publish responses to Config-requests concerning the service on the MQTT-Broker |
| _pubPublicationList_ | This function is used to publish responses to PublicationList-requests concerning the service on the MQTT-Broker |
| _buildmammessage_ | Builds the payload of the message which is used to publish the Master-Asset-Model of the service on the MQTT-Broker |
| _buildmsg_ | Builds an OI4 compliant message which can then be published on the MQTT-Broker. |

## 5.2 [package.json](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_20_Test-Application/MOD_23_Register-itself-at-the-OI4-Service-Registry/package.json)
Sets the dependencies and is used by NPM to install the required NPM packages.