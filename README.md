# Flash Loan Architecture Notes

High-level reference for building flash-loan-based systems
using Aave or Uniswap.

This repository intentionally avoids executable trading logic.

## Typical Flash Loan Flow
1. Request flash loan
2. Execute swaps across DEXs
3. Validate profit
4. Repay principal + fee
5. Revert transaction if not profitable

## Key Principles
- Atomic execution
- No upfront capital
- Strict profit checks
- Automatic revert on failure

## Disclaimer
No arbitrage strategies or bot logic included.
