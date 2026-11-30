---
title: "Token-2022 vs SPL Token for Memecoins: What Token Extensions Change for Creators and Traders"
slug: token-2022-vs-spl-token-memecoin
meta_description: "Token-2022 vs SPL Token for Solana memecoins: what token extensions do, which ones traders should check, how launchpads handle them and how to spot them."
primary_keyword: token-2022 vs spl token
secondary_keywords:
  - solana token extensions explained
  - token 2022 transfer fee
  - permanent delegate token 2022
  - transfer hook memecoin
  - spl token program vs token extensions program
date: 2026-11-30
publish_at: "2026-11-30T18:46:00+07:00"
faq:
  - question: "What is the difference between SPL Token and Token-2022?"
    answer: "SPL Token is Solana's original token program. Token-2022, also called the Token Extensions Program, supports the same basics plus optional extensions such as transfer fees, transfer hooks, a permanent delegate, pausing and built-in metadata."
  - question: "Is a Token-2022 memecoin riskier than an SPL Token memecoin?"
    answer: "Not automatically. Extensions are optional, and a Token-2022 mint with none of the powerful ones behaves much like an SPL token. What matters is which extensions are enabled and who controls them."
  - question: "Can extensions be added to a token later?"
    answer: "Solana's docs say most extensions must be chosen when the mint is created and can't be added after the account is initialized. Some extensions keep an authority that can change settings later, such as a transfer fee authority."
  - question: "Which token program does Highbar use?"
    answer: "Highbar launches use the SPL Token program, with a 1,000,000,000 supply, 6 decimals, mint authority off and immutable metadata, per the Highbar docs."
  - question: "How do I check which program a token uses?"
    answer: "Open the mint address in a Solana explorer. It shows the owning program, either the Token Program or the Token-2022 program, and for Token-2022 mints it lists enabled extensions."
---

Most Solana memecoins run on one of two token programs: the original **SPL Token** program, or **Token-2022**, also called the Token Extensions Program. Both create mints, accounts and balances the same basic way. The difference is that Token-2022 can switch on extra behaviour, and some of that behaviour matters a great deal to anyone holding the token.

