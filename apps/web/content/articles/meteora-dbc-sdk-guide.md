---
title: "Meteora DBC SDK Guide (2026): Build a Curve Config, Create a Pool and Quote Swaps in TypeScript"
slug: meteora-dbc-sdk-guide
meta_description: "A plain guide to the Meteora DBC TypeScript SDK: install, client setup, program ID, curve config, createConfig2, createPool, swap quotes and migration."
primary_keyword: meteora dbc sdk
secondary_keywords:
  - dynamic bonding curve sdk
  - meteora-ag dynamic-bonding-curve-sdk
  - meteora dbc createConfig2
  - meteora dbc create pool typescript
  - meteora dbc program id
date: 2026-11-30
publish_at: "2026-11-30T17:33:00+07:00"
faq:
  - question: "What is the Meteora DBC SDK?"
    answer: "It is Meteora's TypeScript package, @meteora-ag/dynamic-bonding-curve-sdk, for building Dynamic Bonding Curve integrations: creating configs and pools, quoting and sending swaps, reading pool state, claiming fees and migrating to DAMM v2."
  - question: "Which SDK version should I use?"
    answer: "Meteora's getting started page covers version 2.0.0 or later, which it says matches DBC program 0.2.2, including Token 2022 transfer fees on the base and quote mints."
  - question: "What is the DBC program ID?"
    answer: "Meteora's developer guide lists dbcij3LWUppWqq96dh6gJWwBifmcGfLSB5D4DuSMaqN as the dynamic_bonding_curve program ID on both mainnet and devnet."
  - question: "What is the difference between a config and a pool?"
    answer: "A config is created once by a partner, such as a launchpad, and holds the curve, fees, migration and liquidity settings. A pool is created per token by a creator and points at a config."
  - question: "Do I need the SDK to launch a token on Meteora DBC?"
    answer: "No. Launchpads that run on DBC, such as Highbar, let you launch from a web form using their existing configs. The SDK is for developers building their own launch flows."
---

Our guide to the [Meteora Dynamic Bonding Curve](/articles/meteora-dynamic-bonding-curve-explained) explains what DBC does. This one is for developers who want to use it: the TypeScript SDK, the order of calls, and the settings that trip people up.

Everything below comes from Meteora's developer docs, read on 30 November 2026: the [DBC Developer Guide](https://docs.meteora.ag/developer-guides/dbc/index), [TS SDK Getting Started](https://docs.meteora.ag/developer-guides/dbc/typescript-sdk/getting-started) and [TS SDK Examples](https://docs.meteora.ag/developer-guides/dbc/typescript-sdk/examples). We run Highbar, a launchpad that uses DBC configs. We are not affiliated with Meteora, and the SDK changes over time, so check the [changelog](https://docs.meteora.ag/developer-guides/dbc/changelog) before you ship.

## The moving parts

DBC has a few roles you need to keep straight:

| Role | What it does |
| --- | --- |
| Partner | Creates a **config**: curve, fees, migration and liquidity settings. A launchpad is a partner. |
| Creator | Creates a **pool** for one token, using a partner's config. |
| Trader | Swaps against the pool while the curve is filling. |
| Migration | Moves a completed pool into DAMM v2 liquidity. |

Highbar, for example, is the partner on six fixed configs, one per tier with anti-sniper on or off. Each creator launch makes a new pool on one of them. The config addresses are public in the [Highbar docs](/docs).

## Install and initialise

Per Meteora's getting started page, install the SDK with its Solana dependencies:

```bash
npm install @meteora-ag/dynamic-bonding-curve-sdk @solana/web3.js @solana/spl-token bn.js
```

Version 2.0.0 or later matches DBC program 0.2.2, which adds Token 2022 transfer fee support on base and quote mints. Then create a client:

```typescript
import { Connection } from "@solana/web3.js";
import { DynamicBondingCurveClient } from "@meteora-ag/dynamic-bonding-curve-sdk";

const connection = new Connection(process.env.RPC_URL!, "confirmed");
const client = new DynamicBondingCurveClient(connection, "confirmed");
```

Curve and fee math lives in a separate import, `@meteora-ag/dynamic-bonding-curve-sdk/math`.

### Program ID

The developer guide lists the same program ID on mainnet and devnet:

`dbcij3LWUppWqq96dh6gJWwBifmcGfLSB5D4DuSMaqN`

Test on devnet first. Meteora links the Solana devnet faucet for test SOL.

## Step 1: Build a curve config

The SDK offers curve builders. Meteora's example uses `buildCurveWithCustomSqrtPrices`, which takes explicit price checkpoints. The object it returns groups settings into blocks:

