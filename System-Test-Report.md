- [1. Scope](#scope)
- [2. Glossar](#gloss)
- [3. Product names and attributes](#prod)
- [4. Test Equipment](#equip)
- [5. Results of Testsiute ](#app)
  - [5.1 Results of Testsiute Testsuit-Adding services found using DNS-SD to the OI4-Registry](#app1)
  - [5.2 Results of Testsuit Testsuit-Ignoring services found using DNS-SD without 'oi4=true'-](#app2)
  - [5.3 Results of Testsuit Testsuit-Announce services found on the OI4-Message-Bus using DNS-SD](#app3)
  - [5.4 Results of Testsuit Testsuit-Configure interface application using environment variables](#app4)
  - [5.4 Results of Testsuit Testsuit-Configure test application using environment variables](#app5)

<a name = "scope"></a>
# 1. Scope
The TCS / TRP (Test Case Specification / Test Report) describes the environment, the preconditions and the actions of a test performed or to be performed. If the test was performed, the results are given. Test Case Specification / Test Reports are referenced by System Integration Plans/Reports (SIP/SIR), by System Test Plans/Reports (STP/STR) and by System Validation Plans/Reports (SVP/SVR).

<a name = "gloss"></a>
# 2. Glossar
[INSERT TEXT]

<a name = "prod"></a>
# 3. Product names and attributes
The following test objects must be verified:


| Ref.ID | Produktnummer | Produktname | Produktbeschreibung |
| ----- | ---- | --------------- | ---------------- | 
| 1 | Build v1.0 | DNS-SD (Domain Name service - Service Discovery) to OI4-Service-Registry (Open Industry 4.0) Interface | Listens to DNS SD records on the network and registers them with the OI4 service registry using an MQTT-Broker.  |
| 2 | Build v1.0 | Test Application | The test application registers all open entries in the network via the DNS SD server |

<a name = "equip"></a>
# 4. Test Equipment
The following equipment must be available for testing:
+ Linux Linux operating system 
+ Docker application 
+ The installed interfaces and the installed main application as described in the user manual.[User-Manual-3.Installation](#https://github.com/GoranErdeljan/TINF19C-Team-4-Service-Registry/wiki/User-Manual#install)

<a name = "app"></a>
# 5 Results of Testsiute 
<a name = "app1"></a>
# 5.1 Results of Testsuit Testsuit-Adding services found using DNS-SD to the OI4-Registry

| Testcase ID: | Adding services found using DNS-SD to the OI4-Registry |
| ----- | ---- | 
| Req.-ID: | LF30/Registering Services at the OI4-Registry , LF40/Listening to Services registered at the OI4-Service-Registry |

**Test steps:**

| Step | Action | result |
| ----- | ---- | ---- |
|  | |  |
<a name = "app2"></a>
# 5.2 Results of Testsuit Testsuit-Ignoring services found using DNS-SD without 'oi4=true'-TXTRecords
| Testcase ID: | Ignoring services found using DNS-SD without 'oi4=true'-TXTRecords |
| ----- | ---- | 
| Req.-ID: | LF20/Listening to DNS-SD Entries |

**Test steps:**

| Step | Action | result |
| ----- | ---- | ---- |
|  | |  |
<a name = "app3"></a>
# 5.3 Results of Testsuit Testsuit-Announce services found on the OI4-Message-Bus using DNS-SD
| Testcase ID: | Announce services found on the OI4-Message-Bus using DNS-SD |
| ----- | ---- | 
| Req.-ID: | LF30/Registering Services at the OI4-Registry , LF40/Listening to Services registered at the OI4-Service-Registry |

**Test steps:**

| Step | Action | result |
| ----- | ---- | ---- |
|  | |  |
<a name = "app4"></a>
# 5.4 Results of Testsuit Testsuit-Configure interface application using environment variables
| Testcase ID: | Configure interface application using environment variables |
| ----- | ---- | 
| Req.-ID: | LF30/Registering Services at the OI4-Registry , LF40/Listening to Services registered at the OI4-Service-Registry |

**Test steps:**

| Step | Action | result |
| ----- | ---- | ---- |
|  | |  |
<a name = "app5"></a>
# 5.5 Results of Testsuit Testsuit-Configure test application using environment variables
| Testcase ID: | Configure test application using environment variables |
| ----- | ---- | 
| Req.-ID: | LF30/Registering Services at the OI4-Registry , LF40/Listening to Services registered at the OI4-Service-Registry |

**Test steps:**

| Step | Action | result |
| ----- | ---- | ---- |
|  | |  |
