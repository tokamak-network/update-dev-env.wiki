repository : ton-staking-v2([v2.5-audit-merge](https://github.com/tokamak-network/ton-staking-v2/tree/v2.5-audit-merge))

----------------------------------|----------|----------|----------|----------|----------------|
File                              |  % Stmts | % Branch |  % Funcs |  % Lines |Uncovered Lines |
----------------------------------|----------|----------|----------|----------|----------------|
 common/                          |    57.14 |    54.17 |    58.62 |    60.38 |                |
  AccessibleCommon.sol            |    13.33 |       10 |    22.22 |    18.75 |... 39,43,53,65 |
  AuthControlL1BridgeRegistry.sol |    76.47 |    71.15 |       75 |    78.38 |... ,61,106,126 |
  AuthRole.sol                    |      100 |      100 |      100 |      100 |                |
 dao/                             |    33.33 |    28.57 |    20.83 |       40 |                |
  CandidateAddOnStorage.sol       |      100 |      100 |      100 |      100 |                |
  CandidateAddOnStorage1.sol      |      100 |      100 |    33.33 |    33.33 |          26,32 |
  CandidateAddOnV1_1.sol          |    33.33 |    28.57 |     5.56 |    35.29 |... 179,182,188 |
 dao/interfaces/                  |      100 |      100 |      100 |      100 |                |
  ICandidate.sol                  |      100 |      100 |      100 |      100 |                |
  ICandidateFactory.sol           |      100 |      100 |      100 |      100 |                |
  IDAOAgendaManager.sol           |      100 |      100 |      100 |      100 |                |
  IDAOCommittee.sol               |      100 |      100 |      100 |      100 |                |
  IDAOVault.sol                   |      100 |      100 |      100 |      100 |                |
  IISeigManager.sol               |      100 |      100 |      100 |      100 |                |
  ILayer2Registry.sol             |      100 |      100 |      100 |      100 |                |
  IOperateContract.sol            |      100 |      100 |      100 |      100 |                |
  ISeigManager.sol                |      100 |      100 |      100 |      100 |                |
  IStorageStateCommittee.sol      |      100 |      100 |      100 |      100 |                |
 dao/lib/                         |      100 |      100 |      100 |      100 |                |
  Agenda.sol                      |      100 |      100 |      100 |      100 |                |
 interfaces/                      |      100 |      100 |      100 |      100 |                |
  IProxyAction.sol                |      100 |      100 |      100 |      100 |                |
  IProxyEvent.sol                 |      100 |      100 |      100 |      100 |                |
 layer2/                          |    56.49 |    59.09 |    55.36 |    55.95 |                |
  L1BridgeRegistryProxy.sol       |      100 |      100 |      100 |      100 |                |
  L1BridgeRegistryStorage.sol     |      100 |      100 |      100 |      100 |                |
  L1BridgeRegistryV1_1.sol        |     58.9 |    62.79 |       50 |     56.7 |... 485,486,487 |
  OperatorManagerProxy.sol        |      100 |    66.67 |      100 |      100 |                |
  OperatorManagerStorage.sol      |       50 |       50 |    55.56 |    54.55 | 35,41,48,79,80 |
  OperatorManagerV1_1.sol         |       48 |    53.45 |    47.06 |    49.06 |... 313,314,316 |
 layer2/factory/                  |      100 |      100 |      100 |      100 |                |
  OperatorManagerFactory.sol      |      100 |      100 |      100 |      100 |                |
 layer2/interfaces/               |      100 |      100 |      100 |      100 |                |
  ILayer2Manager.sol              |      100 |      100 |      100 |      100 |                |
  IOptimismSystemConfig.sol       |      100 |      100 |      100 |      100 |                |
  IRollupConfig.sol               |      100 |      100 |      100 |      100 |                |
 libraries/                       |        0 |        0 |        0 |        0 |                |
  Create2.sol                     |        0 |        0 |        0 |        0 |... 41,44,55,68 |
 mocks/                           |      100 |      100 |      100 |      100 |                |
  MockL1BridgeRegistryV1_1.sol    |      100 |      100 |      100 |      100 |                |
  RollupConfig.sol                |      100 |      100 |      100 |      100 |                |
 proxy/                           |        0 |        0 |        0 |        0 |                |
  ProxyL1BridgeRegistry.sol       |        0 |        0 |        0 |        0 |... 189,199,201 |
  ProxyStorage.sol                |      100 |      100 |      100 |      100 |                |
 stake/interfaces/                |      100 |      100 |      100 |      100 |                |
  IDepositManager.sol             |      100 |      100 |      100 |      100 |                |
  IERC20.sol                      |      100 |      100 |      100 |      100 |                |
  IWTON.sol                       |      100 |      100 |      100 |      100 |                |
----------------------------------|----------|----------|----------|----------|----------------|
All files                         |    49.82 |    50.62 |    45.99 |    52.05 |                |
----------------------------------|----------|----------|----------|----------|----------------|

### To-Do List

* [x] Change `hardhat.config.ts` to support multiple networks
 - `hardhat test` 또는 `hardhat coverage` 명령어를 사용할 때는 `defaultNetwork`를 `hardhat`으로 설정하고, `process.env.NETWORK`에 설정된 네트워크의 RPC 주소에서 fork하는 형태로 변경
* [x] Change to read API KEYs, etc. from the `.env` file
* [ ] Add a test case for CandidateAddon Contracts(CandidateAddOnProxy, CandidateAddOnStorage.sol, CandidateAddOnStorage1.sol, CandidateAddOnV1_1.sol)
* [ ] Add a test case for DAOCommittee Contracts(DAOCommittee_V1.sol)
* [ ] Organizing coding conventions for test cases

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
