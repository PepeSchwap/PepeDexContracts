# PepeDex V2 Contracts

Smart contracts powering PepeDex V2 — a decentralized exchange built on the Uniswap V2 model with a built-in buy & burn mechanism for PEPE on pulsechain.

## Deployed Contracts

| Contract | Address |
|---|---|
| PepeDex Router | [`0xd3F72D6DE6FC310Fcab2ABd9A69d59ed95dAf17B`](https://otter-pulsechain.g4mm4.io/address/0xd3F72D6DE6FC310Fcab2ABd9A69d59ed95dAf17B) |
| PepeDex Factory | [`0x26594d3F4c172554A30D06e8fDc59229B860eAb0`](https://otter-pulsechain.g4mm4.io/address/0x26594d3F4c172554A30D06e8fDc59229B860eAb0) |
| PEPE Buy & Burn | [`0xb55837CF82336f36EaE9Cd251c2d850e8C35Ab42`](https://otter-pulsechain.g4mm4.io/address/0xb55837CF82336f36EaE9Cd251c2d850e8C35Ab42) |

## Contracts Overview

### `pepedexRouter.sol`
The router contract handles all swap and liquidity routing logic. Users interact with this contract to swap tokens, add liquidity, and remove liquidity from PepeDex V2 pairs.

### `pepedexfactory.sol`
The factory contract is responsible for creating and tracking all PepeDex V2 trading pairs. Each pair is a unique liquidity pool for two tokens.

### `pepebuyandburn.sol`
The buy & burn contract automatically uses collected fees or allocated funds to buy PEPE tokens on the open market and burn them, creating deflationary pressure on the PEPE supply.


## Swap Fee
The router applies a **15% swap fee** in its AMM price calculation (`amountIn × 8500 / 10000`). This deviates intentionally from the standard Uniswap V2 0.3% model. The fee is applied at the router level inside `getAmountOut` and `getAmountIn`.

### Pair Mechanics
Pairs use the standard constant-product formula (`x * y = k`). On first liquidity deposit, `1000` LP tokens (`MINIMUM_LIQUIDITY`) are permanently locked by minting them to `address(0)` to prevent the pool from being fully drained. The factory exposes an `INIT_CODE_PAIR_HASH` — the keccak256 of the pair creation bytecode — used by the router to deterministically compute pair addresses off-chain without needing to query the factory.

### Protocol Fee Switch
The factory includes a `feeTo` address controlled by a `feeToSetter`. When `feeTo` is set to a non-zero address, a portion of every liquidity event is minted as LP tokens to that address. By default this is off (`feeTo == address(0)`) Now : 0xb55837CF82336f36EaE9Cd251c2d850e8C35Ab42.

### Buy & Burn Contract
`BuyAndBurnUpgradeable` is a **UUPS upgradeable contract** (OpenZeppelin v5) that converts platform fee LP tokens into DEX tokens and destroys them. The flow on each `convertLps` call is:

1. **Unwrap LP tokens** — transfers held LP balances back to the pair and calls `burn`, redeeming the underlying token0 / token1.
2. **Bridge-route to WPLS** — each redeemed token is recursively swapped toward WPLS using configurable bridge routes (defaulting to WPLS if no bridge is set). Tokens that are already DEX or WPLS skip this step.
3. **Swap WPLS → DEX** — the entire WPLS balance is swapped to the DEX token via a direct pair call.
4. **Burn DEX** — calls `ERC20Burnable.burn()` on the accumulated DEX balance. An optional `devCut` (capped at 50%, in basis points) is sent to a dev address first, and a `BOUNTY_FEE` (default **10 bps / 0.1%**) is paid to the EOA that triggered the conversion as an incentive.

**Security properties:**
- `onlyEOA` modifier (`msg.sender == tx.origin`) blocks flash-loan exploits from calling `convertLps`.
- `ReentrancyGuardUpgradeable` prevents reentrancy.
- A configurable `slippage` guard (default `9`) rejects swaps where `reserveInput / amountInput ≤ slippage`, protecting against manipulation.
- Access to `convertLps` is restricted to authorized addresses unless the owner enables `anyAuth`.

### Burned Supply Accounting
`burnedDEX()` returns the total DEX burned to date, computed as `DEX_STARTING_SUPPLY − DEX.totalSupply()`.
