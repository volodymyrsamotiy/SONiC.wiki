# Test plan for VNET remove flows
Current VNET test [vnet_vxlan.yml](https://github.com/Azure/sonic-mgmt/blob/master/ansible/roles/test/tasks/vnet_vxlan.yml) should be extended with remove flows testing. Probably we don't need to introduce new VNET configuration and it is possible to re-use already present configuration. The idea is to to add some "remove" checks to the playbook just after PTF test section. So, we can remove all previously applied VNET config one by one and do some checks.

### VxLAN/VNET configuration clean-up
Add clean-up section to the end of [vnet_vxlan.yml](https://github.com/Azure/sonic-mgmt/blob/master/ansible/roles/test/tasks/vnet_vxlan.yml) playbook in order to remove all previously applied configuration after the test or in case of failure.

### VNET remove
- Verify “VNET remove” flow if there are some VNET routes. Error message "Routes are still present" should be printed to the log.
- Verify VNET can be removed correctly.

### VNET interface remove
- Verify prefix can be removed from VNET interface.
- Verify another prefix can be added for VNET interface after remove.
- Verify VNET interface can be removed correctly.
- Verify same new regular interface (not added to VNET) can be created after remove.

### VNET route remove
- Verify VNET route can be removed correctly. There are already different types of VNET routes used by the test so different cases will be covered.

