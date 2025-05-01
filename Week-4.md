repository : ton-staking-v2([v2.5-audit-merge](https://github.com/tokamak-network/ton-staking-v2/tree/v2.5-audit-merge))

<img width="542" alt="image" src="https://github.com/user-attachments/assets/9b5778d3-96d7-4a63-823a-45e1c1ddf6bc" />

### To-Do List
* [ ] Add a test case for CandidateAddOn Contracts(CandidateAddOnProxy, CandidateAddOnStorage.sol, CandidateAddOnStorage1.sol, CandidateAddOnV1_1.sol) [In Progress]
* [ ] Add a test case for DAOCommittee Contracts(DAOCommittee_V1.sol) [In Progress]

### Findings

#### Unnecessary parameter in the deploy method of the CandidateAddOnFactory

The `deploy` method takes `_committee` as a parameter and checks to see if it matches the `daoCommittee` storage, which seems unnecessary as it is more efficient to reuse the `daoCommittee` directly.

```
function deploy(
    address _sender,
    string memory _name,
    address _committee,
    address _seigManager
)
    public onlyDAOCommittee
    returns (address)
{
    require(daoCommittee == _committee, "different daoCommittee");
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/dao/factory/CandidateAddOnFactory.sol#L72

#### Unnecessary `require` statement in `requestWithdrawal` method of `OperatorManagerV1_1` contract
The `requestWithdrawal` method checks the return value of the `DepositManagerV1_1` contract's `requestWithdraw` method, but the contract always returns `true` or reverts itself, so the corresponding `require` syntax is unnecessary.
```
require(
    IDepositManager(depositManager()).requestWithdrawal(
        candidate,
        amount
    ),
    "fail requestWithdraw"
);
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/OperatorManagerV1_1.sol#L169

#### Unnecessary `require` statement in `processRequest` method of `OperatorManagerV1_1` contract
The `processRequest` method checks the return value of the `DepositManagerV1_1` contract's `processRequest` method, but the contract always returns `true` or reverts itself, so the corresponding `require` syntax is unnecessary.
```
require(
    IDepositManager(depositManager()).processRequest(candidate, false),
    "fail processRequest"
);
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/OperatorManagerV1_1.sol#L169

#### Unused Methods in `OperatorManagerV1_1` contract

The `_nonZeroAddress`, `_depositTo`, `_onAapproveHoldingAmount` methods in the operator contract are unnecessary because they are not currently used.

```
function _nonZeroAddress(address _addr) internal pure {
    if (_addr == address(0)) revert ZeroAddressError();
}
...
function _depositTo(address layer2, address to) internal {
    address _depositManager = depositManager();
    uint256 amount = _onAapproveHoldingAmount(_depositManager);
    if (amount != 0) IDepositManager(_depositManager).deposit(layer2, to, amount);
}

function _onAapproveHoldingAmount(address to) internal returns (uint256) {
    address _wton = wton();
    uint256 amount = IERC20(_wton).balanceOf(address(this));
    if(amount != 0) {
        uint256 allowance = IERC20(_wton).allowance(address(this), to);
        if (allowance < amount) IERC20(_wton).approve(to, type(uint256).max);
    }
    return amount;
}
```
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/OperatorManagerV1_1.sol#L247-L261
https://github.com/tokamak-network/ton-staking-v2/blob/v2.5-audit-merge/contracts/layer2/OperatorManagerV1_1.sol#L227-L229