---
title: "FOMO App Fees Explained (2026): Solana Fee Bands, Routes, Referral Discount and What a Trade Really Costs"
slug: fomo-app-fees-explained
meta_description: "FOMO app fees explained from its help centre: Solana fee bands and routes, 0.50% on other chains, the referral discount, gas cover and pool fees on top."
primary_keyword: fomo app fees
secondary_keywords:
  - fomo trading fees
  - fomo solana fee
  - fomo referral discount
  - fomo vs trading extension fees
  - fomo.family fees
date: 2026-11-30
publish_at: "2026-11-30T14:57:00+07:00"
faq:
  - question: "How much does FOMO charge per trade?"
    answer: "Per FOMO's help centre, trades on Base, BNB Chain, Monad, Robinhood Chain, Ethereum, Arc and Elysium pay 0.50% plus network fees. On Solana the fee depends on the route: on the lowest-fee route it is 0.10 USDC under 5 USDC, 2% from 5 to 47.50 USDC, 0.95 USDC from 47.50 to 190 USDC and 0.50% above that; on other routes it is 0.50% with a 0.95 USDC minimum."
  - question: "Does FOMO pay Solana gas?"
    answer: "Yes. FOMO's help centre says that on Solana it covers network gas, priority fees and token rent. On other networks you pay network fees on top of FOMO's fee."
  - question: "Does a FOMO referral code lower fees?"
    answer: "Signing up with a referral code gives a 10% discount on the standard rate, from 0.50% to 0.45%. FOMO says it does not apply to the 0.05% rate on major tokens or to the fixed amounts on small Solana trades."
  - question: "Do pool fees still apply when I trade through FOMO?"
    answer: "Yes. FOMO's fee is its own. The pool or launchpad fee is still charged on-chain, for example 1.25% on a pump.fun bonding curve or 1% on a Highbar curve. Pump.fun's fees page says its app Platform Fee does not apply when you trade through another interface."
  - question: "How does this compare with the Highbar extension?"
    answer: "The Highbar Chrome extension adds 0.02% of the SOL amount on extension trades, on top of the pool fee. You pay Solana network fees yourself, and wallet keys are stored on your device, according to its Chrome Web Store listing."
---

FOMO is a multi-chain trading app that a lot of memecoin traders now use alongside, or instead of, terminals and wallets. Its fee is not one number on Solana, which is why "FOMO app fees" is a common search. This guide lays out FOMO's fees as its own help centre describes them, works through a few example trade sizes, and shows what else you pay on top.

All FOMO figures below come from FOMO's [Trading fees on fomo](https://help.fomo.family/en/articles/14436214-trading-fees-on-fomo) and [referral code](https://help.fomo.family/en/articles/15171268-how-referral-codes-and-fee-discounts-work) articles, read on 30 November 2026. We run Highbar, a Solana launchpad with its own Chrome extension for trading from X. We are not affiliated with FOMO, and we include our own fees for comparison, not as a ranking.

## FOMO's fee in one table

| Where | FOMO fee |
| --- | --- |
| Solana, lowest-fee route, under 5 USDC | 0.10 USDC flat |
| Solana, lowest-fee route, 5 to 47.50 USDC | 2% |
| Solana, lowest-fee route, 47.50 to 190 USDC | 0.95 USDC flat |
| Solana, lowest-fee route, 190 USDC and up | 0.50% |
| Solana, other routes | 0.50%, with a 0.95 USDC minimum |
| Base, BNB Chain, Monad, Robinhood Chain, Ethereum, Arc, Elysium | 0.50% plus network fees |
| Select major tokens | 0.05%, with a minimum on smaller trades |

## Why Solana has routes

FOMO says that on Solana the fee depends on which route is available when your trade goes through, and that "the same size trade can carry a different fee at different moments." On the lowest-fee route you get the banded schedule. On other routes the fee is a flat 0.50% with a 0.95 USDC minimum.

In practice that means small Solana trades can cost noticeably different amounts. Always read the fee line on the confirm screen. FOMO notes the summary shows its fee as the rate or minimum that applies, and that the app asks for confirmation when the network fee is a large share of the trade.

## Worked examples on Solana

These are calculated from FOMO's published bands. They cover FOMO's fee only, not the pool fee, slippage or price impact.

