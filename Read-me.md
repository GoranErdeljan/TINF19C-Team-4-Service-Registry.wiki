# TINF19C-Team-4-Service-Registry

! [Logo] (Assets / Pictures / Logo.png)

### Herzlich willkommen!

Die bevorstehende Service-Registry wurde mit dem Ziel entwickelt, eine vorhandene Software zu verbessern und zu erweitern, die ursprünglich vom vorherigen Kurs entwickelt wurde. 

## Mitwirkende
- [Daniel Baumann] (https://github.com/DanielErich)
- [Tim Diehl] (https://github.com/timthom5) († exmatrikuliert)
- [Goran Erdeljan] (https://github.com/GoranErdeljan)
- [Serdar Ilhan] (https://github.com/serdarilhan)
- [Benedict Wetzel] (https://github.com/wetzelbe) 

## Über das Projekt

Ein Asset im Sinne von Industrie 4.0 kann sowohl ein einzelnes Gerät als auch eine von Docker gehostete Anwendung sein. 
In beiden Fällen muss es eine Möglichkeit geben, die angebotenen Funktionen über einen Diensterkennungsmechanismus anzukündigen. Ein geeigneter Mechanismus hierfür ist DNS-SD. Das System wird die Funktionen von DNS-SD und der bereits vorhandenen Service-Registry kombinieren, die von der OI4-Alliance entwickelt wurde.

Die Open Industry 4.0 Alliance ist eine Zusammenarbeit mehrerer Unternehmen, deren Ziel es ist, die Unternehmen zu verbinden und Empfehlungen zu veröffentlichen, über die die Unternehmen bessere Entscheidungen in Bezug auf Industrie 4.0 treffen können. Eine Dienstregistrierung ist eine Anwendung, die eine Liste der verfügbaren Dienste im Netzwerk bietet. <br>
Es ermöglicht Benutzern und anderen Anwendungen, einen Dienst zu finden, der ihren Anforderungen entspricht. <br>
Daher muss ein Dienstregister auch Daten über die Fähigkeiten des Dienstes enthalten.
Die zu entwickelnde Anwendung muss es ermöglichen, einerseits den DNS-SD-Mechanismus zu verwenden, um Dienste zu erkennen, die der Dienstregistrierung noch nicht bekannt sind, und andererseits die bereits bekannten Dienste über DNS-SD in anzukündigen das Netzwerk. <br>

Die neue Schnittstelle muss implementiert und in ein Beispielprojekt unter Linux integriert werden. Die Schnittstelle muss genau wie die bereitgestellte Dienstregistrierung in einer Docker-Umgebung ausgeführt werden. Die Docker-Umgebung enthält auch einen MQTT-Broker, der den OI4-MessageBus hostet.

Darüber hinaus müssen Testanwendungen vorhanden sein, die auch in Docker Containers ausgeführt werden. Diese Testanwendungen müssen in der Lage sein, die über das Netzwerk angekündigten Dienste über eine einfache GUI aufzulisten. Die entwickelten Anwendungen sollen in Form eines OpenSource-Projekts öffentlich zugänglich gemacht werden.