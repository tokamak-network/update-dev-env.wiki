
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