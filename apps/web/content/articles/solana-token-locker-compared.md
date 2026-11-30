---
title: "Solana Token Locker Compared (2026): Jupiter Lock vs Streamflow vs Highbar Dev Lock for Memecoin Creators"
slug: solana-token-locker-compared
meta_description: "Compare Solana token lockers: Jupiter Lock vs Streamflow vs Highbar Dev Lock. Fees, cancel and recipient rules, vesting, price locks and how to verify one."
primary_keyword: solana token locker
secondary_keywords:
  - jupiter lock vs streamflow
  - create token lock solana
  - streamflow token lock fees
  - memecoin dev lock
  - token locking solana
date: 2026-11-30
publish_at: "2026-11-30T09:44:00+07:00"
faq:
  - question: "What is a Solana token locker?"
    answer: "A token locker is an on-chain program that holds tokens in an escrow account and releases them to a recipient on a schedule. Until the schedule allows it, nobody can move the locked tokens, unless the lock was created with cancel or transfer permissions."
  - question: "How much does Jupiter Lock cost?"
    answer: "Jupiter's docs say Jupiter Lock has no protocol fees and only standard Solana network fees apply."
  - question: "How much does a Streamflow token lock cost?"
    answer: "Streamflow's costs page lists a token lock at 0.16 SOL plus a 0.5% token fee, with about 0.0147 SOL of network fees, for a total of 0.1747 SOL plus 0.5% of the locked tokens. The token fee is charged on top of the locked amount and paid by the creator."
  - question: "Can a token lock be cancelled?"
    answer: "It depends on the tool and the settings. Jupiter Lock lets the creator choose who can cancel and who can change the recipient at creation; both default to None. Streamflow says token locks are final. Highbar's Dev Lock uses Jupiter Lock and is permanent: nobody can cancel it or change the recipient."
  - question: "Does a token lock make a memecoin safe?"
    answer: "No. A lock only shows that a specific amount cannot move before a date. It says nothing about other wallets, demand or price, and the tokens can be sold once they unlock."
---

"Dev lock", "token lock" and "create token locker" keep showing up in the searches that bring people to our guides. The questions behind them are practical: which tool should a creator use, what does it cost, and can the lock be undone?

This guide compares three ways to lock tokens on Solana as of 30 November 2026: **Jupiter Lock**, **Streamflow** and **Highbar's Dev Lock**, which is built on Jupiter Lock. Every fee and rule below comes from each tool's own documentation. We run Highbar. We are not affiliated with Jupiter or Streamflow, and both are well-established tools.

## What a token locker does

A locker is a program that takes tokens from your wallet, holds them in an on-chain escrow, and releases them to a recipient according to rules set at creation. The common pieces are:

- **Amount.** How many tokens go in.
- **Unlock date (cliff).** When the first tokens become claimable.
- **Vesting.** Whether the rest releases gradually after the cliff.
- **Permissions.** Whether anyone can cancel the lock or change the recipient.

The permission settings are the part most buyers never check, and they matter most. A lock that the creator can cancel is a promise, not a constraint.

For the basics of how dev locks work and what they do not prove, see our [dev lock explainer](/articles/dev-lock-token-lock-solana-explained).

## Jupiter Lock

