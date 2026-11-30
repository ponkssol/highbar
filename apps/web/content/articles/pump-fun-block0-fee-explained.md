---
title: "Pump.fun Block0 Fee Explained (From 4 December 2026): Who Pays, What Is Still Unknown and How It Compares"
slug: pump-fun-block0-fee-explained
meta_description: "Pump.fun adds a block0 fee on 4 Dec 2026. Who pays it, who is exempt, where the money goes, what is still unknown and how it compares to anti-sniper fees."
primary_keyword: pump.fun block0 fee
secondary_keywords:
  - pump.fun block 0 fee
  - pump.fun bundling fee
  - block0 bundling solana
  - pump.fun december 4 update
  - pump.fun dev wallet exempt
date: 2026-11-30
publish_at: "2026-11-30T08:29:00+07:00"
faq:
  - question: "What is the pump.fun block0 fee?"
    answer: "It is a flat percentage fee that pump.fun says it will charge from 4 December 2026 on buys and sells that land in the same Solana block as a coin's creation transaction. Trades by the creator's own wallet are exempt."
  - question: "How much is the block0 fee?"
    answer: "Pump.fun had not published the rate as of 30 November 2026. Its announcement says the initial rate will be low and will be revealed ahead of the 4 December rollout."
  - question: "Where does the block0 fee money go?"
    answer: "According to the announcement, 50% goes to growing the pump.fun ecosystem, for example through Callout Rewards and competitions, and 50% goes to programmatic $PUMP buybacks and burns. It is not put back into the coin it was taken from."
  - question: "Does the block0 fee stop bundling?"
    answer: "No. Pump.fun itself says it may not make block0 bundling redundant. Bundlers can pay the fee or buy one block later. The aim is to make hidden first-block buying more expensive and dev holdings more visible."
  - question: "Is this the same as Highbar's anti-sniper fee?"
    answer: "No. Highbar's optional anti-sniper fee is time-based: it starts at 25% and decays to about 1% over 60 seconds for every trade except the creator's dev buy in the launch transaction. Pump.fun's block0 fee is a flat fee limited to the creation block. Neither one stops bundles."
---

Pump.fun is adding a new fee to every coin launched on its platform. From **4 December 2026**, trades that land in the same Solana block as a coin's creation, known as **block0**, will pay a flat percentage fee unless they come from the creator's own wallet.

