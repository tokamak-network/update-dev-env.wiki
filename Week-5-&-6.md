repository : ton-staking-v2([v2.5-audit-merge](https://github.com/tokamak-network/ton-staking-v2/tree/v2.5-audit-merge))

![image](https://github.com/user-attachments/assets/b3d431d6-a2a8-46fe-9697-61c726fa0864)

### To-Do List
* [x] Add a test case for CandidateAddOn Contracts(CandidateAddOnProxy, CandidateAddOnStorage.sol, CandidateAddOnStorage1.sol, CandidateAddOnV1_1.sol) [In Progress]
* [ ] Add a test case for DAOCommittee Contracts(DAOCommittee_V1.sol) [In Progress]
* [ ] Add a test case for DAOCommittee Contracts(SeigManagerV1.sol) [In Progress]
* [ ] Add a test case for DAOCommittee Contracts(SeigManagerV1_2.sol) [In Progress]
* [ ] Add a test case for DAOCommittee Contracts(SeigManagerV1_3.sol) [In Progress]

### Findings

#### Unnecessary `require` statement in `_transferDepositAmount` method of `Layer2ManagerV1_1` contract

That `require` statement doesn't work because you're transferring the TON to `safeTransferFrom` before calling the WTON's `swapFromTON` method.

```
IERC20(_ton).safeTransferFrom(sender, address(this), amount);
if (IERC20(_ton).allowance(address(this), _wton) < amount)
    IERC20(_ton).approve(_wton, type(uint256).max);
if (!IWTON(_wton).swapFromTON(amount)) revert RegisterError(7);
```
https://github.com/tokamak-network/update-dev-env/blob/main/contracts/layer2/Layer2ManagerV1_1.sol#L635

#### Unnecessary `require` statement in `_registerCandidateAddOn` method of `Layer2ManagerV1_1` contract

This code checks to see if the `operator` has already registered another `Layer2`, but since the operator has just been created, we don't need to check further.

```
function _registerCandidateAddOn(
    address _rollupConfig,
    uint256 _wtonAmount,
    string calldata _memo
) internal {
    address operator = IOperatorManagerFactory(operatorManagerFactory)
        .createOperatorManager(_rollupConfig);

    if (operator == address(0)) revert RegisterError(1);
    if (operatorInfo[operator].rollupConfig != address(0))
        revert RegisterError(2);
```
https://github.com/tokamak-network/update-dev-env/blob/main/contracts/layer2/Layer2ManagerV1_1.sol#L546

#### Unnecessary `require` statement in `_registerCandidateAddOn` method of `Layer2ManagerV1_1` contract

The return value of the `createOperatorManager` method is the address of the newly created contract, so it can't be `address(0)`.

```
function _registerCandidateAddOn(
    address _rollupConfig,
    uint256 _wtonAmount,
    string calldata _memo
) internal {
    address operator = IOperatorManagerFactory(operatorManagerFactory)
        .createOperatorManager(_rollupConfig);

    if (operator == address(0)) revert RegisterError(1);
```
https://github.com/tokamak-network/update-dev-env/blob/main/contracts/layer2/Layer2ManagerV1_1.sol#L545

#### An unnecessary validation exists in the `pauseCandidateAddOn` method of the `Layer2ManagerV1_1` contract.

The `pauseCandidateAddOn` method checks info.status and verifies that the `candidateAddOn` is registered, which is an unnecessary check since the `candidateAddOn `is not registered and `info.status` is 0.

```
if (info.status != 1) revert StatusError();

address _layer2 = operatorInfo[info.operatorManager].candidateAddOn;
_nonZeroAddress(_layer2);
```
https://github.com/tokamak-network/update-dev-env/blob/main/contracts/layer2/Layer2ManagerV1_1.sol#L207-L210

#### An unnecessary validation exists in the `pauseCandidateAddOn` method of the `Layer2ManagerV1_1` contract.

The `pauseCandidateAddOn` method calls the seigManager's `excludeFromL2Seigniorage` method and checks the result, which is an unnecessary validation because that method always returns `true` and reverts inside that method if something goes wrong.

```
if (!ISeigManager(seigManager).excludeFromL2Seigniorage(_layer2))
    revert ExcludeError();
```
https://github.com/tokamak-network/update-dev-env/blob/main/contracts/layer2/Layer2ManagerV1_1.sol#L212

```
function excludeFromL2Seigniorage(address layer2) external returns (bool) {
    _onlyLayer2Manager();
    _pauseLayer2Tvl(layer2);
    emit ExcludedFromL2Seigniorage(layer2);
    return true;
}
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/stake/managers/SeigManagerV1_3.sol#L162

#### An unnecessary validation exists in the `unpauseCandidateAddOn` method of the `Layer2ManagerV1_1` contract.

The `unpauseCandidateAddOn` method checks info.status and verifies that the `candidateAddOn` is registered, which is an unnecessary check since the `candidateAddOn `is not registered and `info.status` is 0.

```
function unpauseCandidateAddOn(
    address rollupConfig
) external onlyL1BridgeRegistry ifFree {
    SeqSeigStatus memory info = rollupConfigInfo[rollupConfig];
    // require(info.stateIssue == 2, "not in pause status");
    if (info.status != 2) revert StatusError();

    address _layer2 = operatorInfo[info.operatorManager].candidateAddOn;
    _nonZeroAddress(_layer2);
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/Layer2ManagerV1_1.sol#L203-L204

#### An unnecessary validation exists in the `unpauseCandidateAddOn` method of the `Layer2ManagerV1_1` contract.

The `unpauseCandidateAddOn` method calls the seigManager's `includeFromL2Seigniorage` method and checks the result, which is an unnecessary validation because that method always returns `true` and reverts inside that method if something goes wrong.

```
if (!ISeigManager(seigManager).includeFromL2Seigniorage(_layer2)) revert IncludeError();
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/Layer2ManagerV1_1.sol#L209C1-L209C97

```
function includeFromL2Seigniorage(address layer2) external returns (bool) {
    _onlyLayer2Manager();
    _unpauseLayer2Tvl(layer2);

    require(!_isPauseL2Seigniorage(layer2), "error includeFromL2Seigniorage");

    emit IncludedFromL2Seigniorage(layer2);
    return true;
}
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/stake/managers/SeigManagerV1_3.sol#L172