---
title: "Memecoin Token Supply Explained: Why So Many Solana Memecoins Have 1 Billion Tokens"
slug: memecoin-token-supply-explained
meta_description: "Why do Solana memecoins use a 1 billion supply? How supply, decimals and price set market cap, what launchpads use, and what supply does not tell you."
primary_keyword: memecoin token supply
secondary_keywords:
  - why memecoins have 1 billion supply
  - solana token decimals explained
  - total supply vs circulating supply memecoin
  - pump.fun 1 billion supply
  - token supply and market cap
date: 2026-11-30
publish_at: "2026-11-30T20:08:00+07:00"
faq:
  - question: "Why do so many Solana memecoins have a 1 billion supply?"
    answer: "Mostly convention set by launchpads. Pump.fun calculates market cap as price times 1 billion tokens, Meteora's SDK example uses a 1,000,000,000 supply, and Highbar and the Bags default mode use 1 billion too. A shared number makes prices and market caps easy to compare."
  - question: "Does a bigger supply make a token cheaper or better?"
    answer: "No. Market cap is price times supply, so a larger supply simply means a lower price per token for the same market cap. A low unit price says nothing about value."
  - question: "What are token decimals?"
    answer: "Decimals set how finely a token can be divided. A token with 6 decimals stores amounts as whole units of 0.000001 tokens, so 1 billion tokens is 1,000,000,000,000,000 raw units on chain."
  - question: "Can the supply of a memecoin change after launch?"
    answer: "Only if someone still holds the mint authority, or tokens are burned. Check the mint authority in an explorer. On Highbar, mint authority is off, so no new tokens can be minted."
  - question: "What is the supply of a Highbar token?"
    answer: "Every Highbar token has 1,000,000,000 supply with 6 decimals. 20% goes into the DAMM v2 pool at migration, and the rest is sold on the bonding curve. There is no team allocation."
---

Look at almost any new Solana memecoin and you will see the same total supply: **1,000,000,000 tokens**. It is not a law of Solana. It is a convention, and understanding why it exists helps you read prices, market caps and charts without being fooled by big or small numbers.

This guide explains how supply, decimals and price fit together, what popular launchpads use, and what supply does and does not tell you.

## Supply, price and market cap

Three numbers are tied together:

**Market cap = price per token × supply**

Pump.fun states this directly on its [fees page](https://pump.fun/docs/fees): "The market cap is calculated as the current price of the token in SOL or USDC multiplied by 1 billion tokens."

That formula is why supply on its own means little. Two tokens with the same market cap can have wildly different unit prices:

| Supply | Market cap | Price per token |
| --- | --- | --- |
| 1,000 | 100 SOL | 0.1 SOL |
| 1,000,000,000 | 100 SOL | 0.0000001 SOL |

The second token is not "cheaper" in any meaningful sense. Each token is a smaller slice of the same total value. Our guide to [market cap vs liquidity](/articles/memecoin-market-cap-vs-liquidity) explains why market cap is not the same as money you can actually sell into.

## Why 1 billion became the default

### Launchpads standardised it

Most memecoins are created on launchpads, and the launchpad decides the supply, not the creator:

- **Pump.fun** prices graduated coins by multiplying price by 1 billion tokens, per its fees page.
- **Meteora DBC**, the curve behind several launchpads, uses `totalTokenSupply: 1_000_000_000` with 6 decimals in its [SDK example](https://docs.meteora.ag/developer-guides/dbc/typescript-sdk/examples), though partners can choose other values.
- **Bags** says its Default mode keeps a one-billion-token base supply, while its Price Mode launches with a 1,000 token supply, per the [Bags fee configuration guide](https://docs.bags.fm/how-to-guides/customize-token-fees).
- **Highbar** launches every token with 1,000,000,000 supply and 6 decimals, per the [Highbar docs](/docs).

When most tokens share one supply, traders can compare market caps by glancing at prices, and charts and bots can assume one shape.

### Small unit prices are a habit

A billion-token supply makes each token cost a tiny fraction of a cent at launch. Many traders are used to that. It is a presentation habit, not an advantage, as the table above shows.

### It fits comfortably on chain

A Solana mint stores supply as a whole number of the smallest unit, and Solana's [mint documentation](https://solana.com/docs/tokens/basics/create-mint) shows supply and decimals as fields on the mint account. The SPL Token program stores amounts as 64-bit unsigned integers, whose maximum per the [Rust docs](https://doc.rust-lang.org/std/primitive.u64.html) is 18,446,744,073,709,551,615. With 6 decimals, 1 billion tokens is 1,000,000,000 × 1,000,000 = 1,000,000,000,000,000 raw units, far below that limit.

## Decimals explained

Decimals set how finely a token can be divided:

- **6 decimals**: the smallest unit is 0.000001 tokens.
- **9 decimals**: the smallest unit is 0.000000001 tokens. SOL itself uses 9, which is why 1 SOL is 1,000,000,000 lamports.

Wallets and explorers divide the raw on-chain number by 10 to the power of decimals before showing it to you. If a tool shows a balance a million times too big or too small, it is usually reading decimals wrong.

Decimals are fixed when the mint is created.

## Total supply, circulating supply and where tokens sit

Total supply is only the start. What matters more is where those tokens are.

### On a bonding curve launch

On a curve launchpad, the supply is split between the curve and the liquidity added at graduation. On Highbar, per the docs, 20% of supply goes into the DAMM v2 pool at migration and the rest is sold on the bonding curve. There is no team allocation and no presale. Creators get tokens only by buying, including an optional [dev buy](/articles/dev-buy-solana-memecoin-explained) in the launch transaction.

### After launch

Look at the holder list in an explorer:

1. **The pool.** Tokens in the liquidity pool are available to buy.
2. **Large wallets.** A few wallets holding a big share can move the price when they sell.
3. **Locks.** Tokens in a locker are held until their unlock date, then can be sold.
4. **Burns.** Burned tokens reduce supply for good.

Concentration in a few wallets tells you more about risk than the total supply ever will.

## Can supply change?

Supply can only grow if someone holds the **mint authority**. If it is revoked, no new tokens can be minted. Our guide to [mint authority and freeze authority](/articles/mint-authority-freeze-authority-solana-explained) shows how to check it.

Supply can shrink through burns. Neither of these changes what any single token is worth by itself.

On Highbar, mint authority is off and metadata is immutable for every token.

## What supply does not tell you

- **Not value.** A low price per token is not a discount.
- **Not safety.** A fixed supply with mint authority off removes one risk, not all of them.
- **Not liquidity.** Market cap is price times supply. Sellable depth is a separate number.
- **Not fairness.** How the supply was acquired, by whom and when, matters more.

None of this is investment advice. Tokens can go to zero.

## Supply on Highbar at a glance

| Property | Value |
| --- | --- |
| Total supply | 1,000,000,000 |
| Decimals | 6 |
| Mint authority | Off |
| Metadata | Immutable |
| Into the DAMM v2 pool at migration | 20% |
| Token standard | SPL Token |

You can create a token with these settings on the [launch page](/launch), or from an X post with the [Highbar Chrome extension](https://chromewebstore.google.com/detail/oioebamfkpahdnjkbbmldepkackabhed).

## Summary

Most Solana memecoins use 1 billion tokens because launchpads standardised it, it gives familiar tiny unit prices, and it fits easily in Solana's 64-bit amounts. Market cap is price times supply, so supply alone tells you nothing about value. Check decimals, the mint authority and where the tokens actually sit instead.
