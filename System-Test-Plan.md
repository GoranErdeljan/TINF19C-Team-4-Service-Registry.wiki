Table of Contents

- [1. Scope](#scope)
- [2. Glossary](#gloss)
- [3. Product names and attributes](#prodName)
- [4. Features](#feat)
- [5. Test preparation strategy](#prep)
- [6. Test execution strategy](#exe)
- [7. Testing setup](#set)
- [8. Test schedule](#sched)
- [9. Test planning](#plan)
- [10. References](#ref)
- [11. Appendix](#app)


<a name="scope"></a>
# 1. Scope
The STP (System Test Plan) specifies the test strategy and test planning. It references tests to be performed to verify the accordance of the demanded features given by the SRS (System Requirements Specification) to the implemented features. The document derived from the STP is the STR (System Test Report) where additionally the results are given.

<a name="gloss"></a>
# 2. Glossary
[INSERT TEXT]

<a name="prod"></a>
# 3. Product names and attributes
The following requirements must be verified. This table shows the test coverage between functionality and test suites or test cases
| Ref.ID | Produktnummer | Produktname | Produktbeschreibung |
| ----- | ---- | --------------- | ---------------- | 
| 1 | Build v1.0 | DNS-SD to OI4-Service-Registry Interface | Listens to DNS SD records on the network and registers them with the OI4 service registry using an mqtt-broker.  |
| 2 | Build v1.0 | Test Application | The test application registers all open entries in the network via the DNS SD server |


<a name="feat"></a>
# 4. Features
The following requirements must be checked. This table shows the test coverage between functions and test suites or test cases.
| Req.ID | Funktionalität | Testsuit |
| --------- | ------------- | --------------- | 
| LF10/Running in Docker | The Application has to be able to run in the context of a Docker Container for all functions to work properly. The instructions to build and configure such a container shall be included in the User documentation | Testsuit-1 |   
| LF20/Listening to DNS-SD Entries | The Main Docker application should listen to any upcoming DNS-SD Services. It should then decide, whether the entries are from services, which need to be published to the OI4-Service Registry | Testsuit-2 |  
| LF30/Registering Services at the OI4-Registry | The data that is collected from the DNS-SD entries should be taken and published on the OI4-MessageBus. Published messages have to fulfill the specifications put up by the OI4-Alliance | Testsuit-3 |
| LF40/Listening to Services registered at the OI4-Service-Registry | The main Docker application shall listen to any changes in the services registered at the OI4-Service-Registry. When there are new services registered it shall announce them to the network via DNS-SD. In this case, the service is entered in the OI4 service registry | Testsuit-4 | 


  
<a name="prep"></a>
# 5. Test preparation strategy
The creation of tests is application-based. Two main use cases can be identified, service can be made discoverable via dns-sd or via the mqtt-broker. The interface allows this via both ways. If a device is looking for a service this can be done via dns-sd or via mqtt. It must be tested to find the service via both ways and to search for the services via both ways as well. This testing can be done via the test application, which also works on both principles.There, the search and finding of services can be manually checked and tested in both ways. These are output in TXT records or in the specifications of the OI4 measurement bus.



<a name="exe"></a>
# 6. Test execution strategy
Since this is a further development of an already existing software, a complete test is not required, but still useful. The test should be divided into the following phases:
1. locating or registering a service via DNS-SD.
2. locating/registering a service via OI4 message bus (Mqtt broker).
3. The TXT records and the specifications of the OI4 message bus must be tested for correctness.

These test cases are performed via the test application.


<a name="set"></a>
# 7. Testing setup
[INSERT TEXT]

<a name="sched"></a>
# 8. Test schedule and budget
| Testsuit | Beginn | End |
| --------- | ------------- | --------------- |
| Running in Docker | | |
| Listening to DNS-SD Entries |||
| Registering Services at the OI4-Registry |||
| Listening to Services registered at the OI4-Service-Registry |||

No budget is required for testing.

<a name="plan"></a>
# 9. Test planning
| Testsuit | Testplan creator | Testplan Reviewer | Tester |
| --------- | ------------- | --------------- | ------- |
| Testsuit-1 | Serdar Ilhan | Serdar Ilhan | Serdar Ilhan |
| Testsuit-2 | Serdar Ilhan | Serdar Ilhan | Serdar Ilhan |
| Testsuit-3 | Serdar Ilhan | Serdar Ilhan | Serdar Ilhan |
| Testsuit-4 | Serdar Ilhan | Serdar Ilhan | Serdar Ilhan |


<a name="ref"></a>
# 10. References
[SRS TINF19C Service Registry](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification)

<a name="app"></a>
# 11. Appendix
[INSERT TEXT]