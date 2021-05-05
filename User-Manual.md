- [1. Glossar](#gloss)
- [2. Introduction](#intro)
- [3. Installation](#install)
  - [3.1. Software Requirements](#softReq)
  - [3.2. Installation Process](#installProc)
	- [3.2.1 Downloading Git-Repository](#Git-Repository)

<a name = "gloss"></a>
# 1. Glossar

<a name = "intro"></a>
# 2. Introduction

The goal of the project is to add service discovery functionalities to the existing Oi4-Service-Registry, developed by the OI4-Alliance. To be added features are the registration of devices, which are announced via DNS-SD but also to take the services, which are already registered at the OI4-Service-Registry and announce them to the network using the DNS-SD mechanism. These features is implemented in an application running in a Docker-Container. 

<a name = "install"></a>
# 3. Installation

<a name = "softReq"></a>
## 3.1 Software Requirements
Die Software <a href="https://mosquitto.org/">Mosquitto</a> und <a href="https://openindustry4.com/">OI4-Registry</a> müssen voll funktionsfähig vorab installiert sein. Sind diese Anforderungen erfüllt, so kann mit der weiteren Installation / Einrichtung fortgeführt werden.

<a name = "installProc"></a>
## 3.2. Installation Process

<a name = "Git-Repository"></a>
### 3.2.1 Downloading Git-Repository
Zuerst muss das <a href="https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry">Git-Repository</a> an einem beliebigen Ort heruntergeladen werden. Der Pfad des Ordners bitte merken!
<br><br>

### 3.2.2 Starten von Mosquitto
Befehl: `sudo docker run --net=host --restart always -d --name mqtt eclipse-mosquitto`


Mit dem Befehl können alle Dockercontainer angeschaut werden: `sudo docker ps -a` 



![???](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/Assets/Pictures/User%20Manual/IMG1.PNG)
<br><br>

### 3.2.3 Starten von OI4-Registry
Befehl: `sudo docker run --net=host --restart always -d --name oi4-registry oi4-registry`

Letzteres ist nur ein Beispielname und muss den Umständen entsprechend angepasst werden.


Die OI4-Registry ist unter localhost:5000 (Standardport von der OI4-Registry) zu erreichen.


Mit dem Befehl können alle Dockercontainer angeschaut werden: `sudo docker ps -a` 
<br><br>




### 3.2.4 Starten des Interfaces
Nach einem erfolgreichen Starten des Mosquitto Dockers, muss das Interface gestartet werden. Dazu navigieren Sie in den Ordner **`MOD_10_DNS-SD-to-OI4-Service-Registry-Interface`**. Diese befindet sich im Pfad _`[DownloadPath]/TINF19C-Team-4-Service-Registry/SOURCE/MOD_10_DNS-SD-to-OI4-Service-Registry-Interface`_ wobei [DownloadPath] durch den Pfad ihres Downloadordners für das Git-Repository zu ersetzen ist.


Sobald Sie sich in diesem Ordner befinden überprüfen Sie, ob die Datei _Dockerfile_ exsitiert. Verwenden Sie dazu den Befehl _dir_, um den Inhalt des Ordners anzeigen zu lassen. Falls dies nicht der Fall ist, muss das Git erneut heruntergeladen werden!


Befehl zum Bauen des Dockermages vom Interfaces: `sudo docker build --tag oi4-dns-sd-interface .`


Nach Eingabe des Befehls werden einige Steps ausgeführt. Werden diese alle durchgeführt und wird am Ende die Meldung "Successfully..." augegeben, so wurde das Interface korrekt gestartet.
<br><br>






### 3.2.5 Starten der Test-Application
Nach dem Starten des Interface wird auch die Test-Application gestartet. Diese befindet sich im den Ordner  _[DownloadPath]/TINF19C-Team-4-Service-Registry/SOURCE/MOD_20_Application_ wobei [DownloadPath] durch den Pfad ihres Downloadordners für das Git-Repository zu ersetzen ist.


Sobald Sie sich in diesem Ordner befinden überprüfen Sie, ob die Datei _Dockerfile_ exsitiert. Verwenden Sie dazu den Befehl _dir_, um den Inhalt des Ordners anzeigen zu lassen. Falls dies nicht der Fall ist, muss das Git erneut heruntergeladen werden!


Befehl zum Bauen des Dockermages vom Test-Application: `sudo docker build --tag oi4-dns-sd-test .`


Nach Eingabe des Befehls werden einige Steps ausgeführt. Werden diese alle durchgeführt und wird am Ende die Meldung "Successfully..." augegeben, so wurde die Test-Application korrekt gestartet.
<br><br>


### 3.2.6 Darstellung und Überprüfung der erstellten Docker-Images
Befehl zum Anzeigen aller Images: `sudo docker images`


![???](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/blob/master/Assets/Pictures/User%20Manual/IMG2.PNG)

Bitte überprüfen Sie, ob die zuvor erstellten Docker aufgelistet sind. In der ersten Spalte (REPOSITORY) sollten die Namen **oi4-dns-sd-interface** und **oi4-dns-sd-test** aufgelistet sein.
<br><br>

### 3.2.7 Ausführen der gebauten Dockerimages als Docker-Containers
Befehl zum Ausführen des Docker-Containers (Test): `sudo docker run -d --restart always --net=host --name oi4-dns-sd-test oi4-dns-sd-test`


Auf die Test-Application kann über localhost:8080 erreicht werden. Falls man über eine andere Maschine aufrufen möchte, so muss anstelle von localhost die IP-Adresse des Servers genommen werden.


Befehl zum Ausführen des Docker-Containers (Interface): `sudo docker run -d --restart always --net=host --name oi4-dns-sd-interface oi4-dns-sd-interface`


Um eine Configuartion der einzelnen Docker Containers vorzunehmen, muss folgendes eingefügt werdem **--env [ENV]**.

Befehl zur Umwandlung: `sudo docker run -d --restart always --net=host **--env [ENV]**--name oi4-dns-sd-[name] oi4-dns-sd-[name]`


Dabei wird [name] durch den jeweiligen Dockername der Anwendung ersetzt.


[ENV] wird durch die Enviroment-Variables (Umgebungsvariablen) ersetzt. Hierführ steht folgenden Liste zur Auswahl:

Test Anwendung:
* WEB_INTERFACE_PORT: Port auf dem das Web Interface der Test-Anwendung erreichbar sein soll (Standard 8080)

Gemeinsam:
* MDNS_HOSTPORT: Port, der im SRV-Record einer DNS-SD-Response eingetragen werden soll (Standard 8080)
* MDNS_HOSTIP: IP-Adresse, die im A-Record einer DNS-SD-Response eingetragen werden soll (Standard 192.168.0.1)
* MQTT_HOSTNAME: IP-Addresse oder Hostname des MQTT-Brokers (Standard 'localhost')
* MQTT_PORT: Port auf dem der MQTT-Broker erreichbar ist (Standard 1883)
* OI4_SERIALNUMBER: Serialnumber, die bei der Kommunikation auf dem OI4-Messagebus verwendet werden soll (Standard 'undefined')
* OI4_MODEL: Model, das bei der Kommunikation auf dem OI4-Messagebus verwendet werden soll (Standard 'DNS_SD_INTERFACE')
* OI4_PRODUCTCODE: Productcode, der bei der Kommunikation auf dem OI4-Messagebus verwendet werden soll (Standard 'DNS_SD_INTERFACE')
* OI4_DEVICECLASS: DeviceClass, die bei der Kommunikation auf dem OI4-Messagebus verwendet werden soll (Standard 'Aggregation')
* OI4_URN: URN, die bei der Kommunikation auf dem OI4-Messagebus verwendet werden soll (Standard 'urn:undefined.com')

Nur Schnittstelle:
* REGISTER_DNS_SD_AT_OI4: Legt fest, ob die Schnittstelle das Aufnehmen von DNS-SD-Entries in die OI4-Registry unterstützen soll (Standard true)
* ANNOUNCE_OI4_REGISTERED_SERVICES: Legt fest, ob die Schnittstelle das Bewerben von Einträgen in der OI4-Registry über DNS-SD unterstützen soll (Standard true)

Um einen Wert zu setzen, wird folgende Syntax verwendet [VALUE] wird hierbei durch den Wert erstetzt: `MDNS_HOSTIP="[VALUE]"`

Beispiel: `sudo docker run -d --restart always --net=host --env MDNS_HOSTIP="192.168.0.164" --name oi4-dns-sd-[name] oi4-dns-sd-[name]`

Für mehrere Umgebungsvariablen muss die obige Syntax wiederholt werden: `sudo docker run -d --restart always --net=host --env MDNS_HOSTIP="192.168.0.164" --env MDNS_HOSTPORT="192.168.0.164" --name oi4-dns-sd-[name] oi4-dns-sd-[name]`




<hr>



Dieses Benutzerhandbuch ist auf dem Stand vom 05.05.2021 
