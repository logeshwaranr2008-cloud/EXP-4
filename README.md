# Experiment 4: DeFi Lending and Borrowing Protocol
# Aim:
To build a decentralized lending protocol where users can deposit assets to earn interest and borrow assets by providing collateral. This experiment introduces concepts like overcollateralization, liquidity pools, and interest accrual in DeFi.

# Algorithm:
### Step 1: Setup Lending and Borrowing Mechanism
- Users deposit ETH into the contract as liquidity.


- Depositors receive interest based on their deposits.


- Borrowers can borrow ETH but must provide collateral (e.g., 150% of the borrowed amount).


- Interest on borrowed funds is calculated dynamically based on utilization rate.


### Step 2: Implement Overcollateralization
- If a borrower’s collateral value drops below a certain liquidation threshold, their collateral is liquidated to repay the debt.


### Step 3: Allow Liquidation
- If collateral < liquidation threshold, liquidators can repay the borrower's debt and claim their collateral at a discount.

### Developed By: LOGESHWARAN R
### Reg No: 212225040205

## Program:
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract DeFiLending {

    uint256 public interestRate = 20;   // 20% interest per cycle
    uint256 public liquidationThreshold = 150; 

    mapping(address => uint256) public borrowed;
    mapping(address => uint256) public collateral;

    event Borrowed(address user, uint256 amount, uint256 collateral);
    event InterestAdded(address user, uint256 newDebt);
    event Liquidated(address user, uint256 collateralSeized);

    // Borrow function (Collateral must be given here)
    function borrow(uint256 amount) public payable {

        require(msg.value >= (amount * liquidationThreshold)/100, 
        "Not enough collateral");

        borrowed[msg.sender] += amount;
        collateral[msg.sender] += msg.value;

        payable(msg.sender).transfer(amount);

        emit Borrowed(msg.sender, amount, msg.value);
    }

    // Interest added to increase debt
    function addInterest() public {

        uint256 interest = (borrowed[msg.sender] * interestRate)/100;
        borrowed[msg.sender] += interest;

        emit InterestAdded(msg.sender, borrowed[msg.sender]);
    }

    // Liquidation
    function liquidate(address borrower) public {

        require(
        collateral[borrower] < (borrowed[borrower] * liquidationThreshold)/100,
        "Not eligible for liquidation"
        );

        uint seizedCollateral = collateral[borrower];

        borrowed[borrower] = 0;
        collateral[borrower] = 0;

        payable(msg.sender).transfer(seizedCollateral);

        emit Liquidated(borrower, seizedCollateral);
    }

    // Deposit ETH into contract so it can lend
    function depositFunds() public payable {
    // Deposit ETH into the contract
}
    receive() external payable {}
}
```
# Expected Output:

### Users can deposit ETH and earn interest.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c3e5c333-7a80-40b6-a8e3-4317e8167273" />


### Users can borrow ETH by providing collateral.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6d4958d1-ac9f-407a-b2d4-261d06b41ed8" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0e1e2878-6a1c-4da6-a15c-b753fcea8cd8" />

## If collateral < 150% of borrowed amount, liquidators can seize the collateral.        

<img width="1535" height="696" alt="decentralized finance" src="https://github.com/user-attachments/assets/566c7b0e-270a-4ae8-9bb7-39529f0c50f5" />


# High-Level Overview:
- Teaches key DeFi concepts: lending, borrowing, collateral, liquidation.

- Introduces risk management: overcollateralization and liquidation.

- Directly related to DeFi protocols like Aave and Compound.

# RESULT : 
 Thus the experiment to build DeFi Lending and Borrowing Protocol and understand concepts like overcollateralization, liquidity pools, and interest accrual has been completed successfully and the output is verified.
