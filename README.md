# Escrow-3-Party-Buyer-Seller-Arbitrator-
Escrow 3‑Party (Buyer / Seller / Arbitrator)
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Escrow3Party {
    address public buyer;
    address public seller;
    address public arbiter;

    constructor(address _seller, address _arbiter) payable {
        buyer = msg.sender;
        seller = _seller;
        arbiter = _arbiter;
    }

    function release() public {
        require(msg.sender == buyer || msg.sender == arbiter, "No permission");
        payable(seller).transfer(address(this).balance);
    }

    function refund() public {
        require(msg.sender == seller || msg.sender == arbiter, "No permission");
        payable(buyer).transfer(address(this).balance);
    }
}
