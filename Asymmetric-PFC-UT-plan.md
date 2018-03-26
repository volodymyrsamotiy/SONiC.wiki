# Asymmetric PFC UT plan

* [Overview](#Overview)
   * [Scope](#Scope)
   * [Testbed](#Testbed)
* [Setup configuration](#Setup%20configuration)
* [Test](#Test)
* [Test cases](#Test%20cases)
* [TODO](#TODO)
* [Open questions](#Open%20questions)

## Overview
The purpose of the test is to test specific APIs for asymmetric PFC on SONIC system.

### Scope
The test is targeting an environment with configured virtual switch. The purpose of the test is not to test functionality but specific APIs for asymmetric PFC on SONIC system.

### Testbed
The test will run on the virtual switch.

## Setup configuration
No setup pre-configuration is required, test will configure and clean-up all the configuration.

## Test

## Test cases

### Test case # 1 – Asymmetric PFC mode 
#### Test objective
Verify asymmetric PFC mode.
#### Test steps
* Get configured  for *"Ethernet0"* interface PFC value from the ASIC DB.
* Set asymmetric PFC mode to *"on"* for *"Ethernet0"* interface using following CLI command:
*"config interface pfc asymmetric on Ethernet0"*.
* Get PFC mode and Rx/Tx values for *"Ethernet0"* interface from ASIC DB.
* Verify that PFC mode is set to *"SEPARATE"* value on *"Ethernet0"* interface.
* Verify that PFC Rx  value is set to 0xFF value on *"Ethernet0"* interface.
* Verify that PFC Tx  value is set to old PFC value on *"Ethernet0"* interface.
* Set asymmetric PFC mode to *"off"* for *"Ethernet0"* interface using following CLI command:
*"config interface pfc asymmetric off Ethernet0"*.
* Get PFC mode and Rx/Tx values for *"Ethernet0"* interface from ASIC DB.
* Verify that PFC mode is set to *"COMBINED"* value on *"Ethernet0"* interface.
* Verify that PFC value is set to old PFC value on *"Ethernet0"* interface.

## TODO

## Open questions
