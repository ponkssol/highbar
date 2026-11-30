---
title: "Bags API Explained (2026): Launch a Token, Set Fee Sharing and Read Data With the Bags.fm API"
slug: bags-api-explained
meta_description: "How the Bags.fm API works: API keys, rate limits, Token Launch v2, fee share configs, deployer share, fee modes and partner keys, sourced from Bags docs."
primary_keyword: bags api
secondary_keywords:
  - bags.fm api
  - bags api launch token
  - bags fee share config
  - bags partner key
  - bags api rate limit
date: 2026-11-30
publish_at: "2026-11-30T12:17:00+07:00"
faq:
  - question: "Does Bags have a public API?"
    answer: "Yes. Bags publishes API documentation at docs.bags.fm. You can launch tokens, configure fee sharing, trade and read data such as lifetime fees and token creators, using an API key from dev.bags.fm."
  - question: "What is the Bags API rate limit?"
    answer: "Bags' docs list 5,000 requests per hour per user and per IP, applied across all of your API keys. Responses include X-RateLimit-Remaining and X-RateLimit-Reset headers."
  - question: "What are the steps to launch a token with the Bags API?"
    answer: "The Token Launch v2 flow in Bags' docs is: create token metadata, create a fee share config, request the token creation transaction, sign it and broadcast it."
  - question: "What is the Bags deployer share?"
    answer: "For new SOL fee-share v2 configs, the payer of the fee share config is registered as the deployer and receives 25% of the gross claimers pool. The configured recipients split the remaining 75%."
  - question: "Is Highbar affiliated with Bags?"
    answer: "No. Highbar is a separate Solana launchpad that also uses Meteora's Dynamic Bonding Curve. This guide only summarises Bags' public documentation."
---

