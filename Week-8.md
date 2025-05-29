repository : ton-staking-v2([v2.5-audit-merge](https://github.com/tokamak-network/ton-staking-v2/tree/v2.5-audit-merge))

![image](https://github.com/user-attachments/assets/ccfb6dda-acb7-467b-a18b-2c038713ef5a)
![image](https://github.com/user-attachments/assets/748c8e09-019d-4d75-95bc-48e59ad74215)

### To-Do List
* [ ] Add a test case for DAOCommittee Contracts(DAOCommittee_V1.sol) [In Progress]
* [ ] Add a test case for SeigManager Contracts(SeigManagerV1.sol) [In Progress]
* [ ] Add a test case for SeigManager Contracts(SeigManagerV1_2.sol) [In Progress]
* [x] Add test cases for AccessibleCommon.sol
* [x] Add test cases for AuthControlL1BridgeRegistry.sol
* [x] Add test cases for AuthControlSeigManager.sol
* [ ] Add a test case for SeigManager Contracts(SeigManagerV1_3.sol) [In Progress, 80%]
* [ ] Improve issue management method
* [ ] Developing test guides([link](https://github.com/MolochVentures/moloch/tree/master/test#readme))

### SeigManagerV1_3

Testing of SeigManager's seigniorage distribution logic is almost complete. Currently, only the seigniorage distribution logic for Layer2 and commission remain.

### Improved test case development with typechain

The study on typechain has been mostly completed, and we plan to utilize it when developing test cases to maximize the advantages of the typescript's system.

### Test case development strategy change

Test case minimization strategy. Rather than developing test cases efficiently, we plan to develop test cases that include only the minimum amount of code necessary to fulfill the test objectives so that the core test logic can be easily understood when reviewing each test case.