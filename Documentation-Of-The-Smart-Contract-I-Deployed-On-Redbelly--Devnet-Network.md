# FunctionTypes Of The Smart Contract I Deployed On Redbelly  Devnet Network
## Overview

This smart contract, named `FunctionTypes`, showcases various function types in Solidity. It includes external, pure, view, internal, and payable functions. The contract maintains a public state variable `number`, initialized to 5.

## Smart Contract Details

```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.4;
contract FunctionTypes{
 uint256 public number = 5;
 
 constructor() payable {}
 // 函数类型
 // function (<parameter types>) {internal|external} [pure|view|payable] [returns (<return types>)]
 // 默认function
 function add() external{
 number = number + 1;
 }
 // pure: 纯纯牛马
 function addPure(uint256 _number) external pure returns(uint256 new_number){
 new_number = _number+1;
 }
 
 // view: 看客
 function addView() external view returns(uint256 new_number) {
 new_number = number + 1;
 }
 // internal: 内部
 function minus() internal {
 number = number - 1;
 }
 // 合约内的函数可以调用内部函数
 function minusCall() external {
 minus();
 }
 // payable: 递钱，能给合约支付eth的函数
 function minusPayable() external payable returns(uint256 balance) {
 minus(); 
 balance = address(this).balance;
 }
}
````
### State Variables

### Constructor

The contract includes a constructor that can receive Ether (`payable`) during deployment.

```solidity
constructor() payable {}
```

 # Function Types
## 1. External Function: add
This function increments the number state variable.

```solidity
function add() external {
    number = number + 1;
}
```

## 2. Pure Function: addPure
A pure function that takes an input, adds 1 to it, and returns the result.

```solidity
function addPure(uint256 _number) external pure returns(uint256 new_number) {
    new_number = _number + 1;
}
```

## 3. View Function: addView
A view function that returns the incremented value of the number state variable.

```solidity
function addView() external view returns(uint256 new_number) {
    new_number = number + 1;
}
```

## 4. Internal Function: minus
An internal function to decrement the number state variable.

```solidity
function minus() internal {
    number = number - 1;
}
```

## 5. External Function Calling Internal Function: minusCall
An external function that calls the internal minus function.

```solidity
function minusCall() external {
    minus();
}
```

## 6. Payable Function: minusPayable
A payable function that decrements the number state variable and returns the contract balance.

```solidity
function minusPayable() external payable returns(uint256 balance) {
    minus(); 
    balance = address(this).balance;
}
```

# Additional Information
This smart contract is designed to demonstrate the functionality of different Solidity function types. External functions are accessible from outside the contract, pure functions compute values without modifying state, view functions do not modify state and return values, and payable functions can receive Ether and modify state. Developers can deploy and interact with this contract on the Red Belly Network blockchain, leveraging its features and capabilities.


***

### Below is my wallet address, transaction hash and link to the deployment of a smart contract on redbelly devnet network for zealy task

- **Tx:** 0x0ee4cdecc655d3b302cc058033947deef1ef988b771b919e9675897ddbd19b33

- Wallet address: 0x9f7275c952c58c003CD509E6359e8BA7f11b14C9

- [My Redbelly Smart Contract ](https://explorer.devnet.redbelly.network/tx/0x0ee4cdecc655d3b302cc058033947deef1ef988b771b919e9675897ddbd19b33)