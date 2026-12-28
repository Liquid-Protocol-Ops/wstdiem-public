# wstDIEM

wstDIEM is an ERC-4626 vault on Base that wraps Venice's DIEM. Every staked DIEM gives $1 of Venice AI
inference credit per day. The vault stakes its DIEM, sells that daily credit to inference buyers, and
compounds the proceeds back into DIEM, so each wstDIEM is worth a growing amount of DIEM.

## How the yield works

1. **Stake.** The vault stakes all deposited DIEM with Venice. The daily credit budget equals the DIEM
   staked and resets at 00:00 UTC.
2. **Sell.** A keeper lists the credit on inference marketplaces and reprices it through the day. Most of
   it sold on Surplus as of 2026-11-27, with a share through our AntSeed seller node (see
   [AntSeed seller identity](#antseed-seller-identity) below); since late December it also sells on Gondola. The budget sells out every day, so revenue is the budget × the price earned per credit.
3. **Compound.** The venue pays USDC. The keeper sends it to that venue's adapter, whose
   `routeYield` swaps USDC → WETH → DIEM and credits the DIEM to the vault, which raises the
   wstDIEM → DIEM rate.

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

## How it compares (Dune, through 2026-11-27; live numbers on the dashboards below)

| Pool | DIEM staked | Net APR to holders, 7d | Net APR to holders, 30d | Net $ per staked DIEM per day, 7d |
|---|---|---|---|---|
| **wstDIEM** | 217.3 | **9.80%** | **10.47%** | **$0.536** |
| AntSeed DIEM pool | 487.1 | 6.68% | 8.75% | $0.366 |
| Diempool sDIEM | 341.8 | 5.82% | 6.96% | $0.318 |

Over the last 7 days wstDIEM paid holders 47% more per staked DIEM than the AntSeed pool and 69% more than
Diempool. The share price is 1.0332 DIEM per wstDIEM (2026-11-28), a net 7.2% a year since launch. The live
numbers are on the [Pooled DIEM vaults compared](https://dune.com/mogcapital/pooled-diem-vaults-compared)
and [wstDIEM vault yield](https://dune.com/mogcapital/wstdiem-vault-yield) dashboards.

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
