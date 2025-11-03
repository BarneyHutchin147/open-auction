## Overview

This PR introduces the auction-router smart contract, the core routing and orchestration system for the Open Auction platform. The contract enables permissionless, trustless auction creation and participation with automated bid management and settlement mechanisms.

## Changes

### Smart Contract: auction-router

A complete auction management system built in Clarity with the following capabilities:

**Core Features:**
- Create auctions with customizable parameters (duration, minimum bid, reserve price)
- Place and track bids with automatic validation
- Close auctions after expiration
- Claim auction proceeds with platform fee calculation
- Cancel auctions (when no bids exist)
- Update platform fee (owner only)

**Data Structures:**
- Auction metadata storage with creator, timing, and bid information
- Bid tracking per auction and bidder
- User auction counter for activity tracking
- Platform fee management (2.5% default)

**Read-Only Functions:**
- `get-auction`: Retrieve auction details
- `get-bid`: Fetch specific bid information
- `get-auction-count`: Total auctions created
- `get-user-auction-count`: Per-user auction statistics
- `is-auction-active`: Check auction status
- `get-winning-bid`: Get current highest bid

**Public Functions:**
- `create-auction`: Initialize new auction with validation
- `place-bid`: Submit bids with amount verification
- `close-auction`: Finalize expired auctions
- `claim-auction`: Process settlement for auction creator
- `cancel-auction`: Remove auctions without bids
- `update-platform-fee`: Administrative fee adjustment

## Technical Details

**Line Count:** 233 lines of Clarity code

**Security Features:**
- Authorization checks for sensitive operations
- Validation of auction timing and bid amounts
- Reserve price enforcement
- Double-claim prevention
- Creator exclusion from bidding

**Error Handling:**
- Comprehensive error codes for all failure scenarios
- Input validation on all public functions
- State verification before state changes

## Testing

Contract passes `clarinet check` with only minor warnings about unchecked string inputs (expected for user-provided metadata).

## Impact

This contract establishes the foundation for the Open Auction platform, enabling:
- Transparent, on-chain auction mechanics
- Programmable auction workflows
- Fair and deterministic winner selection
- Automated fee collection for platform sustainability
