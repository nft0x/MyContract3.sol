# MyContract3.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

contract SimpleStorage {
    uint256 private storedNumber;

    function set(uint256 _number) external {
        storedNumber = _number;
    }

    function get() external view returns (uint256) {
        return storedNumber;
    }
}