| Trade size | Lowest-fee route | Effective rate | Other routes | Effective rate |
| --- | --- | --- | --- | --- |
| 3 USDC | 0.10 USDC | 3.33% | 0.95 USDC | 31.7% |
| 20 USDC | 0.40 USDC | 2.00% | 0.95 USDC | 4.75% |
| 100 USDC | 0.95 USDC | 0.95% | 0.95 USDC | 0.95% |
| 500 USDC | 2.50 USDC | 0.50% | 2.50 USDC | 0.50% |

Two patterns stand out. Very small trades carry high effective rates on either route because of the flat amounts and minimums. Above 190 USDC, both routes converge on 0.50%.

## Gas, priority fees and rent

On Solana, FOMO says it covers network gas, priority fees and token rent, so you do not pay them separately. Token rent is the one-time cost of opening a token account the first time you buy a token. On every other network you pay network fees on top of FOMO's 0.50%.

That is a real convenience on Solana, where a priority fee during a busy launch can be a meaningful share of a small trade. Our guide to [Solana priority fees and Jito tips](/articles/solana-priority-fees-memecoin-trading) explains how those costs normally add up.

## Discounts and referrals

- **Referral discount.** Signing up with a referral code takes 10% off the standard rate: 0.50% becomes 0.45%. The discount does not apply to the 0.05% major-token rate or the fixed amounts on small Solana trades.
- **When you can apply it.** Only until your first trade.
- **What the referrer earns.** FOMO says the referrer earns 25% of your trading fees, paid out of the fee you already pay, so it adds nothing to your cost.
- **Major tokens.** Select major tokens carry a lower 0.05% rate, shown on the token page, with a minimum on smaller trades.

## Fees FOMO does not set

FOMO's fee is only one layer. The trade also pays whatever the pool or launchpad charges on-chain, and FOMO's help centre notes that some tokens carry their own contract-level tax, which the app shows as a separate token tax row.

For example:

- **A pump.fun bonding-curve coin.** Pump.fun's [fees page](https://pump.fun/docs/fees) lists a 1.25% curve fee. It also says its own 0.45% Platform Fee (0.40% with a referral) applies only to trades in the pump.fun web and mobile apps, not to trades through another interface.
- **A Highbar curve coin.** The pool charges 1% on every curve trade, or a decaying anti-sniper fee for the first 60 seconds if the creator turned it on, per the [Highbar docs](/docs).

So the full cost of a trade is roughly: pool fee + app fee + network costs (if not covered) + slippage and price impact.

## FOMO vs trading from X with an extension

Different tools fit different habits. Here is how FOMO's model compares with the [Highbar Chrome extension](https://chromewebstore.google.com/detail/oioebamfkpahdnjkbbmldepkackabhed), using each product's own published terms.

| | FOMO | Highbar extension |
| --- | --- | --- |
| Where you trade | FOMO app and web | Posts on X, via a popup |
| App fee | Bands on Solana, 0.50% elsewhere | 0.02% of the SOL amount |
| Solana network fees | Covered by FOMO | Paid by you; you set the priority fee |
| Chains | Eight, per FOMO's supported chains page | Solana |
| Keys | FOMO account wallets; FOMO offers private key export | Created and stored on your device, per the store listing |

The Highbar figures come from our [trade from X page](/articles/trade-solana-from-x-chrome-extension) and the store listing: the extension fee is 0.02% of the trade's SOL amount, rounded down to the nearest lamport, and fees are shown before every trade. Trades on the Highbar website add nothing on top of the pool fee. If you would rather launch than trade, the [launch page](/launch) works with the wallet you already use.

Neither approach is free, and neither makes a trade safer. A cheaper fee on a bad token is still a bad trade.

## A quick checklist before any trade

1. Check the app fee line on the confirm screen, not a remembered rate.
2. Know the pool fee for the token's launchpad.
3. On small trades, compare the flat fee with the trade size.
4. Watch slippage and price impact on thin pools.
5. Confirm the mint address, especially when you came from a post.

## Summary

FOMO charges 0.50% on most chains and a route-dependent fee on Solana: banded on the lowest-fee route and 0.50% with a 0.95 USDC minimum otherwise, with gas, priority fees and rent covered. A referral code cuts the standard rate to 0.45%. Pool fees and token taxes still apply on top. Read the confirm screen every time, because on Solana the same trade size can cost different amounts.