[Jupiter Lock](https://docs.jup.ag/user-docs/launch/lock) is a free tool at lock.jup.ag. Per its docs:

- **Fees.** No protocol fees. Only Solana network fees apply.
- **Schedule.** Every lock uses a cliff plus linear vesting model. To make a simple one-date lock, set the cliff unlock amount to the full amount.
- **Limits.** No minimum or maximum duration or amount. The vesting duration must be a whole multiple of the unlock frequency.
- **Permissions.** At creation you pick who can cancel and who can change the recipient: None, Only Creator, Only Recipient, or Creator or Recipient. Both default to None. If both are None, the lock is fully irreversible.
- **Cancelling.** If cancel is allowed and used, unvested tokens return to the creator and vested but unclaimed tokens go to the recipient.
- **Claiming.** Unlocked tokens are not sent automatically. The recipient claims them, and there is no expiry on the right to claim.
- **Tokens.** SPL and Token-2022 are supported. The form warns that transfer hooks or other Token-2022 extensions may be incompatible, and flags freeze authority, permanent delegates and transfer fees.
- **Security.** Audited by OtterSec and Sec3. The [how it works page](https://docs.jup.ag/user-docs/launch/lock/how-it-works) also notes that the program is upgradeable.

Our deeper guide to [Jupiter Lock](/articles/jupiter-lock-explained) walks through cliffs and vesting with worked numbers.

## Streamflow

[Streamflow](https://docs.streamflow.finance/en/articles/9339705-token-lock) is a token distribution platform with locks, vesting, airdrops and staking. Its token lock holds tokens until a set date with no progressive release in between.

### Streamflow costs

From Streamflow's [costs page](https://docs.streamflow.finance/en/articles/9675153-costs-of-using-streamflow), checked on 30 November 2026:

| Action | Service fee | Network fee | Total |
| --- | --- | --- | --- |
| Token lock | 0.16 SOL + 0.5% token fee | 0.0147 SOL | 0.1747 SOL + 0.5% token fee |
| Vesting contract | 0.16 SOL + 0.19% token fee | 0.0147 SOL | 0.1747 SOL + 0.19% token fee |

The token fee is added on top of the amount you lock and is paid by the creator. Lock 1,000 tokens and all 1,000 go into the contract, with the fee charged separately.

### Streamflow rules worth knowing

- **Final.** Streamflow's [token lock FAQ](https://docs.streamflow.finance/en/articles/9670511-token-lock-faq) says locks cannot be reversed and the tokens cannot be moved before the unlock date.
- **Transferable option.** The recipient can only be changed if the transferable option was switched on during creation.
- **Auto claim.** The FAQ says an expired lock is claimed to the recipient's wallet automatically.
- **Don't send tokens to a lock address.** Tokens sent outside the official flow are not part of the lock and go to the protocol treasury at unlock.
- **Price-based locks.** Streamflow also offers [price-based locks](https://docs.streamflow.finance/en/articles/10750946-price-based-lock) that unlock when a target price is reached, when a maximum duration expires, or at a floor price. If you see one, read all three conditions. A floor-price condition means the tokens can unlock if the price falls.

## Highbar Dev Lock

Highbar's Dev Lock is a front end for Jupiter Lock, available to the wallet that launched a token. Per the [Highbar docs](/docs):

- **Permanent.** Nobody, including the creator, can cancel a lock or change who receives the tokens.
- **Schedule.** The token-page form asks for a whole number of days from 1 to 3650 and sends no vesting, so the locked tokens unlock all at once. The lock API accepts an unlock between one minute and ten years from now, and a vesting length of 0 to 3650 days. When vesting is greater than zero, the on-chain schedule releases the amount in equal daily slices after the unlock time.
- **Cost.** A small protocol tip in SOL is shown before you sign.
- **Visibility.** Locked tokens get a Dev locked badge on the token page, in lists and on the leaderboard, with a live countdown. Each lock has a public page, and all locks are listed on [Locks](/locks).
- **Claiming.** After the unlock date, the creator uses Claim unlocked on the token page.

Because Highbar tokens have no team allocation or presale, a creator holds tokens only by buying them, for example with a dev buy at [launch](/launch). Dev Lock is how they can then commit those tokens publicly.

## Side by side

| | Jupiter Lock | Streamflow token lock | Highbar Dev Lock |
| --- | --- | --- | --- |
| Protocol fee | None | 0.16 SOL + 0.5% token fee | Small SOL tip, shown before signing |
| Vesting | Cliff + linear | Separate vesting product (0.19% fee) | Form: all at once (1–3650 days). API: optional linear, 0–3650 days |
| Cancel | Optional, set at creation | Final | Not possible |
| Recipient change | Optional, set at creation | Only if transferable was enabled | Not possible |
| Claim | Recipient claims | Automatic at expiry, per FAQ | Creator claims on token page |
| Who can use it | Anyone, any token | Anyone, any token | The creator of a Highbar token |

## How to choose

- **You want the lowest cost and full control over settings.** Jupiter Lock, with both permissions set to None if the lock is meant as a public commitment.
- **You want vesting, airdrops and locks in one dashboard, or a price-based unlock.** Streamflow, accepting its service and token fees.
- **You launched on Highbar and want the lock shown on your token page.** Dev Lock, knowing it cannot be undone.

## How a buyer should verify any lock

1. Open the lock's page and confirm the **token mint** matches the coin you hold.
2. Check the **amount** against total supply. Every Highbar token has a fixed 1,000,000,000 supply.
3. Read the **unlock date** and any vesting schedule.
4. Check **cancel and recipient permissions**. "None" means what it says.
5. For a price-based lock, read the **floor and maximum duration** too.
6. Look at the rest of the holder list. A lock covers one wallet, not every wallet the creator may control.

If you trade from your timeline with the [Highbar Chrome extension](https://chromewebstore.google.com/detail/oioebamfkpahdnjkbbmldepkackabhed), do this check before you buy, not after.

## Summary

All three tools hold tokens in an on-chain escrow, but they differ on cost and, more importantly, on whether the lock can be undone. Jupiter Lock is free and configurable, Streamflow charges a service and token fee and offers price-based unlocks, and Highbar's Dev Lock uses Jupiter Lock with permanent settings. Whichever you meet, read the permissions before you treat a lock as a signal.
