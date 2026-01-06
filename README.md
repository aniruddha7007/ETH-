# ETH-
Private Digital Vault Using Solidity Smart Contract

This project implements a Private Digital Vault using an Ethereum smart contract written in Solidity. The contract securely stores Ether and ensures that only the owner of the contract is allowed to withdraw funds.

Project Description

The Private Digital Vault is designed to demonstrate ownership control and secure fund management on the Ethereum blockchain. Any user can send Ether to the contract, but withdrawal rights are strictly limited to the contract owner.

Ownership Logic

The smart contract uses a state variable named myself to store the Ethereum address of the owner. This variable is marked as payable so that it can receive Ether.

During contract deployment, the constructor function is executed automatically. The msg.sender variable represents the address of the account deploying the contract. This address is converted to a payable address and assigned to the myself variable, making the deployer the owner of the contract.

Access Control

To ensure security, a require condition is used to restrict withdrawals. Before allowing any withdrawal, the contract checks whether the caller’s address matches the owner’s address. If the addresses do not match, the transaction is reverted and no Ether is transferred.

Functional Overview

The contract allows users to deposit Ether into the vault.
The total Ether balance stored in the contract can be viewed.
Only the owner of the contract is permitted to withdraw Ether.

Security Considerations

Ownership is permanently assigned at deployment.
Unauthorized withdrawal attempts are blocked.
The contract is suitable for learning and demonstration purposes.

Deployment Instructions

Open Remix IDE.
Create a new Solidity file and paste the contract code.
Compile the contract using a compatible Solidity compiler version.
Deploy the contract using a test network or local environment.
Interact with the contract functions to deposit and withdraw Ether.

