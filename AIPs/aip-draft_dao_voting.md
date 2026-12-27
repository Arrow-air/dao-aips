---
AIP:
title: DAO Voting in the Arrow App
description: Moves AIP, main treasury and DAO manufacturing votes from Snapshot to the Arrow app.
author: Thomas Garrison (@thomasgarrison)
discussions-to: https://dao.arrowair.com/t/draft-aip-dao-voting-in-the-arrow-app/203
status: Draft
type: Operational
created: 2026-12-03
vote-to:
vote-date:
vote-result:
---

## Abstract

This AIP replaces Snapshot with the Arrow app for AIPs, main treasury authorizations and manufacturing decisions reserved to the DAO. Teams can still experiment with engineering decisions and spending within approved budgets. This AIP authorizes no spending.

## Motivation

Keeping both of Arrow's Optimism voting strategies on Snapshot would require paid credits. The Arrow app counts the same balances without a fee per proposal or vote.

## Specification

The key words "MUST", "MUST NOT", "SHOULD" and "MAY" in this document are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

### 1. Scope

Under §3(j) of the bylaws, the DAO designates [the Arrow app](https://app.arrowair.com/#/dao/proposals) as the venue for these votes only:

- **Arrow Improvement Proposals (AIPs):** adopting, amending, replacing or repealing an AIP, including changes to [AIP-007](AIP-007.md) that require a vote under [AIP-006](AIP-006.md).
- **Main treasury authorizations:** appropriating funds, committing or disposing of assets, or changing an authorization. Each project-funding sale of $ARROW for USDC still requires a separate vote under [AIP-010](AIP-010.md) §5.
- **Manufacturing governance:** decisions reserved to the DAO under [AIP-009](AIP-009.md) and AIP-010 §4, including manufacturer admission and bond limits, catalog additions, changes and removals, per-item bonds and commissions, customer disputes and bond slashing.

### 2. Project Autonomy

Releasing an approved payment does not require new authority. Increasing a budget, extending it or changing its purpose does.

Teams MAY use different voters, weights, thresholds, timelines or no ballot for engineering, priorities, bounties and spending within an appropriation. Their decisions can bind the team but MUST respect the approved budget, scope, deadlines, delegated roles, payment conditions and signer requirements.

For example, builders can choose a prototype motor and buy it within their approved budget. That decision cannot raise the budget or change the official catalog specification.

### 3. Ratification

After a week of forum discussion and the review and Last Call process in [AIP-001](AIP-001.md), the AIP editors put this AIP to a **For / Against / Abstain** vote in the app under §4. Forum and Discord notices MUST explain this one-time departure from the Snapshot procedure, the wallet-link deadline, the cap and recusals. The app does not yet support smart-contract wallets.

Editors SHOULD publish an uncapped tally of the same ballots for comparison. Only the capped result governs.

- **If approved:** the change applies to new proposals once the objection period ends and objections are resolved. It does not ratify past votes.
- **If not approved:** existing rules stand.

### 4. Voting Rules

| Parameter | Rule |
|-----------|------|
| Proposal threshold | At least 15,000 $ARROW before the cap |
| Voting delay | 24 hours after proposal creation |
| Voting period | 7 days |
| Voting cap | No account counts for more than one third of the final tally |
| Quorum | At least 2,000,000 $ARROW after exclusions and the cap, including Abstain |
| AIP approval | At least 51% of the combined For and Against weight under Constitution §4.3.4 |

- **Wallet linking:** announce the cutoff in advance. Before proposal creation, holders link one or more wallets by signing once per wallet. They then vote from their Arrow account. No wallet counts twice.
- **Voting weight:** at creation, freeze the links and count $ARROW on Ethereum and Optimism plus vested, unclaimed $ARROW in the Optimism escrows at matching blocks. Use the contracts in the AIP-010 appendix. Later links or transfers do not change that vote.
- **Conflicts of interest:** name payees and disclose affiliations. Payees and anyone affiliated with a company being paid MUST NOT vote. Exclude their weight before the cap and quorum. This overrides [AIP-002](AIP-002.md)'s permission for Grants and Bounties Committee (GBC) members to vote on ratifying their own grants or retrospective awards.
- **Cap calculation:** if necessary, trim the largest weights to the highest common limit that satisfies the cap, rounded half up to 18 decimals. With fewer than three eligible accounts voting with positive weight, nothing counts.
- **Ballots:** voters may change their vote until close. Only the last ballot counts.
- **Withdrawal:** only the author MAY withdraw a proposal, and only before voting opens. Once voting opens, no one may cancel the vote or end it early.
- **Results:** For must beat Against. Where named choices are permitted, the highest total wins. Stricter thresholds still apply. Ties and votes without quorum authorize nothing.

### 5. Public Record, Execution and Fallback

- **Public record:** the app MUST publish an exportable record of the proposal, rules, blocks, wallet weights, exclusions, ballots and tally. Preserve closed and withdrawn votes in the [public archive](https://github.com/Arrow-air/dao-votes) outside the app. Report discrepancies without overwriting originals.
- **Execution:** editors and signers MUST check applicable thresholds and objections before adoption or execution. The app's “passed” label alone is not authority to spend. Multisig requirements are unchanged.
- **Snapshot fallback:** during an app outage lasting more than seven consecutive days, Arrow's board of directors MAY use Snapshot for new votes only. It MUST publish and apply the same eligibility, timing and counting rules. It MUST NOT replace an open vote, override a result or combine tallies.

## Rationale

- **Project autonomy:** the DAO sets funding and manufacturing rules. Teams decide how to do the work.
- **Voting power:** the cap limits one account's influence. Recusals prevent self-approval.
- **Withdrawal:** a lead who objects can explain why and vote **Against** if eligible. The role carries no veto.

## Backwards Compatibility

For votes under §1 only, this AIP supersedes conflicting voting rules in the 2024 restructuring vote, Constitution §§1.3, 4.1 and 4.3.4, AIP-001, AIP-002, AIP-006 and AIP-010 §3.

Token weights replace membership-NFT votes and headcount quorums. Internal GBC rules, manufacturing terms and existing appropriations remain unchanged.

## Security Considerations

The cap is per account, not per person. Wallet signatures prove control at linking, not consent to each vote. The archive can expose later edits, not guarantee the first copy was correct.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
