# OracleBand

OracleBand is a Uniswap v4 hook that rejects any swap that starts or ends with the pool price further than a set number of basis points from a reference price supplied by an oracle contract, and halts swapping when that reference is stale.

**Unaudited.** No third party has reviewed this code. This repository publishes no deployed address: the deterministic addresses in `hook.json` have no code at them, so you mine a salt and deploy your own copy.

- **Site:** https://oracle-band.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/OracleBandHook.sol`](src/hooks/OracleBandHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
| --- | --- |
| Callbacks | `afterInitialize`, `beforeSwap`, `afterSwap` (3 of 14) |
| Address mask | `0x10c0` (`AFTER_INITIALIZE` 1<<12, `BEFORE_SWAP` 1<<7, `AFTER_SWAP` 1<<6) |
| Check | `deviation = abs(poolPrice / referencePrice - 1)` in basis points, computed on the squared `sqrtPriceX96` values. A swap is rejected with `OutsideBand` when it is above `maxDeviationBps`, before the swap and again after it. |
| Reference | One `IPriceOracle` contract per pool, returning `sqrtPriceX96` and the time it was published. Older than `maxStaleness` seconds and swapping halts with `ReferenceStale`. |
| Fee | Untouched. It sets no fee and takes none. No return-delta flag is set. |
| Funds | None held. Liquidity operations are not hooked, so providers can always add and withdraw. |
| Pools served | Any number. Each pool key is configured separately with its own oracle and limits. |
| Admin | None. No owner, no pause, no upgrade path. |

## What it does not do

- It does not ship an oracle. The repository holds the `IPriceOracle` interface only (and a settable oracle in the tests), so you supply a contract that returns the pool's `sqrt(token1/token0) * 2**96`.
- It does not judge the reference. Only its age is checked, so a wrong or manipulated oracle sets the band.
- It does not let a swap through to bring the pool back into line. While the pool is outside the band, `beforeSwap` rejects every swap, including one that would move the price toward the reference. Swapping resumes only when the reference moves back within the band of the pool price.
- It does not trade blind when the feed fails: a stale reference halts swapping, and an oracle that reverts makes the swap revert.
- It does not restrict liquidity operations, charge fees or change the swap amounts.
- It does not allow the oracle or the limits to change once the pool exists.
- It does not accept a pool whose opening price is already outside the band.

## How it works

A thin pool can be walked anywhere. Buy through the last tick of liquidity and the pool will quote you a price no other venue would, and whatever reads that pool afterwards, a lending market, a vault, another pool's oracle, inherits the number. The pool is not wrong: it faithfully reports what it was paid.

It is simply alone. This hook gives the pool a second opinion. Before and after every swap it compares the pool price against a reference from an {IPriceOracle} and rejects the swap if the result lands outside a band around it: deviation = |poolPrice / referencePrice - 1|, rejected when deviation > maxDeviationBps The check runs on both sides of the swap, and the pair is what makes it hard to defeat.

The `beforeSwap` check refuses to trade from a price that is already outside the band, so a pool pushed out of line in one transaction cannot be traded against in the next. The `afterSwap` check refuses to leave the pool outside the band, which is what stops the walk in the first place. Neither check can be satisfied by splitting a large swap into small ones, because the constraint is on the resulting price rather than on the size of the trade.

Prices are compared in `sqrtPriceX96`, squared back through `FullMath` so the comparison is on the actual price ratio and not on an approximation of it that drifts as the deviation grows. Liquidity operations are untouched. A provider can always withdraw, including while the band is refusing swaps, which is the property that makes it safe to sit behind one.

The obvious objection: this makes the pool depend on an oracle, and oracles fail. So the hook treats failure as refusal rather than as permission. A feed older than `maxStaleness` halts swapping instead of waving it through, and a feed that reverts propagates rather than being caught.

A pool that would rather trade blind than not trade should not use this hook, and the fee-based hooks in this catalogue are the oracle-free alternative.

## Prior art

Oracle-deviation checks exist inside individual protocols, and Detox uses Pyth to detect MEV and redirect it. Both act after the fact, on a pool that has already printed the price. Enforcing the band as a precondition on both sides of the swap, so the out-of-band price is never written at all, is what is new here.

## Where it does not help

The pool inherits the oracle's liveness. If the feed stops, swapping stops, and on a chain where the feed updates on a deviation threshold rather than a heartbeat, a quiet market can look stale. Set maxStaleness against the feed's actual publication cadence, not against how fresh you would like it to be.

## Using it

The constructor takes one argument, the chain's Uniswap v4 `PoolManager`. The address must carry the `0x10c0` permission bits, so it is deployed with a mined CREATE2 salt (`script/Deploy.s.sol` mines it and resolves the `PoolManager` from the chain id).

