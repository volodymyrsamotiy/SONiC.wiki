# Asymmetric PFC test plan

* [Overview](#Overview)
   * [Scope](#Scope)
   * [Testbed](#Testbed)
* [Setup configuration](#Setup%20configuration)
   * [Ansible scripts to setup and run test](#Ansible%20scripts%20to%20setup%20and%20run%20test)
     * [pfc_asym.yml](#pfc_asym.yml)
     * [pfc_wd.yml](#pfc_wd.yml)
* [Test](#Test)
* [Test cases](#Test%20cases)
* [TODO](#TODO)
* [Open questions](#Open%20questions)

## Overview
The purpose is to test functionality of Asymmetric PFC on the SONIC switch DUT, closely resembling production environment.

### Scope
The test is targeting a running SONIC system with fully functioning configuration. The purpose of the test is not to test specific API, but functional testing of Asymmetric PFC on SONIC system.

### Testbed
The test will run on the following testbeds:
* T0

## Setup configuration
No setup pre-configuration is required, test will configure and clean-up all the configuration.
### Ansible scripts to setup and run test
#### pfc_asym.yml
pfc_asym.yml when run with tag “pfc_asym” will do the following:
1. Enable/Disable asymmetric PFC on the DUT interface.
2. Send data traffic through the DUT.
3. Send PFC frames to DUT using pfc_gen.py utility.
4. Verify that DUT handles PFC frames on all queues when asymmetric PFC is enabled.
#### pfc_wd.yml
pfc_wd.yml playbook should be modified in order to allow to run the test using all queues and not only lossless. To do so need to add new optional parameter to pfc_wd playbook for specifying whether to run PFC WD test with enabled asymmetric PFC.

When "asymmetric-pfc" option is specified then pfc_wd.yml should run functional tests second time but with enabled asymmetric PFC and with the storm on all queues.

## Test

## Test cases

### Test case # 1 – Asymmetric PFC
#### Test objective
Verify that PFC frames are handled on all queues when asymmetric PFC is enabled.
#### Test steps
- Choose two PTF ports connected to DUT (PTF_PORT_OUT <-> DUT_PORT_IN; PTF_PORT_IN <-> DUT_PORT_OUT).
- Enable asymmetric PFC on the DUT_PORT_OUT.
- Configure IP from VLAN interface range (e.g. 192.168.0.2) on the PTF_PORT_IN.
- Send data packets from PTF_PORT_OUT to PTF_PORT_IN via DUT ports for all queues.
- Verify that all packets are sent back to PTF via ports on DUT.
- Send PFC frames to DUT_PORT_OUT for all priorities using pfc_gen.py utility on fanout switch.
- Verify that packets are not forwarded anymore on all queues.
- Disable asymmetric PFC on the DUT interface.
### Test case # 2 – PFC Watchdog
#### Test objective
Verify that PFC watchdog works when asymmetric PFC is enabled.
#### Test steps
- Enable asymmetric PFC on the all DUT interfaces.
- Run PFC Watchdog functional tests for all priority queues.
- Verify that PFC watchdog test passed with enabled asymmetric PFC.
- Disable asymmetric PFC on the all DUT interfaces.

## TODO

## Open questions