This guide explains the difference, lists the extensions traders should look for, and shows how launchpads handle them. Sources are Solana's [Token Extensions docs](https://solana.com/docs/tokens/extensions), Meteora's [DBC Token 2022 page](https://docs.meteora.ag/core-products/dbc/token-2022-support) and Jupiter Lock's [docs](https://docs.jup.ag/), read on 30 November 2026.

## SPL Token vs Token-2022 in one table

| | SPL Token | Token-2022 |
| --- | --- | --- |
| Program | Token Program (`TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA`) | Token Extensions Program (`TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb`) |
| Basics | Mint, supply, decimals, mint and freeze authority | Same basics |
| Optional extensions | None | Many, chosen per mint |
| Metadata | Separate metadata account | Can be built in with the metadata extensions |
| App support | Very broad | Broad, but some extensions are not supported everywhere |

The mint and freeze authority basics are the same on both. Our guide to [mint authority and freeze authority](/articles/mint-authority-freeze-authority-solana-explained) covers them.

## What token extensions are

Solana's docs describe extensions as optional features you can add to a token mint or token account. Two rules from those docs matter most for memecoins:

1. **Most extensions are chosen at creation.** The docs say most extensions can't be added after an account is initialized, so a creator has to plan ahead.
2. **Some combinations are invalid.** Mint initialization fails with `InvalidExtensionCombination` for certain pairs, for example ScaledUiAmount with InterestBearingConfig.

The first rule is reassuring in one way: a token cannot usually grow a new extension later. The catch is that some extensions keep an authority that can change their settings after launch.

## Extensions traders should check

Solana's `ExtensionType` list includes these, with the docs' own descriptions:

### TransferFeeConfig

"Transfer fee rate info and accompanying authorities to withdraw and set the fee." A cut of every transfer is withheld. If the fee authority is still live, the rate can be changed later. On a memecoin, a transfer fee reduces what you receive on every move, including sells.

### TransferHook

"Mint requires a CPI to a program implementing the transfer hook interface." Every transfer calls another program, which can run custom checks. What it does depends entirely on that program.

### PermanentDelegate

"Includes an optional permanent delegate." Solana's [permanent delegate page](https://solana.com/docs/tokens/extensions/permanent-delegate) says this authority can authorize transfers and burns for any token account of the mint, and holders cannot revoke it. For a memecoin, that is a powerful control to know about before buying.

### DefaultAccountState and Pausable

DefaultAccountState "specifies the default state for new accounts", which can mean new accounts start frozen. Pausable covers "tokens where minting, burning and transferring can be paused."

### NonTransferable and PermissionedBurn

NonTransferable means tokens "can't be transferred". PermissionedBurn means burning "requires approval from authority". Neither fits a normal tradable memecoin.

### MetadataPointer and TokenMetadata

These are the harmless, common ones: the mint points to metadata, or holds it directly. Many Token-2022 launches carry only these.

An extension on its own is not a verdict. A transfer hook can be a compliance check or something worse. What matters is which extensions are on, who holds their authorities, and what any hook program does.

## How launchpads handle it

### Meteora DBC

Meteora's DBC page says DBC can launch either an SPL Token or a Token 2022 base mint. Per that page:

- On a Token 2022 base mint, DBC initializes metadata, and can add TransferFeeConfig or a transfer hook depending on the config.
- Token 2022 is the only base type that can carry a transfer fee, set on the config from 0 to 1,000 bps (10%).
- A transfer hook pool keeps the hook active during bonding-curve trading and revokes it when the curve completes.
- On the quote side, the Token 2022 native mint is rejected; configs use wrapped SOL (`So11111111111111111111111111111111111111112`). Token 2022 quote mints that are not permissionless need a token badge.

So the same launch platform can produce very different tokens depending on the partner's config.

### Highbar

Highbar runs on Meteora DBC with fixed configs. Per the [Highbar docs](/docs), every Highbar token uses the **SPL Token** standard, with a 1,000,000,000 supply, 6 decimals, mint authority off and immutable metadata. There is no transfer fee extension and no transfer hook on Highbar tokens because they are not Token-2022 mints. That is a fact about the token program, not a safety rating: price, holders and liquidity still decide outcomes. See our guide to [mutable vs immutable metadata](/articles/solana-token-metadata-mutable-vs-immutable) for the metadata side.

### Lockers

Lockers care about extensions too. Jupiter Lock's docs say it supports SPL and Token-2022 tokens, and that the form shows a warning for Token-2022 tokens because transfer hooks or other extensions may be incompatible with the lock program. If you plan to lock a Token-2022 token, check its extensions first.

## How to check a token's program and extensions

1. **Copy the mint address** from a source you trust.
2. **Open it in a Solana explorer.** The owner program shows whether it is SPL Token or Token-2022.
3. **For Token-2022, read the extensions list.** Look for TransferFeeConfig, TransferHook, PermanentDelegate, DefaultAccountState and Pausable.
4. **Check the authorities** on those extensions. A revoked authority cannot change settings. A live one can.
5. **For a transfer hook, look up the hook program.** If you cannot tell what it does, treat that as unknown risk.
6. **Do a small test sell** only if you accept the cost. A transfer fee shows up in what you receive.

## Should a memecoin creator use Token-2022?

It depends on what you need. Token-2022 enables built-in metadata and features like transfer fees. It also adds checks traders will make, and some apps and lockers handle extensions with extra warnings. Plain SPL Token is the simpler, more widely supported choice for a standard memecoin.

If you want a standard SPL launch with fixed, public settings, you can create one on Highbar's [launch page](/launch) or from an X post with the [Highbar Chrome extension](https://chromewebstore.google.com/detail/oioebamfkpahdnjkbbmldepkackabhed). The extension adds 0.02% of the SOL amount on trades made through it.

## Summary

SPL Token and Token-2022 share the same basics, but Token-2022 can add optional extensions, most of which are fixed at mint creation. For traders, the extensions to check are transfer fees, transfer hooks, permanent delegates, default-frozen accounts and pausing, along with who controls them. Launchpads differ: Meteora DBC supports both programs depending on config, while Highbar tokens use SPL Token. Always check the mint in an explorer before you buy.