- **token:** token type (SPL Token or Token 2022), decimals, authority option, total supply and leftover. The example uses a 1,000,000,000 supply with six decimals.
- **fee:** base fee mode and schedule, dynamic fee on or off, collect fee mode, creator trading fee percentage and pool creation fee.
- **migration:** migration option (DAMM v2), migration fee and the fee settings of the migrated pool.
- **liquidityDistribution:** how migrated liquidity is split between partner and creator, and how much of each share is permanently locked.
- **lockedVesting:** optional vesting of tokens after migration.
- **activationType:** slot or timestamp.

The fee block is where launch behaviour is decided. Meteora's example uses an exponential fee scheduler starting at 9,000 bps and ending at 120 bps over 60 periods. Per Meteora's [fee scheduler docs](https://docs.meteora.ag/core-products/dbc/fees/fee-scheduler), fixed, linear and exponential schedules are allowed within a 0.25% minimum and 99% maximum, and the old rate limiter mode is deprecated.

## Step 2: Create the config

```typescript
const createConfigTx = await client.partner.createConfig2({
  config: config.publicKey,
  feeClaimer: partner.publicKey,
  leftoverReceiver: partner.publicKey,
  payer: partner.publicKey,
  quoteMint: NATIVE_MINT,
  ...curveConfig,
});
```

The docs note the transaction must be signed by the payer and by the new config keypair. `createConfig2` is also the path for Token 2022 transfer fees: you pass `transferFeeParameters` here, and older `create_config` calls reject quote mints with a non-zero transfer fee.

## Step 3: Create a pool

A creator then makes a pool on that config:

```typescript
const createPoolTx = await client.creator.createPool({
  baseMint: baseMint.publicKey,
  config: config.publicKey,
  name: "TEST",
  symbol: "TEST",
  uri: "https://example.com/token.json",
  payer: creator.publicKey,
  poolCreator: creator.publicKey,
});
```

You can derive the pool address with `deriveDbcPoolAddress(quoteMint, baseMint, config)`. The SDK reference also lists combined helpers such as `createConfigAndPool` and `createConfigAndPoolWithFirstBuy`.

## Step 4: Quote and swap

Quotes need the pool state, the config state and the current point (slot or timestamp, matching the config's activation type). The examples use `client.pool.swapQuote2` and `client.pool.swap2`, with:

- `swapBaseForQuote: false` for a buy,
- a `swapMode` of ExactIn, ExactOut or PartialFill,
- `slippageBps` for the quote and `minimumAmountOut` for the swap.

For Token 2022 mints, `getSwapQuoteTransferFees` adds the transfer fee inputs so the quote shows what the user actually pays and receives.

**PartialFill** is worth knowing: Meteora suggests it when a final buy may cross the migration threshold before using the full input amount.

## Step 5: Read progress and claim fees

The state client exposes curve progress and fee metrics, for example `getPoolQuoteTokenCurveProgress`, `getPoolFeeMetrics` and `getPoolFeeBreakdown`. Partners and creators claim with `claimPartnerTradingFeeToReceiver` and `claimCreatorTradingFeeToReceiver`.

Per Meteora's [fees page](https://docs.meteora.ag/core-products/dbc/fees/overview), trading fees can be claimed as they accrue and do not need to wait for migration.

## Step 6: Migration

When the curve completes, the pool migrates to DAMM v2. The SDK sequence is an optional `createLocker` followed by `migrateToDammV2`. Meteora also runs a migration keeper on mainnet that migrates eligible completed pools under conditions listed in its developer guide, and offers a Manual Migrator for mainnet and devnet. DAMM v1 migration is deprecated for new configs.

Our [DAMM v2 guide](/articles/meteora-damm-v2-explained-token-graduation) explains what the migrated pool looks like.

## Gotchas

- **Use DAMM v2 and a scheduler.** New configs reject rate limiter mode and DAMM v1 migration.
- **Fee units.** Fees are stored as numerators over 1,000,000,000, so percentages become large integers.
- **Activation type matters.** Slot and timestamp schedules count differently.
- **Token 2022 needs care.** Transfer fees add config restrictions, and some quote mints need a token badge from Meteora.
- **Keys.** Example scripts use generated keypairs. In production, keep signing keys out of code and repositories.

## If you just want to launch a token

You do not need the SDK to launch on DBC. Launchpads built on it, including Highbar, run their own configs so you only fill in a form. On Highbar you pick a tier (85, 150 or 250 SOL), choose whether the anti-sniper fee is on, add an optional dev buy and sign, all from the [launch page](/launch) or from a post with the [Highbar Chrome extension](https://chromewebstore.google.com/detail/oioebamfkpahdnjkbbmldepkackabhed).

## Summary

The Meteora DBC SDK follows a clear order: build a curve config, create it as a partner with `createConfig2`, create pools as creators, quote and swap with `swapQuote2` and `swap2`, read state and claim fees, then migrate to DAMM v2. Most mistakes come from fee units, activation types and Token 2022 rules, so test on devnet and read Meteora's changelog before going live.
