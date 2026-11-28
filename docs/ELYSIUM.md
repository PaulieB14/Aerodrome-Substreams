# Aero on Elysium

`substreams.elysium.yaml` is the Elysium build of this package. It uses the **same Rust
code and the same wasm** as the Base build (`substreams.yaml`); only the manifest and the
`map_pools` params differ. The Base manifest and Base output are untouched.

```bash
substreams build
substreams run substreams.elysium.yaml db_out -e mainnet.elysium.streamingfast.io:443 \
  -s 1945551 -t +1000
```

Elysium is Kinetiq's Arbitrum Orbit L2 for Hyperliquid (chain id 99901, HYPE gas, 100 ms
blocks, `sf.ethereum.type.v2.Block` extended blocks served from block 0 by
`mainnet.elysium.streamingfast.io:443`).

## Elysium runs Aero, not Aerodrome v1

Elysium hosts **Aero**, the merged Aerodrome + Velodrome protocol (the Dromos "Metadex"
contracts). Most of the Base package's *event shapes* carry over, but not all:

| | Aerodrome v1 (Base build) | Aero (Elysium) | Handled by |
|---|---|---|---|
| Slipstream `PoolCreated`, `Swap`, `Mint`, `Burn`, `Collect` | same | **same** | unchanged code |
| v2 `Swap`, `Sync`, `Burn` | same | **same** | unchanged code |
| v2 `PoolCreated` | `(token0, token1, bool indexed stable, pool, uint256)` | `(token0, token1, pool, uint256)`, no `stable` flag | `abi/pool_factory_aero.json`; venue read from the emitting factory |
| v2 `Mint` | `(sender, amount0, amount1)` | `(sender, to, amount0, amount1)` | `abi/pool_aero.json`; `recipient` is filled in |
| `FactoryRegistry` | `Approve` / `Unapprove` | `TargetFactoryRegistered`, `GaugeRegistered`, ... | factories are seeded via params instead |
| Gauges/votes | Base `Voter` (`GaugeCreated`, `Voted`, ...) | leaf chain: `LeafVoter`, different events | inactive on Elysium |

Sources for the ABIs: `Dromos-Labs/metadex-public` `V3/src/interfaces/factories/IPoolFactory.sol`,
`.../pools/IPool.sol`, `.../factories/IFactoryRegistry.sol` and
`Dromos-Labs/metadex-slipstream-public` `contracts/core/interfaces/`.

## How a chain is configured

Chain-specific factory addresses are not hardcoded for Elysium. `map_pools` reads
`key=value` tokens from its params string (the same string still carries the Base
extra-stock list `0xaddr:TICKER`, which is ignored here):

* `factory=0x...` : a pool factory trusted from genesis (repeatable)
* `stable_factory=0x...` : a trusted factory whose v2 pools are stable pools

With empty params (the Base default) the built-in Base seed list is used, so Base behaviour
is byte-for-byte what it was. Adding another chain with the same event shapes is a new
manifest with its own `initialBlock` and `factory=` params; adding a chain with new event
shapes needs an ABI as above.

## Verified Elysium addresses and start blocks

Addresses are from Aero's official docs (<https://app.aero.xyz/docs/security/>, "Ethereum,
Ink, Robinhood and Elysium" and "All chains" tables). Deploy blocks were found by binary
search of `eth_getCode` against `https://rpc.elysium.kinetiq.xyz` (archive state works), and
the factories' events were read with `eth_getLogs` on the same RPC.

| Contract | Address | First block with code |
|---|---|---|
| FactoryRegistry | `0xdd1705e23762F4D6e44D8C31BD8Ea80c54612239` | 1,944,910 |
| VolatilePoolFactory (all chains) | `0x8E6a9FCd1d638CC760Ffba397605Fe3355dE76D2` | **1,945,551** |
| StablePoolFactory (all chains) | `0x78589E876edcEbdce72ee3436ab3c9AD3a7cEF2D` | 1,945,557 |
| Slipstream CLFactory (Elysium) | `0xEfd7A089D3057F05189B05f74Ffcf30610c42891` | 1,947,859 |
| GaugeFactory, stable (Elysium) | `0xb89Df768aF2CFE637ceB352c587Fe8edAf491d03` | 1,945,660 |
| GaugeFactory, volatile (Elysium) | `0xf2E6DB898840e0ae91C44E1BDDEA16B50a369862` | 1,945,651 |
| LeafVoter (all chains) | `0x382409fad8503FbCdbB27A4211551fa03e884078` | 1,944,917 |

`initialBlock` is 1,945,551, the first block any v2 pool can exist. The on-chain
FactoryRegistry's `TargetFactoryRegistered` events list exactly the three factories above
(blocks 1,946,531 / 1,946,539 / 1,949,501), which cross-checks the seed list.

Dromos-Labs' public repos (`metadex-public`, `metadex-slipstream-public`) have deployment
files for Arbitrum, Arc, Base, Ethereum, Ink, Optimism and Robinhood but **none for
Elysium**; the Robinhood files carry the same pool factory addresses used here.

## What is inactive on Elysium, and why

* **Coinbase B20 tokenized stocks** (`map_b20_events`, stock registry, stock swaps, daily
  stock volume, corporate actions, multiplier schedule): B20 is Coinbase's token standard
  and exists only on Base. The module's block filter is the Base-only Coinbase token
  factory, so it never runs. The tables stay empty and every `pools.is_stock` / `is_b20`
  is false.
* **Gauges and votes** (`map_gauge_events`, `gauges`, `gauge_status_changes`,
  `gauge_votes`): these come from Aerodrome's Base `Voter`. Elysium is a leaf chain with a
  `LeafVoter` that emits a different event set (`GaugeRegistered`, `GaugesAllocated`, ...).
  Supporting it is a follow-up. The filter is the Base Voter, so the module never runs.
* **Factory auto-discovery** (`map_factories`): the Elysium registry does not emit
  `Approve`/`Unapprove`, so the module is empty. Its block filter is the Base
  FactoryRegistry, which has no code on Elysium, so the map never runs and does not
  scan every 100 ms block. A factory approved later needs a new package version
  (or decoding `TargetFactoryRegistered`, a follow-up).

The sink schema has no chain column, so use one database per chain.

## Measured on mainnet.elysium.streamingfast.io:443

Windowed copies of the manifest (initialBlock raised to the window start), compared with
`eth_getLogs` for the same pools and block range:

| Window | What | Substreams | RPC `eth_getLogs` |
|---|---|---|---|
| 3,611,000 to 3,640,000 | CL pools created | 3 | 3 |
| | CL swaps | 62 | 62 |
| | CL liquidity (mint + burn + collect) | 31 | 31 |
| 3,876,000 to 3,960,000 | pools (1 v2 volatile + 4 CL) | 5 | 5 |
| | v2 swaps | 8 | 8 |
| | v2 syncs | 10 | 10 |
| | v2 mints (with recipient) | 2 | 2 |
| | CL swaps | 16 | 16 |
| | CL liquidity | 4 | 4 |

At the time of writing Elysium has 3 v2 volatile pools, 0 stable pools and 31 Slipstream
pools. No v2 burn and no stable-pool event has occurred in the tested windows, so those
paths are covered by identical topics and unit tests only.
