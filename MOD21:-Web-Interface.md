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
## 5.1 wwroot
This folder contains all files of the frontend
| File | Description |
| -- | -- |
| css/styles.css |  |
| js/scripts.js |  |
| js/jquery-3.6.0.js | |
| index.html | |

## 5.2 [webInterface.js](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_20_Test-Application/MOD_21_Web-Interface/webInterface.js)
The webInterface.js file contains the backend of the Web-Interface. It uses the expressjs NPM package to start a web-server that listens to HTTP-Requests on a port specified in the configuration of the module.
| Function | Description |
| -- | -- |
| _setConfig_ | Set the configuration of the module |
| _start_ | Starts the Webserver to answer requests; serve-static used to provide the static files of the frontend |
| _setInterval_ | Used to check every 10 seconds whether DNS-SD entries are expired and to remove them in that case |
| _addDNS_SDEntries_ | Adds DNS-SD Entries to the list |

## 5.3 [package.json](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/SOURCE/MOD_20_Test-Application/MOD_21_Web-Interface/package.json)
Sets the dependencies and is used by NPM to install the required NPM packages.