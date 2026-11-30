---
title: "Meteora DBC Fee Scheduler Explained: Fixed, Linear and Exponential Anti-Sniper Fees (Plus the Deprecated Rate Limiter)"
slug: meteora-dbc-fee-scheduler-explained
meta_description: "How the Meteora DBC fee scheduler works: fixed, linear and exponential base fees, cliff fee, periods, reduction factor, bounds and the old rate limiter."
primary_keyword: meteora dbc fee scheduler
secondary_keywords:
  - meteora dbc anti-sniper
  - dbc exponential fee scheduler
  - dbc linear fee scheduler
  - meteora dbc rate limiter
  - meteora dbc dynamic fee
date: 2026-11-30
publish_at: "2026-11-30T11:06:00+07:00"
faq:
  - question: "What is the Meteora DBC fee scheduler?"
    answer: "It is the part of a Dynamic Bonding Curve config that controls how the base trading fee changes after a pool opens. Meteora's docs describe three behaviours: fixed, linear and exponential."
  - question: "What is the difference between linear and exponential scheduling?"
    answer: "Linear scheduling lowers the fee by the same amount each period. Exponential scheduling lowers it by a percentage of the current fee each period, so it drops faster at the start and then tapers."
  - question: "What are the fee limits on a DBC pool?"
    answer: "Meteora's docs set a 0.25% minimum base fee for bonding-phase configs and a 99% cap on the total trading fee."
  - question: "Can new DBC pools still use the rate limiter?"
    answer: "No. Meteora's docs say rate limiter mode is deprecated: new configs and pools reject it, though existing rate-limiter pools can still be quoted and traded."
  - question: "Which scheduler does Highbar use?"
    answer: "Highbar's anti-sniper configs use an exponential decay: 25% at launch, falling by 5.22% of the current value every second for 60 seconds to about 1%. Anti-sniper is off by default, and with it off the fee is a flat 1%."
---

Most Solana launchpads built on Meteora's Dynamic Bonding Curve (DBC) never mention the fee scheduler by name, but it decides what the first buyers of a token pay. If you have seen a launch where the fee starts at 25% or 90% and drops within a minute, you have seen a DBC fee scheduler at work.

This guide explains the scheduler as Meteora documents it, with the formulas in plain words, and shows how one launchpad, Highbar, uses it. Sources are Meteora's [DBC Fee Scheduler](https://docs.meteora.ag/core-products/dbc/fees/fee-scheduler) and [DBC Fees](https://docs.meteora.ag/core-products/dbc/fees/overview) pages, read on 30 November 2026.

## Where the scheduler sits

Meteora's docs describe every DBC trade fee as two layers:

**Trading fee = base fee + dynamic fee**

The **base fee** is required and is shaped by the scheduler. The **dynamic fee** is optional and reacts to volatility. Everything in this article is about the base fee unless stated otherwise.

The fee is then split. Per the DBC Fees page, Meteora's protocol receives 20% of the total trading fee, a referral (when present) receives 20% of that protocol share, and the rest is divided between the partner (the launchpad) and the creator according to the config.

For a wider explanation of what DBC is, see our [Meteora DBC explainer](/articles/meteora-dynamic-bonding-curve-explained).

## The four scheduler settings

Meteora lists four core settings:

| Setting | What it means |
| --- | --- |
| Cliff fee | The starting fee when trading opens |
| Number of periods | How many reductions can happen |
| Period frequency | How long each period lasts |
| Reduction factor | How much the fee drops each period |

The schedule is measured from the pool's **activation point**, which can be a slot or a timestamp depending on the config. If any of the three schedule fields is non-zero, all three must be non-zero.

## The three behaviours

### Fixed

The fee stays at the cliff fee for every trade. On-chain this is not a separate mode. It is a scheduler with period frequency, number of periods and reduction factor all set to zero. Meteora suggests it for "simple launches with predictable fee messaging."

### Linear

The fee falls by the same amount each period:

**Fee = cliff fee − (periods passed × reduction factor)**

Meteora compares it to a staircase and calls it the easiest decaying fee to communicate.

*Illustrative example (not a real config):* a cliff fee of 25% with a reduction of 0.4 percentage points per second over 60 seconds would read 25%, 21%, 17%, 13%, 9%, 5% and finally 1% at ten-second marks.

### Exponential

The fee falls by a percentage of its current value each period:

**Fee = cliff fee × (1 − reduction factor) ^ periods passed**

