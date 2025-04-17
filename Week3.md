repository : ton-staking-v2([v2.5-audit-merge](https://github.com/tokamak-network/ton-staking-v2/tree/v2.5-audit-merge))

<img width="777" alt="image" src="https://github.com/user-attachments/assets/b934258a-1e8c-4f25-ba2b-9568f1a47a67" />

### To-Do List

* [x] Change `hardhat.config.ts` to support multiple networks
 - `hardhat test` 또는 `hardhat coverage` 명령어를 사용할 때는 `defaultNetwork`를 `hardhat`으로 설정하고, `process.env.NETWORK`에 설정된 네트워크의 RPC 주소에서 fork하는 형태로 변경
* [x] Change to read API KEYs, etc. from the `.env` file
* [ ] Add a test case for CandidateAddon Contracts(CandidateAddOnProxy, CandidateAddOnStorage.sol, CandidateAddOnStorage1.sol, CandidateAddOnV1_1.sol) [In Progress]
* [ ] Add a test case for DAOCommittee Contracts(DAOCommittee_V1.sol)
* [x] Organizing coding conventions for test cases

### Findings

#### Unnecessary validation during registration of Rollup Config #01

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

#### Unnecessary validation during registration of Rollup Config #02

There is an issue with `l1StandardBridge` double checking if the address is `address(0)`.

```
if (l1Bridge_ != address(0)) {
    if (_type == 1) {
        if (info.rollupType == 0 && !l1Bridge[l1Bridge_]) valid = true;
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/L1BridgeRegistryV1_1.sol#L408

```
if (bridge_ == address(0)) revert BridgeError();
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/L1BridgeRegistryV1_1.sol#L376

#### Unnecessary validation during registration of Rollup Config #03

The `rollup type` is checked for duplicates in the `_registerRollupConfig` and `_availableForRegistration` methods.
```
    if (info.rollupType == 0 && !l1Bridge[l1Bridge_]) valid = true;
} else if (_type == 2) {
    address portal_ = IOptimismSystemConfig(rollupConfig).optimismPortal();
    if (portal_ != address(0)) {
        if (info.rollupType == 0 && !portal[portal_]) valid = true;
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/L1BridgeRegistryV1_1.sol#L410

```
if (info.rollupType != 0) revert RegisterError(2);
if (!_availableForRegistration(rollupConfig, _type)) revert RegisterError(3);
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/L1BridgeRegistryV1_1.sol#L371

#### Lack of Validation for `l1StandardBridge` for Type2 rollup config

When registering a rollup config of `type2`, both `l1StandardBridge` and optimismPortal are used, but address validation is only performed for `optimismPortal`.

```
if (_type == 1) {
    if (info.rollupType == 0 && !l1Bridge[l1Bridge_])
        valid = true;
} else if (_type == 2) {
    address portal_ = IOptimismSystemConfig(rollupConfig)
        .optimismPortal();
    if (portal_ != address(0)) {
        if (info.rollupType == 0 && !portal[portal_] && !l1Bridge[l1Bridge_])
            valid = true;
    }
}
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/L1BridgeRegistryV1_1.sol#L408

#### Improper Validation for Addresses
We need to make sure that `_operateContract`, `_committee`, and `_seigManager` are all non-zero addresses, but due to incorrect operator usage, if any of them are not zero addresses, they will not revert.
```
require(
    _operateContract != address(0)
    || _committee != address(0)
    || _seigManager != address(0),
    "Candidate: input is zero"
);
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/dao/CandidateAddOnV1_1.sol#L39
