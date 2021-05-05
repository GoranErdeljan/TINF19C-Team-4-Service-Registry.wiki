- [1. Glossar](#gloss)
- [2. Introduction](#intro)
- [3. Installation](#install)
  - [3.1. Software Requirements](#softReq)
  - [3.2. Installation Process](#installProc)

<a name = "gloss"></a>
# 1. Glossar

<a name = "intro"></a>
# 2. Introduction

The goal of the project is to add service discovery functionalities to the existing Oi4-Service-Registry, developed by the OI4-Alliance. To be added features are the registration of devices, which are announced via DNS-SD but also to take the services, which are already registered at the OI4-Service-Registry and announce them to the network using the DNS-SD mechanism. These features is implemented in an application running in a Docker-Container. 

<a name = "install"></a>
# 3. Installation

<a name = "softReq"></a>
## 3.1. Software Requirements
Die Software <a href="https://mosquitto.org/">Mosquitto</a> und <a href="https://openindustry4.com/">OI4-Registry</a> müssen voll funktionsfähig vorab installiert sein. Sind diese Anforderungen erfüllt, so kann mit der weiteren Installation vorgeführt werden.

<a name = "installProc"></a>
## 3.2. Installation Process

Zuerst muss das <a href="https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry">Git-Repository</a> heruntergeladen werden. 
<br>
Starten von Mosquitto:
<br>
 Befehl: _sudo docker run --net=host --restart always -d --name mqtt eclipse-mosquitto_

Für die Installation werden folgende Befehle benötigt: 



