repository : ton-staking-v2([v2.5-audit-merge](https://github.com/tokamak-network/ton-staking-v2/tree/v2.5-audit-merge))

![image](https://github.com/user-attachments/assets/21ff95f4-7c0a-45cf-9dad-557b32dc4e88)

### To-Do List
* [ ] Add a test case for DAOCommittee Contracts(DAOCommittee_V1.sol) [In Progress]
* [ ] Add a test case for SeigManager Contracts(SeigManagerV1.sol) [In Progress]
* [ ] Add a test case for SeigManager Contracts(SeigManagerV1_2.sol) [In Progress]
* [ ] Add a test case for SeigManager Contracts(SeigManagerV1_3.sol) [In Progress]
* [ ] Improve issue management method
* [ ] Developing test guides([link](https://github.com/MolochVentures/moloch/tree/master/test#readme))

### Configure a test environment for SeigManager

SeigManager is one of the most important part of Tokamak Network ecosystem. I've been writing test cases for it since this week, and I'm currently developing mock contracts and designing unit test scenarios to test the seigniorage distribution logic with as much flexibility as possible.

Some of the logic for SeigManager has been tested, and I'm working on unit tests for the updateSeigniorage method.