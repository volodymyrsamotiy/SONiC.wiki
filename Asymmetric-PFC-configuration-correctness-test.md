# Asymmetric PFC configuration correctness test

* [Overview](#Overview)
   * [Scope](#Scope)
   * [Testbed](#Testbed)
* [Setup configuration](#Setup%20configuration)
   * [Ansible scripts to setup and run test](#Ansible%20scripts%20to%20setup%20and%20run%20test)
     * [pfc_asym.yml](#pfc_asym.yml)
* [Test](#Test)
* [Test cases](#Test%20cases)

## Overview
The purpose is to test configuration correctness for Asymmetric PFC feature on the SONIC switch DUT, closely resembling production environment.

### Scope
The test is targeting a running SONIC system with fully functioning configuration. The purpose of the test is not to test specific API, but Asymmetric PFC configuration correctness on SONIC system.

### Testbed
The test will run on the following testbeds:
* T0

## Setup configuration
No setup pre-configuration is required, test will configure and clean-up all the configuration.
### Ansible scripts to setup and run test
#### pfc_asym.yml
Test for Asymmetric PFC feature is already implemented in the pfc_asym.yml playbook. This playbook should be extended in order to include configuration correctness checks after each Asymmetric PFC mode change.


## Test
The main idea is to check ASIC_DB for the specific SAI attributes after each Asymmetric PFC mode change.
SAI attributes are listed below:
- SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL
- SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL_MODE
- SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL_RX
- SAI_PORT_ATTR_PRIORITY_FLOW_CONTROL_TX

SAI attributes stores PFC values like a bit vector, so first test should calculated bitmask for each PFC mode according to configure "lossless" priorities:
- Symmetric PFC bitmask
- Asymmetric PFC Rx bitmask
- Asymmetric PFC Tx bitmask

## Test cases

### Test case # 1 – Asymmetric PFC
#### Test objective
Verify that Asymmetric PFC configuration is correct after changing a mode.
#### Test steps
- Calculate PFC bitmasks for the each PFC mode in order to get expected values
- Verify default configuration when Asymmetric PFC is disabled
- Run "asym pfc off" traffic test cases (Already implemented).
- Enable Asymmetric PFC for test ports (Already implemented)
- Verify Asymmetric PFC configuration is set correctly
- Run "asym pfc on" traffic test cases (Already implemented)
- Disable Asymmetric PFC for test ports (Already implemented)
- Verify Asymmetric PFC configuration restored correctly