The change was announced on 25 November 2026 (UTC) in an X article by co-founder Alon titled [Launchpad update: block0 fee](https://x.com/a1lon9/status/2125718869058650591) and in a [thread from the Pump.fun account](https://x.com/Pumpfun/status/2125719336228937841). This guide sums up what those posts say, what they leave open, and how a block0 fee differs from the time-based anti-sniper fees used on some Meteora launchpads.

We run Highbar, a Solana launchpad built on Meteora. We are not affiliated with pump.fun. Everything below about pump.fun comes from its own posts, so check its channels for the final rate before 4 December.

## What block0 means

Every Solana transaction lands in a block. **Block0** is the block that contains the transaction creating the coin. Because the creator sends that transaction, the creator is usually the only party who can place buys in the same block, either with the dev buy or by bundling more buys from other wallets alongside it.

Pump.fun's article explains the problem in plain terms: a creator can "snipe their own coin with other seemingly unaffiliated wallets, thereby obfuscating their total holdings." Regular traders cannot tell, in a fraction of a second, which early buys belong to the creator and which are organic. [The Crypto Times](https://www.cryptotimes.io/2026/11/26/pump-fun-to-charge-fee-on-block0-trades-from-dec-4-to-curb-launch-bundling/) notes that a Solana block is produced roughly every 400 milliseconds, so block0 covers only a tiny window.

If you want the background on how these same-block buys are assembled, our guide to [Jito bundles and token launches](/articles/jito-bundles-solana-token-launches) explains the mechanics.

## How the block0 fee works

According to the [Pump.fun thread](https://x.com/Pumpfun/status/2125719341643776031):

- **Scope.** Any buy or sell in the same block as the coin creation transaction pays a flat percentage fee.
- **Exemption.** A creator who buys and sells from their own dev wallet is exempt. The stated goal is to encourage creators to hold supply transparently in the dev wallet.
- **Rate.** The initial rate will be low and will be announced before the 4 December rollout. Pump.fun expects to amend it as it gathers data.
- **Coverage.** It applies to all new pump.fun launches from the rollout date.
- **Notice.** Pump.fun says it announced early so terminals, trading apps and traders can adjust.

### Where the fees go

The article says 50% of block0 fees will go towards growing the ecosystem, naming the launchpad, the Pumpfun app, Terminal, Callout Rewards and competitions, and the other 50% will go to programmatic $PUMP buybacks and burns. Fees are **not** reinjected into the coin they were taken from, because that would let block0 snipers recoup what they paid.

## What is still unknown

As of 30 November 2026, several details have not been published:

| Known | Not yet published |
| --- | --- |
| Starts 4 December 2026 | The fee percentage |
| Applies to buys and sells in the creation block | The exact rollout time |
| The creator's own wallet is exempt | Whether later blocks will be charged |
| 50% ecosystem, 50% $PUMP buyback and burn | How the rate will change over time |

Pump.fun's own [fees page](https://pump.fun/docs/fees) did not list a block0 fee when we checked it on 30 November 2026. It still shows the standard bonding curve fee of 1.25% per trade (0.30% creator, 0.95% protocol). The block0 fee would apply on top of that for affected trades.

Pump.fun also says it is "considering introducing a fee for blocks after block0 (e.g. block1, block2, etc.) in the future." That matters, because the obvious workaround is to buy one block later.

## Who is affected

### Creators

A creator who buys only from the dev wallet pays nothing extra. A creator who spreads a first-block buy across other wallets will pay the fee on those buys. In the article's words, the fee "may not render block0 bundling redundant", but it reduces the edge. A creator can still buy across wallets from block1 onwards, where they compete with everyone else.

### Snipers and pro tools

Bots that manage to land in the creation block would pay the fee too. Pump.fun describes the affected group as "a small number of coin creators & traders who use sophisticated tooling."

### Regular traders

Pump.fun says the average trader should not be affected, because a manual buy almost never lands in the creation block. What traders gain is a clearer signal: if more supply sits openly in the dev wallet, it is easier to read on an explorer.

## Block0 fee vs a decaying anti-sniper fee

Both ideas try to make the first moments of a launch fairer, but they work differently.

| | Pump.fun block0 fee | Highbar anti-sniper fee |
| --- | --- | --- |
| Trigger | Trade lands in the creation block | Time since the pool went live |
| Shape | Flat percentage (rate not yet published) | Starts at 25%, decays to about 1% over 60 seconds |
| Exempt | The creator's own wallet | The creator's dev buy in the launch transaction |
| On by default | Yes, for all new coins | No, the creator turns it on |
| Where it goes | Pump.fun ecosystem and $PUMP buybacks | The pool's normal fee split |

Highbar's schedule comes from the [docs](/docs): the fee starts at 25% the moment the pool goes live, falls by 5.22% of its current value each second, and reaches about 1% after 60 seconds. With it on, any non-creator buy in the opening seconds pays a high fee, including one placed in the same block as the launch. With it off, the fee is a flat 1% from the first trade. Our [anti-sniper fee guide](/articles/anti-sniper-fee-solana-token-launch) has the full decay table.

Neither design stops bundling. A determined bundler can pay the fee, wait it out, or split buys across time. What both do is put a price on being first, which narrows the advantage of early, hidden buying.

## What this means if you trade or launch

- **Trading pump.fun coins after 4 December.** Expect fewer large non-dev buys in block0, and possibly more activity in block1 and block2. Check the dev wallet's share and early holder clusters on an explorer, as before.
- **Launching on pump.fun.** If you want a low entry, buy openly from your dev wallet. Buys from other wallets in block0 will cost extra.
- **Launching elsewhere.** On Highbar, you can turn the anti-sniper fee on in the [launch form](/launch) and choose a tier. The setting is fixed per config, so decide before you sign.
- **Trading from X.** Whatever the platform, confirm the mint address before you buy. The [Highbar Chrome extension](https://chromewebstore.google.com/detail/oioebamfkpahdnjkbbmldepkackabhed) shows token chips on posts, but a chip is only as good as the address it detected.

## Summary

Pump.fun's block0 fee is a flat fee on non-dev trades in a coin's creation block, starting 4 December 2026. The rate is not public yet, half the money goes to $PUMP buybacks and burns, and pump.fun openly expects people to work around it. It is a step towards more transparent dev holdings, not a guarantee of a fair launch. Read the final rate on pump.fun's own channels before you trade on rollout day.
