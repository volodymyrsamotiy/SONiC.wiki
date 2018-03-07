# Asymmetric PFC in SONiC
# High Level Design Document
### Rev 0.1

# Table of Contents
  * [List of Tables](#list-of-tables)

  * [Revision](#revision)

  * [About this Manual](#about-this-manual)

  * [Scope](#scope)

  * [Definitions/Abbreviation](#definitionsabbreviation)
 
  * [1 Subsystem Requirements Overview](#1-subsystem-requirements-overview)
    * [1.1 Functional requirements](#11-functional-requirements)
	* [1.2 CLI requirements](#12-cli-requirements)

  * [2 Modules Design](#2-modules-design)
    * [2.1 Config DB](#21-config-db)
    * [2.2 Orchestration Agent](#22-orchestration-agent)
      * [2.2.1 PortsOrch](#221-portsorch)
      * [2.2.2 PfcwdOrch](#222-pfcwdorch)
	* [2.3 CLI](#23-cli)
	  * [2.3.1 PFC utility help output](#231-pfc-utility-help-output)
      * [2.3.2 PFC utility config mode](#232-pfc-utility-config-mode)
	    * [2.3.2.1 Syntax](#2321-syntax)
	    * [2.3.2.2 Alias](#2322-alias)
	  * [2.3.3 PFC utility show mode](#233-pfc-utility-show-mode)
	    * [2.3.3.1 Syntax](#2331-syntax)
	    * [2.3.3.2 Output example](#2332-error-messages)
	    * [2.3.3.3 Alias](#2333-alias)

  * [3 Flows](#3-flows)
	* [3.1 Asymmetric PFC](#31-asymmetric-pfc)

  * [4 Open Questions](#4-open-questions)

# List of Tables
* [Table 1: Revision](#revision)
* [Table 2: Abbreviations](#definitionsabbreviation)
###### Revision
| Rev |     Date    |       Author       | Change Description                |
|:---:|:-----------:|:------------------:|-----------------------------------|
| 0.1 |             | Volodymyr Samotiy  | Initial version                   |

# About this Manual
This document provides general information about the asymmetric PFC feature implementation in SONiC.
# Scope
This document describes the high level design of the Assymetric PFC feature.
# Definitions/Abbreviation
###### Table 2: Abbreviations
| Definitions/Abbreviation | Description                                |
|--------------------------|--------------------------------------------|
| PFC                      | Priority Flow Control               |
| API                      | Application Programmable Interface         |
| SAI                      | Switch Abstraction Interface                |
# 1 Subsystem Requirements Overview
## 1.1 Functional requirements
This section describes the SONiC requirements for asymmetric PFC feature.
- Asymmetric PFC should be per-interface configuration parameter.
- Asymmetric PFC should be disabled by default.
- When asymmetric PFC is disabled, there is no change to standard PFC behavior.
- When asymmetric PFC is enabled, there are following changes to standard PFC behavior:
	- The interface should handle incoming pause frames on all priorities, not just on lossless.
	- The interface should only generate pause frames on priorities that are configured to be lossless.
	- PFC watchdog should account for pause frames on all priorities.
## 1.2 CLI requirements
- User should be able to enable and disable asymmetric PFC mode on the interfaces.
- User should be able to query configured on the interfaces asymmetric PFC mode.

# 2 Modules Design
## 2.1 Config DB
New "pfc_asym" attribute should be added to "PORT" table in order to store asymmetric PFC mode.
```
key                   = PORT            ; Port configuration
; field               = value
pfc_asym              = "on" / "off"    ; Asymmetric PFC mode
...
```
Example of "PORT" table output after adding new "pfc_asym" attribute:
```
127.0.0.1:6379[4]> HGETALL PORT|Ethernet0
1) "speed"
2) "100000"
3) "lanes"
4) "0,1,2,3"
5) "alias"
6) "Ethernet0"
7) "pfc_asym"
8) "on"
```
## 2.2 Orchestration Agent
### 2.2.1 PortsOrch
"PortsOrch" should be updated in order to handle new "pfc_asym" attribute.

After setting of "pfc_asym" attributes "PortsOrch" should restart PFC_WD (if it is started) in order to force PFC_WD to pull the changes of PFC configuration.
Also "PortsOrch" should provide public API to get "pfc_asym" value (it is needed by PFC_WD).


**When "pfc_asym" attribute is set to "on", orchagent should do the following:**
- Set PFC mode attribute to the "SEPARATE" value:
	```
	SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL_MODE = SAI_PORT_PRIORITY_FLOW_CONTROL_MODE_SEPARATE
	```
- Get list of lossless priorities (on which PFC is enabled).
- Set TX PFC attribute to the retrieved list of lossless priorities.
	```
	SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL_TX = <bit_vector>
	```
- Set RX PFC attribute to the list of all priorities.
	```
	SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL_RX = 0xFF
	```


**When "pfc_asym" attribute is set to "off", orchagent should do the following:**
- Set PFC mode attribute to the "COMBINED" value:
	```
	SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL_MODE = SAI_PORT_PRIORITY_FLOW_CONTROL_MODE_COMBINED
	```
- Get list of lossless priorities (on which PFC is enabled for TX).
- Set PFC attribute to the retrieved list of priorities.
	```
	SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL = <bit_vector>
	```
### 2.2.2 PfcwdOrch
"PortsOrch" should be updated in order to handle setting of PFC priorities according to the asymmetric mode (PFC priorities should be set in the same way like it is described in paragraph 2.2.1).
## 2.3 CLI
New "pfc" utility script should be implement in "sonic-utilities" in order to configure and display asymmetric pfc related information.
### 2.3.1 PFC utility help output
```
Usage: pfc [OPTIONS] COMMAND [ARGS]...

  Utility to operate with PFC configuration.

Options:
  --help  Show this message and exit.

Commands:
  config   Set PFC configuration.
  show     Show PFC information.
```
### 2.3.2 PFC utility config mode
#### 2.3.2.1 Syntax
```pfc config asymmetric <on|off> <interface_name>```
#### 2.3.2.2  Alias
Global "config" command should be extended in order to add "pfc" alias to the PFC utility.
```
# config pfc ?
Usage: config pfc [OPTIONS] COMMAND [ARGS]...

  PFC related configuration.

Options:
  --help  Show this message and exit.

Commands:
  asymmetric  Set asymmetric PFC configuration
```
### 2.3.3 PFC utility show mode
#### 2.3.3.1 Syntax
```pfc show asymmetric```
#### 2.3.3.2 Output example
```
# pfc show asymmetric

   Interface    Asymmetric
------------  ------------
  Ethernet0             on
  Ethernet4            off
  ...
```
#### 2.3.3.3  Alias
Global "show" command should be extended in order to add "pfc" alias to the PFC utility.
```
Usage: show pfc [OPTIONS] COMMAND [ARGS]...

  Show PFC related information.

Options:
  -?, -h, --help  Show this message and exit.

Commands:
  asymmetric  Show asymmetric PFC configuration.
```
# 3 Flows
## 3.1 Asymmetric PFC
![](https://github.com/volodymyrsamotiy/SONiC/raw/gh-pages/images/pfc_asym.png)
# 4 Open Questions
- According to requirements asymmetric PFC should enable "PFC_TX" for **ALL** priorities, but should we support setting of different priority lists?
- PFC configuration is port attribute, so current design handles setting of asymmetric PFC via "PortsOrch".
  Should we consider option to set asymmetric PFC via "QosOrch" instead of "PortsOrch"?