Uniswap v4 removed `hookData` from `initialize`, so per-pool parameters arrive out of band. Call `configure` for a pool key whose pool does not exist yet, then initialize. Once the pool exists the terms are final. Until then anyone can call `configure` again for the same key and replace them (including the oracle), so configure and initialize in one transaction (or read `configOf` right before you initialize). The starting price you pass to `initialize` must already be inside the band, with a fresh reference.

```solidity
OracleBandHook hook = new OracleBandHook{salt: salt}(poolManager);

hook.configure(
    key,
    OracleBandHook.Config({
        oracle: IPriceOracle(oracleAddress),
        maxDeviationBps: 200,    // reject prices more than 2% from the reference
        maxStaleness: 3600       // halt swapping if the reference is over an hour old
    })
);

poolManager.initialize(key, startingSqrtPriceX96);
```

`deviation(id)` returns the pool's current distance from its reference in basis points, rounded up, and whether it is inside the band. Rounding always leans toward a larger deviation, so a price outside the band is never reported or traded as inside it. It reverts when the reference is stale, as a swap would.

### Parameters

| Parameter | Type | Units |
| --- | --- | --- |
| `oracle` | `IPriceOracle` | contract with `sqrtPriceX96() returns (uint160 price, uint256 updatedAt)`, `sqrt(token1/token0) * 2**96`. Not the zero address |
| `maxDeviationBps` | `uint32` | basis points (`10000` = 100%). Not zero |
| `maxStaleness` | `uint32` | seconds the reference may age before swapping halts. Not zero |

## What it reverts with

| Error | Meaning |
| --- | --- |
| `InvalidConfig()` | `maxDeviationBps` or `maxStaleness` was zero, or no oracle was given. |
| `OutsideBand(uint256,uint32)` | The pool price is outside the band around the reference. |
| `PoolAlreadyInitialized()` | The pool already exists, so its configuration is final. |
| `PoolNotConfigured()` | The pool was initialized without a configuration for this hook. |
| `ReferenceStale(uint256,uint32)` | The reference price is older than the pool tolerates, so the pool declines to trade. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 3 of the fourteen:

- `afterInitialize`
- `beforeSwap`
- `afterSwap`

Mask: `0x10c0`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # OracleBand
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # risk, oracle, manipulation-resistance, no-admin
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/oracle-band
cd oracle-band
forge build
forge test
```

Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage). The tests were run with Foundry 1.10.1.

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs `PRIVATE_KEY` in the environment and a funded deployer on the target chain. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** The hook extends OpenZeppelin's `BaseHook` from the `uniswap-hooks` library and is tested against a real `PoolManager`. No third party has reviewed it. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

## FAQ

### What is OracleBand?

A Uniswap v4 hook (`OracleBandHook`) that compares the pool price with a reference price from an oracle contract before and after every swap and reverts the swap when the pool is outside a band around that reference.

### How is the deviation measured?

As `|poolPrice / referencePrice - 1|` in basis points. Both prices are `sqrtPriceX96` values, so the ratio is squared (with `FullMath`) before the deviation is taken. Comparing the square roots directly would understate the real deviation by roughly half.

### Why does it check before and after the swap?

The `afterSwap` check stops a swap from leaving the pool outside the band, which is what stops a price walk. The `beforeSwap` check refuses to trade from a price that is already outside it, for example after the reference moved. Because the rule is on the resulting price and not on trade size, splitting a swap into smaller ones does not get around it.

### What happens if the oracle is stale or broken?

Swapping halts. A reference older than `maxStaleness` seconds reverts with `ReferenceStale`, and an oracle call that reverts makes the swap revert. The hook treats a missing answer as a refusal, so the pool inherits the feed's liveness. Set `maxStaleness` from the feed's real publication cadence.

### What happens if the market moves and the pool falls outside the band?

Every swap is rejected, including one that would push the price back toward the reference, until the reference comes back within `maxDeviationBps` of the pool price. Liquidity providers can still withdraw, because liquidity operations are not hooked. Choose the band wide enough for the moves you expect between arbitrage opportunities.

### Which oracle can I use?

Any contract that implements `IPriceOracle`: `sqrtPriceX96()` returning the price as `sqrt(token1/token0) * 2**96` in the pool's own orientation and the timestamp it was published. The repository ships no adapter for a specific feed, so you write or deploy one.

### Can the oracle or the band be changed later?

No. `configure` reverts with `PoolAlreadyInitialized` once the pool exists. Before that it has no one-shot guard, so anyone can call it again for the same key and overwrite the terms, oracle included: configure and initialize in one transaction.

### Which permission bits does it need, and is it deployed or audited?

`afterInitialize`, `beforeSwap` and `afterSwap`: mask `0x10c0`. It is unaudited and this repository lists no live deployment. `forge test` runs 13 tests, and `script/Deploy.s.sol` takes only the `PoolManager` for the current chain.

<!-- three.ws:growth -->
## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/oracle-band/issues) or [start a discussion](https://github.com/nirholas/oracle-band/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
