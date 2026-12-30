# wstDIEM

wstDIEM is an ERC-4626 vault on Base that wraps Venice's DIEM. Every staked DIEM gives $1 of Venice AI
inference credit per day. The vault stakes its DIEM, sells that daily credit to inference buyers, and
compounds the proceeds back into DIEM, so each wstDIEM is worth a growing amount of DIEM.

## How the yield works

1. **Stake.** The vault stakes all deposited DIEM with Venice. The daily credit budget equals the DIEM
   staked and resets at 00:00 UTC.
2. **Sell.** A keeper sells the credit on three inference marketplaces: Surplus, Gondola and AntSeed (through
   the vault's own seller node, see [AntSeed seller identity](#antseed-seller-identity) below). Each hour it
   gives the next credits to whichever market pays most, and reprices through the day. The budget sells out
   every day, so revenue is the budget × the price earned per credit.
3. **Compound.** The markets pay USDC to the keeper. The keeper sends it to a venue adapter, whose
   `routeYield` swaps USDC → WETH → DIEM and credits the DIEM to the vault, which raises the
   wstDIEM → DIEM rate. Markets pay in batches, often hours or days after the sale, so single days on the
   dashboards are lumpy.

Holders receive the yield net of swap cost and the vault's 5% yield fee (the adapter operator fee has been 0%
since 2026-10-22). The share that reaches holders (the capture ratio) is about 0.94. The deposit fee is 0.05%;
there is no withdrawal fee. Withdrawals go through a redeem queue and take about two days.

## Contracts (Base, chain 8453)

| Contract | Address |
|---|---|
| wstDIEM vault | [`0xe49FA849cB37b0e7A42B2335e333fb99474167ba`](https://basescan.org/address/0xe49FA849cB37b0e7A42B2335e333fb99474167ba) |
| AntSeed adapter (`routeYield`) | [`0xed98A5f4F3AcFd0752A81FDd03DD28b7A44A18b7`](https://basescan.org/address/0xed98A5f4F3AcFd0752A81FDd03DD28b7A44A18b7) |
| Surplus adapter (`routeYield`) | [`0x91b3E39Ef6335D97876AdB4448A998c7cbD3885F`](https://basescan.org/address/0x91b3E39Ef6335D97876AdB4448A998c7cbD3885F) |
| DIEM | [`0xF4d97F2da56e8c3098f3a8D538DB630A2606a024`](https://basescan.org/address/0xF4d97F2da56e8c3098f3a8D538DB630A2606a024) |

## How it compares (Dune, 30 days to 2026-12-28)

| Pool | DIEM staked | Net APR to holders, 30d | Net $ per staked DIEM per day, 30d |
|---|---|---|---|
| Super Seeder (SEED) | 490.5 * | 10.52% * | $0.587 * |
| **wstDIEM** | 221.6 | **10.08%** | **$0.563** |
| AntSeed DIEM pool | 452.7 | 7.36% | $0.411 |
| Diempool sDIEM | 301.8 | 6.19% | $0.345 |
| Agent Zero (A0T) | 1,201.4 | 5.13% | $0.286 |

Net APR counts only inference sales paid on-chain, after each pool's fees. Over 30 days wstDIEM paid holders
37% more per staked DIEM than the AntSeed pool and 63% more than Diempool.

\* Super Seeder is not a vault. It sells individual stakers' own Venice keys through one AntSeed seller and pays
them 85% of each sale, after AntSeed's 4% fee and gas, in its SEED token rather than USDC. Its DIEM is the DIEM on
all participants' keys that day, from [its own feed](https://super-seeder.com/live/capacity.json); the figure
shown is the latest day's. Its sales are read on-chain ([query 9410605](https://dune.com/queries/9410605)) and can
include a small share sold from sellers' USD balances, so its figures may be slightly high.

The share price is 1.0448 DIEM per wstDIEM (2026-12-28): a net 13.9% a year over the last 30 days and 8.3% a year
since launch. Live numbers are on the [wstDIEM](https://dune.com/mogcapital/wstdiem) and
[DIEM vaults compared](https://dune.com/mogcapital/diem-vaults) dashboards.

## In this repo

| Path | What |
|---|---|
| [docs/tracking.md](docs/tracking.md) | Every public Dune dashboard and query, with definitions |
| `antseed.json` | AntSeed seller identity proof (below) |

The keeper that sells the credit and its configuration are private.

## AntSeed seller identity

`antseed.json` proves that the `Liquid-Protocol-Ops` GitHub organization operates the wstDIEM AntSeed seller node
`0x34359F4b0F25C19681073eF2661B6d4d6A46476b` (AntSeed agent 1135044). The node sells a share of the vault's
Venice inference capacity, and its earnings go to wstDIEM holders.
