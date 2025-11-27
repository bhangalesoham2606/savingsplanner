# savingsplanner
//paste your code  
0x3909f4083c4a2cf40a26e9bcbaf277e81bef2395abb52b211c1eade18fdeeb60            // SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

/*
 A very simple savings planner smart contract.
 - Anyone can deposit money.
 - Each user can see how much they saved.
 - Users can withdraw their own money.
 - Beginner-friendly, no constructor inputs.
*/

contract SavingsPlanner {

    // Mapping to store each user's savings balance
    mapping(address => uint256) public savings;

    // Event to track deposits
    event MoneyDeposited(address indexed user, uint256 amount);

    // Event to track withdrawals
    event MoneyWithdrawn(address indexed user, uint256 amount);

    // Deposit ETH into your savings
    function deposit() public payable {
        require(msg.value > 0, "You must send some ETH!");

        savings[msg.sender] += msg.value;

        emit MoneyDeposited(msg.sender, msg.value);
    }

    // Check your current savings
    function checkMySavings() public view returns (uint256) {
        return savings[msg.sender];
    }

    // Withdraw your saved ETH
    function withdraw(uint256 amount) public {
        require(amount > 0, "Amount must be > 0");
        require(savings[msg.sender] >= amount, "Not enough savings!");

        // Reduce before sending to prevent re-entrancy
        savings[msg.sender] -= amount;

        // Send ETH to the user
        payable(msg.sender).transfer(amount);

        emit MoneyWithdrawn(msg.sender, amount);
    }
}
