# $ONVB Tokenomics

Published in full **before** any token exists. If any number here changes, the change and the reason will be announced from [@OnVibeBase](https://x.com/OnVibeBase) before it takes effect.

> **Revision — 27 Nov 2026.** This document replaces the original tokenomics published on 26 Nov 2026. What changed and why: $ONVB will be issued through **Bankr (bankr.bot)** on Base, whose launch structure is fixed by the platform — a 100B supply with 85% seeded to a Uniswap v4 pool and a 15% creator vest — instead of the custom multi-allocation contract originally planned (1B supply with separate sale/airdrop/treasury allocations). The original structure cannot be implemented through Bankr, so rather than publish numbers we cannot ship, we are publishing the real ones. The original version remains visible in this repository's commit history.

## Supply

- **Total supply:** 100,000,000,000 $ONVB (100 billion)
- **Fixed.** No mint function. No inflation.
- **Network:** Base. Launched via Bankr (Doppler) into a Uniswap v4 pool — tradeable from the first minute, no bonding curve, no presale.

## Allocation — the full picture, nothing hidden

| Allocation | % | Amount | Terms |
|---|---:|---:|---|
| Uniswap v4 liquidity pool | 85% | 85,000,000,000 | Seeded at launch by Bankr/Doppler. Publicly tradeable from minute one. A share of every trade's LP fee compounds back into this pool as permanently locked liquidity. |
| Creator vest (project wallet) | 15% | 15,000,000,000 | Locked by Bankr at launch. 30-day cliff, then linear vesting over 12 months. This is the **only** non-public allocation — there is no separate team, treasury, sale, or insider allocation. |

There is **no public sale, no presale, and no private round**. Nobody can buy $ONVB before it trades publicly in the pool, and nobody receives tokens outside the vesting schedule above.

## How the creator vest will be used — public commitment

The 15% vest is earmarked, and every movement from the vesting wallet will be published:

| Use | Share of vest | % of total supply |
|---|---:|---:|
| Community rewards & airdrops (incl. testnet users — points program) | 50% | 7.5% |
| Ecosystem & growth | 30% | 4.5% |
| Team | 20% | 3% |

Distributions follow the vesting schedule — nothing can be distributed before it vests.

## Trading fees & buyback

- The $ONVB pool charges a **0.7% swap fee**. **95% of it (0.665% of trading volume) goes to the project wallet** as creator fees, claimable through Bankr at any time. The remaining all-in fee legs (protocol fee, $BNKR buyback, LP fee) are set by Bankr/Doppler and total 1.75% per trade.
- **Buyback commitment:** 50% of all claimed creator fees will be used to buy back $ONVB, and the bought tokens are **burned**. Every fee claim and every buyback/burn is published with transaction links. This is a manual, publicly reported process — not an automated contract mechanism.
- When the OnVibe launchpad product ships, its platform fees will be added to the same buyback program.

## Utility (roadmap — tied to the launchpad product, not live at token launch)

- **Launch discounts:** holding $ONVB reduces launch fees on the OnVibe launchpad.
- **Staking:** stakers vote on featured listings and share in future fee programs.
- **Governance:** fee parameters, featured-listing criteria, and guild reward programs.

## Rules we hold ourselves to

1. No sale, presale, or private round — ever. The pool is the only way in.
2. No allocation changes without a public announcement first.
3. The creator vest follows Bankr's lock: 30-day cliff, 12-month linear. If we don't ship, the vest still can't be rushed.
4. The only official contract address will be published from @OnVibeBase and onvibe.fi, and pinned in both places.

*This document describes planned tokenomics for a token that does not yet exist. It is not financial advice and not a promise of profit or returns.*
