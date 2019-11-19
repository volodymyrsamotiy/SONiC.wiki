### Why it is needed
With the current implementation CRM test may fail if resources are dynamically used/freed during the test. For example, during test execution FDB entries could be learned/aged and it may cause dynamic change of CRM counters. Since some/all resources share same memory in such cases other resources would be affected as well.

**Note:** It can only happen with the ```available``` counters since ```used``` counters are totally separated and only ```available``` can be affected by adding/removing some other resources due to sharing same memory. ```used``` is controlled by SONiC and ```available``` is retrieved from HW via SAI.

So the test should be improved in a way so any dynamic changes to the CRM counters don't affect verification logic.

### Test steps
1. Get ```used``` and ```available``` counters
2. Add resource
3. Get new ```used``` and ```available``` counters
3. Verify ```used``` counter was incremented: ```new_used - old_used = 1```
4. Verify ```available``` counter was decremented: ```old_available - new_available >= 1```
5. Remove resource
6. Get new ```used``` and ```available``` counters
7. Verify ```used``` counter was decremented: ```new_used - old_used = 0```
8. Verify ```available``` counter was incremented: ```old_available - new_available 0```

### Possible flows

#### Create flow 1 - PASS
1. Get ```available``` value
2. Add test resource
3. Get new ```available``` value
4. Verify ```old_available - new_available >= 1```

#### Create flow 2 - PASS
1. Get ```available``` value
2. Add test resource
3. Add some other resource(s)
4. Get new ```available``` value
5. Verify ```old_available - new_available >= 1```

#### Create flow 3 - PASS
1. Get ```available``` value
2. Add some other resource(s)
3. Add test resource
4. Remove some other resource(s)
5. Get new ```available``` value
6. Verify ```old_available - new_available >= 1```

#### Create flow 3 - PASS
1. Get ```available``` value
2. Add some other resource(s)
3. Add test resource
5. Get new ```available``` value
6. Remove some other resource(s)
7. Verify ```old_available - new_available >= 1```

#### Create flow 4 - FAIL
1. Add some other resource(s)
2. Get ```available``` value
3. Remove some other resource(s)
3. Add test resource
4. Get new ```available``` value
5. Verify ```old_available - new_available >= 1```

Fails because ```old_available``` counter becomes lesser than ```new_available``` but we expect it to be grater since we add some resource and available must be decreased.

#### Remove flow 1 - PASS
1. Get new ```available``` value
2. Add some other resource(s)