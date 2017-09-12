# ECMP and LAG Hash Seed in SONiC
# High Level Design Document
### Rev 0.1

# Table of Contents
  * [List of Tables](#list-of-tables)
  * [Revision](#revision)
  * [About this Manual](#about-this-manual)
  * [Scope](#scope)
  * [Definitions/Abbreviation](#definitionsabbreviation)
 
  * [1 Sub-system Overview](#1-sub-system-overview)
    * [1.1 System Chart](#11-system-chart)
    * [1.2 Modules description](#12-modules-description)
      * [1.2.1 swssconfig](#121-swssconfig)
      * [1.2.2 App DB](#122-app-db)
      * [1.2.3 Orchestration Agent](#123-orchestration-agent)
      * [1.2.4 SAI Redis](#124-sai-redis)
      * [1.2.5 SAI DB](#125-sai-db)
      * [1.2.6 syncd](#126-syncd)
      * [1.2.7 SAI (Redis and Switch)](#127-sai-redis-and-switch)

  * [2 Subsystem Requirements Overview](#2-subsystem-requirements-overview)
    * [2.1 Functional requirements](#21-functional-requirements)

  * [3 Modules Design](#3-modules-design)
    * [3.1 Modules that need to be updated](#31-modules-that-need-to-be-updated)
      * [3.1.1 Swssconfig](#311-swssconfig)
      * [3.1.2 App DB](#312-app-db)
      * [3.1.3 SWSS](#313-swss)
        * [3.1.3.1 Orchestration Agent](#3131-orchestration-agent)
      * [3.1.4 SAI Redis](#314-sai-redis)
      * [3.1.5 SAI DB](#315-sai-db)
      * [3.1.6 Syncd](#316-syncd)
      * [3.1.7 SAI](#317-sai)

  * [4 Flows](#4-flows)
    * [4.1 Set ECMP and LAG Hash Seed](#41-set-ecmp-and-hash-seed)
    * [4.2 Get ECMP and LAG Hash Seed](#41-get-ecmp-and-hash-seed)

  * [5 Open Questions](#5-open-questions)

# List of Tables
* [Table 1: Revision](#revision)
* [Table 2: Abbreviations](#definitionsabbreviation)

###### Revision
| Rev |     Date    |       Author       | Change Description                |
|:---:|:-----------:|:------------------:|-----------------------------------|
| 0.1 |             | Volodymyr Samotiy  | Initial version                   |

# About this Manual
This document provides general information about the ECMP and LAG Hash Seed setting implementation in SONiC.
# Scope
This document describes the high level design of the ECMP and LAG Hash Seed setting.
# Definitions/Abbreviation
###### Table 2: Abbreviations
| Definitions/Abbreviation | Description                                |
|--------------------------|--------------------------------------------|
| API                      | Application Programmable Interface         |
| SAI                      | Swich Abstraction Interface                |
| JSON                     | JavaScript Object Notation                 |

# 1 Sub-system Overview
## 1.1 System Chart
Following diagram describes a top level overview of the SONiC Switch components:
![](https://github.com/Azure/SONiC/blob/gh-pages/images/everflow_hld/system-chart.png)
## 1.2 Modules description
### 1.2.1 swssconfig
Reads prepared json-files with configuration and injects it into App DB.
### 1.2.2 App DB
Located in the Redis DB instance #0 running inside the container "database". Redis DB works with the data in format of key-value tuples, needs no predefined schema and can hold various types of data.
### 1.2.3 Orchestration Agent
This component is running in the "orchagent" docker container and is resdponsible for processing updates of the App DB and do corresponding changes in the SAI DB via SAI Redis.
### 1.2.4 SAI Redis
SAI Redis is an implementation of the SAI API which translates API calls into SAI objects which are stored in the SAI DB.
### 1.2.5 SAI DB
Redis DB instance #1. Holds serialized SAI objects.
### 1.2.6 syncd 
Reads SAI DB data (SAI objects) and performs appropriate calls to Switch SAI.
### 1.2.7 SAI (Redis and Switch)
An unified API which represent the switch state as a set of objects. In SONiC represented in two implementations - SAI DB frontend and ASIC SDK wrapper.
# 2 Subsystem Requirements Overview
## 2.1 Functional requirements
Detailed description of the ECMP and LAG Hash Seed setting is here: [ECMP and LAG Hash Seed](https://github.com/Azure/SONiC/wiki/ECMP-and-LAG-Hash-Seed).

Requirements are listed below.
- User only needs to provide one hash seed value. This value will be used on both, LAG and ECMP, attributes.
- Once the user specifies the seed, it could be picked up and applied when the switch starts or during the run time.
- Current implementation should add "hash_seed" configuration to the AppDB. In the future, once infrastructure is available, it should be migrated to the ConfigDB.

# 3 Modules Design
## 3.1 Modules that need to be updated
### 3.1.1 Swssconfig
No changes required.
### 3.1.2 App DB
No changes required.

### 3.1.3 SWSS
SWSS  should receive notification from the ConfigDB once "hash_seed" value is updated.
### 3.1.3.1 Orchestration Agent
The following changes are required:
- OrchAgent should pick up new value for the "hash_seed" attribute and set it to the HW for ECMP and LAG.
- Following SAI attributes should be used: *SAI_SWITCH_ATTR_ECMP_DEFAULT_HASH_SEED* and *SAI_SWITCH_ATTR_LAG_DEFAULT_HASH_SEED*.
- Logic for the setting of "hash_seed" attribute should be implemented in the *SwitchOrch* class.
### 3.1.4 SAI Redis
No changes required.
### 3.1.5 SAI DB
No changes required.
### 3.1.6 Syncd
No changes required.
### 3.1.7 SAI
No changes required.

# 4 Flows
## 4.1 Set ECMP and LAG Hash Seed
**TODO:** Add flow.
## 4.2 Get ECMP and LAG Hash Seed
No need for Get flow because "hash_seed" value is simply returned from DB.

# 5 Open Questions
1.	How the “hash_seed” value should be set to ConfigDB, should it be set from minigraph or in some other way?
2.	Do we need any changes for testbed tests (add new test or modify existed tests)?

