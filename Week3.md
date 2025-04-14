repository : ton-staking-v2([v2.5-audit-merge](https://github.com/tokamak-network/ton-staking-v2/tree/v2.5-audit-merge))

### To-Do List

* [x] Change `hardhat.config.ts` to support multiple networks
* [x] Change to read API KEYs, etc. from the `.env` file
* [ ] Add a test case for CandidateAddon Contracts(CandidateAddOnProxy, CandidateAddOnStorage.sol, CandidateAddOnStorage1.sol, CandidateAddOnV1_1.sol)
* [ ] Add a test case for DAOCommittee Contracts(DAOCommittee_V1.sol)
* [ ] Organizing coding conventions for test cases

### Findings

#### Unnecessary validation during registration of Rollup Config

There is an issue with `optimismPortal` double checking if the address is `address(0)`.

```
} else if (_type == 2) {
    address portal_ = IOptimismSystemConfig(rollupConfig).optimismPortal();
    if (portal_ != address(0)) {
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/L1BridgeRegistryV1_1.sol#L413

```
if (_type == 2) {
    address portal_ = IOptimismSystemConfig(rollupConfig).optimismPortal();
    if (portal_ == address(0)) revert PortalError();
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/L1BridgeRegistryV1_1.sol#L383