This drops faster early and then tapers. Meteora says it suits launches "that want stronger early protection and faster early relief."

## A real exponential schedule: Highbar

Highbar's anti-sniper configs use exponential decay. Per the [Highbar docs](/docs):

- Start fee: 25% of the trade, the moment the pool goes live.
- Decay: 60 steps of one second. Each second the fee drops by 5.22% of its current value.
- End fee: about 1% after 60 seconds, the normal curve fee.
- The creator's dev buy in the launch transaction pays the normal minimum fee.
- It is **off by default**. With it off, the fee is a flat 1% from the first trade.

| Seconds after launch | 0 | 10 | 20 | 30 | 45 | 60 |
| --- | --- | --- | --- | --- | --- | --- |
| Fee | 25% | 14.63% | 8.56% | 5.01% | 2.24% | 1% |

You can check the shape with the formula: 25% × (1 − 0.0522)^60 comes out at about 1%. Compare that with the linear example above. Both start at 25% and end at 1%, but at 20 seconds the linear one is still at 17% while the exponential one is at 8.56%.

Highbar runs six fixed DBC configs, one per tier with anti-sniper on or off, and lists their addresses in the docs so anyone can inspect them on Solscan. The [anti-sniper fee guide](/articles/anti-sniper-fee-solana-token-launch) covers the worked fee arithmetic for a buyer.

## Fee bounds

Meteora's docs set two limits for the bonding phase:

- **Minimum base fee:** 0.25%.
- **Maximum total fee:** 99%, after base and dynamic fees are added.

Fee rates are stored as numerators over 1,000,000,000, so 0.25% is stored as 2,500,000. That is why some launchpads end up with odd-looking shares. Highbar's docs note, for example, that its Higher tier is stored as 62% of the non-Meteora fee because the program only accepts whole numbers.

Meteora's own TypeScript SDK example builds an exponential schedule with a starting fee of 9,000 basis points (90%) falling to 120 basis points (1.2%) over 60 periods and 60 seconds. That shows how aggressive a cliff fee can be within the bounds.

## The deprecated rate limiter

DBC used to offer a third base fee mode, the [rate limiter](https://docs.meteora.ag/core-products/dbc/fees/rate-limiter), which raised the fee with buy size instead of time. Small buys paid the starting fee and larger buys paid a higher average fee during a window of up to 12 hours.

Meteora now marks it as deprecated. New configs and pools reject it, while existing rate-limiter pools can still be quoted and traded. For buy-size protection, the docs suggest a high starting scheduler fee or dynamic fees instead.

## Dynamic fees on top

The optional [dynamic fee](https://docs.meteora.ag/core-products/dbc/fees/dynamic-fees) tracks recent price movement with a volatility accumulator and adds to the base fee when the market moves hard, then decays as it calms down. Meteora notes that its SDK helpers design the dynamic fee around a maximum of up to 20% of the base fee, so a 1% base fee could reach up to 1.2%. The 99% total cap still applies.

## Not every DBC launchpad uses a scheduler

The scheduler is optional. Bags, another launchpad on DBC, says in its [fee customisation docs](https://docs.bags.fm/how-to-guides/customize-token-fees) that no current Bags config type uses a base-fee scheduler, so its fees are flat per mode. That is a design choice, not a flaw: flat fees are simpler to read.

## What a scheduler can and cannot do

A decaying fee makes being first expensive, which narrows the edge of bots that buy in the opening seconds. It does not:

- stop a buyer who is willing to pay the fee,
- stop someone from waiting a minute and buying then,
- stop coordinated buys from many wallets after the decay ends,
- say anything about the token's future price.

## How to check a launch before you trade

1. Find the pool's config on an explorer or the launchpad's docs.
2. Check whether the base fee is fixed or scheduled, and the cliff fee.
3. Note how long the decay lasts.
4. If you trade from X with the [Highbar Chrome extension](https://chromewebstore.google.com/detail/oioebamfkpahdnjkbbmldepkackabhed), the popup shows fees before each trade, and the token page shows the live fee while a decay runs.
5. Creators can pick anti-sniper on or off on the [launch page](/launch).

## Summary

The Meteora DBC fee scheduler controls a pool's base fee over time: fixed, linear or exponential, within a 0.25% minimum and a 99% cap. The old rate limiter is deprecated for new pools, and dynamic fees can sit on top. A scheduler is a cost on early trades, not a safety feature, so read the numbers before you buy in the first minute.
