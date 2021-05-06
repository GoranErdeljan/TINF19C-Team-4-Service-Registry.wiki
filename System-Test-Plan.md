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
The creation of tests is application based. Three main use cases can be identified, all services in the network are displayed on the test application via the DNS-SD server, the entries are queried on the other side via the mqtt broker and passed on or announced on the OI4 service registry. The respective announcement must correspond to the requirements of the TXT records. Now it must be made sure that these functions run correctly. The announcement over the respective interfaces and the process of the Dns SD server are checked in the logic of the service admission which services may be indicated and which not. The TXT display can also be checked manually which parameters are passed and which could cause problems.



<a name="exe"></a>
# 6. Test execution strategy
[INSERT TEXT]

<a name="set"></a>
# 7. Testing setup
[INSERT TEXT]

<a name="sched"></a>
# 8. Test schedule
[INSERT TEXT]

<a name="plan"></a>
# 9. Test planning
[INSERT TEXT]

<a name="ref"></a>
# 10. References
[SRS TINF19C Service Registry](https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/Software-Requirements-Specification)

<a name="app"></a>
# 11. Appendix
[INSERT TEXT]