### Created by Benedict Wetzel

- [1. Introduction](#intro)
- [2. Requirements](#req)
- [3. Prerequisits](#prereq)
- [4. Dependencies](#dep)
- [5. Technical Overview](#tech)


<a name="intro"></a>
# 1. Introduction
This module announces the service using the DNS-SD-Mechanism. It is a sub-module of [MOD20](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD20:-Test-Application).

<a name="req"></a>
# 2. Requirements
The following requirements are covered by this module:
- [LF30](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification#43-lf30-registering-services-at-the-oi4-registry)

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
- [mafintosh / multicast-dns v7.2.2](https://github.com/mafintosh/multicast-dns)

<a name="tech"></a>
# 5. Technical overview
## 5.1 [announceService.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_20_Test-Application/MOD_22_Announce_Service_via_DNS-SD/announceService.js)
This file uses the multicast-dns NPM package to respond to mDNS-Queries used by the DNS-SD-Mechanism with a mDNS-Response that contains the Master-Asset-Model as TXT-Records and the IP-Address of the service as specified in the configuration of the module.
| Function | Description |
| -- | -- |
| _setConfig_ | Sets the configuration of the module; should be called before the _start_-function |
| _start_ | Passes the Master-Asset-Model to the module and registers an event handler that is called when a DNS-SD-Query is received. The event handler checks whether the application was requested and sends a mDNS-Response containing the DNS-SD-Entry with the Master-Asset-Model of the service as TXT-Records with the additional "oi4=true" record. |

## 5.2 [package.json](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_20_Test-Application/MOD_22_Announce_Service_via_DNS-SD/package.json)
Sets the dependencies and is used by NPM to install the required NPM packages