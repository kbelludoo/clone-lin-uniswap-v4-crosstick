# clone-lin-uniswap-v4-crosstick

Experimental LIN clone of Uniswap v4 `Pool.crossTick`
(uint64-scale leftover of the fee-growth-outside flip plus signed addDelta).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_crosstick/`, `make uniswap-v4-crosstick-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_crosstick.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Growth, liquidity and net are function arguments.

## What this is not

- Not mainnet uint256 Q128 Uniswap v4 crossTick wrapping-sub parity
- Yul assembly, mapping/storage ticks, `unchecked` wrapping subtraction, int24, int128, CustomRevert, FixedPoint128.Q128 are **not executed**
- getFeeGrowthInside, Position.update, LiquidityAmounts, SqrtPriceMath leftovers, FullMath, LiquidityMath, TickMath, TickBitmap, BitMath, LPFeeLibrary, ProtocolFeeLibrary, ParseBytes and SwapMath are cloned separately
- Wrapping token0/token1, INT64_MIN zeroForOne negation, addDelta overflow and invalid direction fail-close
- Upstream Solidity is **hash-pinned, not vendored** (BUSL-1.1)

## Specified leftover

- Flip: `fo' = glo - fo` (checked)
- Double-flip identity: `fo'' = glo - fo' = fo`
- Signed net: `zeroForOne` negates `liquidityNet`; then `L' = addDelta(L, net)`
- glo=100 fo=10 yields fo'=90 recon=10; token0=90 token1=40
- Left-to-right L=1000 net=+500 → 1500; right-to-left L=1500 net=+500 → 1000; drain y=-L → 0

## Upstream pin

- Repo: [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src/libraries/Pool.sol`
- Commit: `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
- Blob: `65a77a20344b700c200ea4d81e1dca050cc5a647` SHA-256 `59c493035ad25d56f24a457e8b40d9d1e3784504b8ff13d171db1eb25c6f128e`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
