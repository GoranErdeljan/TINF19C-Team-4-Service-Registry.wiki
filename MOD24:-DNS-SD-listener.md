### Created by Benedict Wetzel

- [1. Introduction](#intro)
- [2. Requirements](#req)
- [3. Prerequisits](#prereq)
- [4. Dependecies](#dep)
- [5. Technical Overview](#tech)


<a name="intro"></a>
# 1. Introduction
This module can be used to listen to any new DNS-SD-Entries on the network. It is a sub-module of [MOD20](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/MOD20:-Test-Application).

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
- [mafintosh / multicast-dns v7.2.2](https://github.com/mafintosh/multicast-dns)

<a name="tech"></a>
# 5. Technical overview
This module uses mDNS-Queries and Responses to discover services on the network. To do this it uses the DNS-SD-Mechanism.
## 5.1 [dnssdListener.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_20_Test-Application/MOD_24_DNS-SD-listener/dnssdListener.js)
This file contains all functionality of the module. It exports the functions _start_ and _addCallback_ and depends on the multicast-dns NPM package. 
| Function | Description |
| -- | -- |
| _start_ | This function starts the module. It registers a function to be called every thirty seconds that sends a mDNS-Query to request any available DNS-SD-Entries from all devices on the network. For each mDNS-Response all registered callbacks are called. |
| _addCallback_ | Adds a function to the list of callbacks. |

## 5.2 [package.json](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_20_Test-Application/MOD_24_DNS-SD-listener/package.json)
Sets the dependencies and is used by NPM to install the required NPM packages