Searches for "letsbonk api" and similar terms show that a lot of builders want to launch tokens from code rather than a web form. Bags is one of the Solana launchpads with a full public API, documented at [docs.bags.fm](https://docs.bags.fm). This guide summarises what that API offers, how a launch works through it, and the fee rules a developer needs to understand before shipping anything.

Everything here comes from Bags' own documentation as read on 30 November 2026. We run Highbar, a different launchpad on Meteora's Dynamic Bonding Curve. We are not affiliated with Bags, and Bags may change its API at any time, so treat its docs as the source of truth.

## What the Bags API does

Per Bags' [FAQ](https://docs.bags.fm/faq/what-is-bags-api), the API lets you:

- **Launch tokens** on Solana.
- **Configure fee sharing** between creators and fee claimers.
- **Read analytics**, such as token lifetime fees and creator information.
- **Query state**, such as pool configurations and token data.

The docs index also lists guides for trading tokens, claiming fees, partner keys, launch intent URLs that pre-fill the Bags launch form, a command-line tool, and paying fees out to X Money, Cash App or Venmo.

## Getting access

From the [getting started page](https://docs.bags.fm/index):

1. Sign in at dev.bags.fm and open the API Keys section.
2. Create a key. Each user can create up to 10.
3. Send it in the `x-api-key` header with every request to `https://public-api-v2.bags.fm/api/v1/`.

Keys can be revoked at any time from the same dashboard, which stops every request using them immediately.

### Rate limits

| Rule | Value |
| --- | --- |
| Limit | 5,000 requests per hour, per user and per IP |
| Scope | Across all of your API keys |
| Headers | `X-RateLimit-Remaining`, `X-RateLimit-Reset` |

Bags suggests spreading requests evenly through the hour and using exponential backoff on failures.

## The Token Launch v2 flow

Bags' [launch guide](https://docs.bags.fm/how-to-guides/launch-token) uses its TypeScript SDK, which calls these documented endpoints:

| Step | Endpoint |
| --- | --- |
| 1. Create metadata | `POST /token-launch/create-token-info` |
| 2. Look up social fee claimers (optional) | `GET /token-launch/fee-share/wallet/v2` |
| 3. Create the fee share config | `POST /fee-share/config` |
| 4. Get the creation transaction | `POST /token-launch/create-launch-transaction` |
| 5. Sign and broadcast | Your wallet and RPC |

Two things stand out:

- **Fee sharing is required.** Token Launch v2 needs a fee share configuration. By default the example gives the recipient pool to the creator, but you can add more fee claimers.
- **The guide uses Jito bundle helpers.** Bags notes these SDK helper endpoints are not documented in the public docs set.

### A note on private keys

The example script reads a base58 private key from a `.env` file so it can sign. That is normal for server-side scripts, but it means the key sits on disk. Use a dedicated wallet that holds only what the launch needs, keep `.env` out of version control, and never paste a main wallet's key into a script. Our [burner wallet guide](/articles/burner-wallet-solana-memecoin-trading) explains why a separate wallet helps.

## How fees work through the API

### Fee share and the deployer share

From Bags' [fee customisation page](https://docs.bags.fm/how-to-guides/customize-token-fees):

- Trading fees are split into a **platform pool**, a **gross claimers pool** and, after migration, sometimes a **compounding** share that goes back into pool liquidity.
- For new SOL fee-share v2 configs, the wallet that pays for the fee share config is registered as the **deployer** and gets **25% of the gross claimers pool**. The configured recipients split the other 75%, using a `basisPointsArray` that totals 10,000.
- With no compounding, a 2% fee therefore gives 1% to the platform, 0.25% to the deployer and 0.75% to the configured recipients.

The launch guide warns to choose that payer deliberately, because a later launch wallet does not replace it.

### Fee modes

You pick a mode with the optional `bagsConfigType` parameter. Bags lists seven SOL fee modes. A few examples:

| Mode | Before migration | After migration |
| --- | --- | --- |
| Default | 2% | 2% (25% of it compounded) |
| ~0% Fee Mode | 1% | 0.25% |
| 1% Fee Mode | 0.25% | 1% |
| Paper Hand Tax Mode | 10% | 10% |

Other modes change supply rather than fees: Low Float locks 96% of supply, Drop Mode locks 85%, and Price Mode launches with a 1,000-token supply. If you omit `bagsConfigType`, Default is used. Our [Bags fees guide](/articles/bags-fm-fees-explained) covers what these modes mean for traders.

Bags also says none of its current config types use a base-fee scheduler, so the `enableFirstSwapWithMinFee` flag has no effect today.

### Partner keys

A [partner key](https://docs.bags.fm/how-to-guides/create-partner-key) lets an app earn a share of fees from tokens launched through it. Bags' docs say the default partner share is 25% (2,500 bps) of fees from those tokens, each wallet can hold only one partner key, and the partner share comes out of the platform pool, not the claimers pool.

## Common pitfalls

- **Rate limits are per user and per IP.** Several services behind one IP share a budget.
- **The deployer is fixed at config time.** Pay for the config from the wallet you want registered.
- **Basis points must total 10,000** for the recipient split.
- **Fee modes are presets.** You choose a mode, you do not set arbitrary rates.
- **Undocumented helpers can change.** Bundle and tip helpers are outside the documented set.

## How this compares with launching on Highbar

Highbar has not published launch API documentation: its API docs page says public API docs are coming soon. Today, tokens are launched from the [launch page](/launch) with your own wallet, or from a post with the [Highbar Chrome extension](https://chromewebstore.google.com/detail/oioebamfkpahdnjkbbmldepkackabhed). Highbar's [docs](/docs) say its public API serves the same data the app shows, and every payout, buyback and burn links its transaction.

The fee model is also simpler and fixed: a 1% curve fee on every tier, split between the creator, the platform and Meteora, with three migration targets (85, 150 or 250 SOL) and an optional anti-sniper fee. There is no fee-share config to set up; the creator's share follows the tier.

Which suits you depends on the job. If you are building an app that launches tokens for users and shares fees with them, Bags' documented API is designed for that. If you want to launch one token by hand on a fixed Meteora config, a form is enough.

## Summary

The Bags API gives developers token launches, fee sharing, trading and analytics behind an API key with a 5,000 requests per hour limit. Launches follow a five-step v2 flow that always includes a fee share config, a 25% deployer share for new SOL configs, and a choice of seven fee modes. Read Bags' docs before you build, keep signing keys in a dedicated wallet, and test with small amounts first.
