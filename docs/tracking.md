# Tracking wstDIEM on Dune

Everything below is public and reads raw Base data (DIEM transfers and stakes, USDC transfers, DEX trades).
The test scorecard, per-test traces and the keeper's off-chain day reports are kept in private queries.

## Dashboards

| Dashboard | What it shows |
|---|---|
| [wstDIEM](https://dune.com/mogcapital/wstdiem) | Earnings per credit, daily earnings by market, net APY, share price, withdrawals |
| [DIEM vaults compared](https://dune.com/mogcapital/diem-vaults) | wstDIEM vs Diempool sDIEM, the AntSeed DIEM pool, Agent Zero (A0T) and Super Seeder: stake, revenue, net APR to holders |
| [wstDIEM calculator](https://dune.com/mogcapital/wstdiem-calculator) | What a deposit earned since a given day, and a projection |

## Queries

| ID | What it computes |
|---|---|
| [9036973](https://dune.com/queries/9036973) | Share price (DIEM per wstDIEM) and net APY to holders: 7d, 30d, since launch |
| [9065946](https://dune.com/queries/9065946) | Earnings per credit, daily (the canonical figure): the vault's own sales on Surplus, Gondola and AntSeed, $ per credit, gross APR, 7-day averages |
| [9036967](https://dune.com/queries/9036967) / [9036968](https://dune.com/queries/9036968) | Inference earnings by venue (Surplus, Gondola, AntSeed): daily, and 7d / 30d / lifetime |
| [9369291](https://dune.com/queries/9369291) | Gondola payouts to the keeper, one row per payout |
| [9036974](https://dune.com/queries/9036974) | Withdrawal queue: every redemption request and its status |
| [8922808](https://dune.com/queries/8922808) | Route Yield transactions: yield, stake before, event APR, price, value |
| [8922812](https://dune.com/queries/8922812) | Vault DIEM flows and running stake |
| [8922813](https://dune.com/queries/8922813) | Realized APR by period |
| [8922860](https://dune.com/queries/8922860) | Daily yield, deposits, stake and rolling 7-day APR |
| [8922869](https://dune.com/queries/8922869) | Yield value when received vs at the latest price |
| [8922824](https://dune.com/queries/8922824) | DIEM daily price |
| [8923886](https://dune.com/queries/8923886) | Swap cost, fees and capture ratio per compound |
| [8923888](https://dune.com/queries/8923888) | Keeper revenue (organic vs team top-ups), $ per DIEM per day, implied APR |
| [8940718](https://dune.com/queries/8940718) | Test schedule: each test's lever, start, end and status |
| [8923911](https://dune.com/queries/8923911) | Yield funnel: lifetime, 30 days, 7 days |
| [8929099](https://dune.com/queries/8929099) | Pooled DIEM: daily stake, revenue and $ per DIEM, per pool (materialized as `dune.mogcapital.result_pooled_diem_daily`) |
| [8929113](https://dune.com/queries/8929113) | Pooled DIEM: scorecard (last full day, 7 days, 30 days) |
| [9410605](https://dune.com/queries/9410605) | Super Seeder: daily AntSeed sales, DIEM on its participants' keys, its sellers' share (materialized as `dune.mogcapital.result_super_seeder_daily`) |
| [8929120](https://dune.com/queries/8929120) | Pooled DIEM: each pool's share of all staked DIEM |
| [8939496](https://dune.com/queries/8939496) | Pooled DIEM: net APR to holders per pool, 7 and 30 days |
| [8939523](https://dune.com/queries/8939523) | Pooled DIEM: wstDIEM's lead over each pool, in APR points |

The pooled-DIEM table and queries refresh daily between 01:00 and 02:00 UTC.

## Definitions

- **$ per DIEM per day:** revenue from selling a pool's Venice credit, divided by the DIEM it has staked.
- **Gross APR:** $ per DIEM per day × 365 ÷ DIEM price.
- **Net APR to holders:** gross APR × the share that reaches holders. For wstDIEM that is the measured
  capture ratio (about 0.94 since the operator fee went to 0% on 2026-10-22; about 0.89 before); for
  Diempool and the AntSeed pool it is 90%, after each one's 10% fee. AntSeed stakers also get ANTS
  emissions, which are restricted and unpriced, so they are not counted.
- **Agent Zero (A0T)** is not a DIEM vault: its A0T stakers get the credit, and only what they resell on
  Gondola is counted.
- **Super Seeder** (added 2026-12-30) is not a vault either: it sells stakers' own Venice keys on AntSeed and
  pays them 85% of each sale, after AntSeed's fee and gas, in SEED. Its DIEM is the DIEM on all participants' keys
  each day, from its own feed (`super-seeder.com/live/capacity.json`, self-reported, 45 days kept).
- **Counted when paid:** sales count on the day the market pays USDC on-chain, which can be hours or days
  after the sale, so read the 7-day and 30-day figures rather than single days.
