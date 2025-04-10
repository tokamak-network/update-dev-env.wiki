![image](https://github.com/user-attachments/assets/6a5dece5-b53a-4121-98f2-fff255aeba4e)

#### hardhat-viem migration

We considered applying `hardhat-viem` to our test cases. However, we dropped this plan because the `hardhat-chai-matchers` plugin doesn't support `hardhat-viem`. Writing test cases without a `matcher` is very inefficient, because you have to manually write test gadgets like `.to.be.emit`.

https://hardhat.org/hardhat-chai-matchers/docs/overview

![image](https://github.com/user-attachments/assets/f89032b1-bdea-4938-8d3c-f4f681efb3bf)

#### hardhat-ethers `getAddress()` issue

I found an issue when writing test cases for the `OperatorManagerFactory` contract. The issue was that the 4th parameter(operatorManager) of the `CreatedOperatorManager` event fired by the `createOperatorManager` method was different from the address read by the `getAddress` method.  The problem was the addition of the `getAddress` method to the `Contract` interface in `Ethers V6`. Because of this, when calling `getAddress`, the `getAddress` method of the `Contract` instance was called instead of the contract's method, and the address of the `OperatorManagerFactory` contract was returned instead of the `operatorManager` address.

https://docs.ethers.org/v6/api/contract/#BaseContract-getAddress

### Plan for next week

I will finish writing the test cases for the Layer2 contracts.