---
slug: gen2-bitcoin-escrow-dispute-design
title: "Can the person who decides a dispute move the bitcoin? How Sails designed Gen-2 escrow"
description: "How Gen-2 separates adjudication from execution, the trade-offs of that choice, and what local tests have shown."
date: 2026-12-20
tags: [protocol, architecture]
draft: false
---

The buyer marks the payment as sent. The seller checks their bank account and sees nothing. The bitcoin is already locked. At that point, a dispute button is not enough. Who can make the decision? Who can move the funds? What happens if someone is unavailable?

<!-- truncate -->

Gen-2 is the second generation of Sails escrow for on-chain Bitcoin. We designed it to keep ordinary trades simple and limit each person's authority when a trade goes wrong.

## Two ways to release funds

Escrow temporarily locks bitcoin under spending rules set before the deposit. The local-currency payment happens separately: marking it as sent is not proof the seller received it. When the parties cooperate, buyer and seller sign together. Neither the arbitrator nor the operators sign that release.

```mermaid
flowchart TD
  A["BTC locked in escrow"] --> B{"Do both parties cooperate?"}
  B -->|Yes| C["Buyer and seller sign"]
  B -->|Dispute| D["Arbitrator decides; favored party and two operators sign"]
```

**In words:** buyer and seller sign the cooperative release. In a dispute, one arbitrator decides the case. The favored party and at least two of the three designated operators sign the transaction. The node checks the recorded decision and authorized destination before finalizing the spend. Checking these in the operators’ own signing tool is a design requirement, not a delivered safeguard. The operators do not judge the case again. The losing party does not have to cooperate.

## An advantage we can measure

[Hodl Hodl](https://hodlhodl.com/blog/en/escrow-explained) is a close comparison. Its published dispute model uses the platform key and one trader's key. In Gen-2, the favored party must sign alongside two operator keys. The difference shows up in two specific situations:

| During a dispute | Hodl Hodl's published model | Sails Gen-2 design |
| --- | --- | --- |
| One operator key is unavailable | The platform signature is missing | The other two operators can still sign with the favored party |
| One operator key is compromised | Together with one trader key, it reaches the signing threshold | Together with one trader key, it still falls short |

```mermaid
flowchart LR
  A["One operator is unavailable"] --> B["The other two can sign with the favored party"]
  C["Two operators are unavailable"] --> D["The signing threshold cannot be met"]
```

**In words:** Gen-2 is designed to tolerate one unavailable operator in the dispute path, not two. That is a statement about the signing threshold, not overall safety or support response times.

[Peach](https://peachbitcoin.com/terms-and-conditions/) is another close precedent: it documents dispute paths the platform can unlock for the favored party. [Bisq 1](https://bisq.wiki/dispute-resolution-in-bisq-1/) uses escrow controlled by the two traders and a different arbitration procedure. [RoboSats](https://learn.robosats.org/docs/escrow/) uses Lightning hold invoices; [P2P.me](https://www.p2p.me/tnc) settles USDC through contracts on Base. These are different answers to the same question, not an overall ranking.

## What we give up

Separating decision from execution limits the power of a single key, not the risk of a poor ruling. Two operators must be available and check the details. This can slow a dispute. The favored party must still be able to sign or recover access. And three keys are not three independent operations if one administrator or one outage can affect them all.

That is our trade-off between self-custody, recourse and simplicity. Keep the ordinary path between the two traders. Limit additional authority in exceptional cases. If a condition for spending has not been met, explain why the user is waiting rather than nudging them to pay or sign again.

## Evidence and next tests

The [public regtest suite at the integrated revision](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/tests/regtest/gen2.regtest.ts) contains reproducible scenarios for cooperative release (G2-C), execution of an arbitrator's decision (G2-D), reorganization and restart (G2-F), and recovery without the Sails node (G2-REC). These are test cases, not a claim that we reran them for this article or proof of a completed Market or independent-wallet journey. The repository uses a test network and test keys, not real funds; local interface observations still await independently reproducible evidence.

Next we want to measure **steps and time for a normal release** and **time to execute a dispute with one operator unavailable and no help from the losing party**, using operators with genuinely separate failure domains. Separate the wait for operators from the wait for Bitcoin confirmations. Gen-2 is not available in production.

## What other Bitcoin teams can build on this work

The original engineering problem was integration: how can a wallet add P2P trading without rebuilding its key vault or having to implement the entire escrow system? Sails Protocol defines the coordination and settlement rules; the Sails P2P Trading SDK is the integration surface, and Sails Market is one consumer. The Gen-2 work led to a [chain-neutral signing envelope](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/src/modules/escrow-signing.ts) with a separate [Bitcoin verifier](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/src/modules/gen2-escrow-verifier.ts). A request identifies the network, escrow, signing round and operation; its response is bound to that request. A compatible wallet retains control of its keys. If it cannot sign a Gen-2 escrow itself, the design provides a route through a separate compatible signer. The [SDK settlement module](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/src/modules/settlement-gen2.ts) coordinates the request and response rather than making the app responsible for implementing the spending policy.

This is the basis of a plug-and-play integration goal, not a claim that every wallet can already use Gen-2. Paying or receiving BTC is different from signing a Taproot escrow. The wallet, signer, SDK version and node must be tested together before a deposit is offered.

The same architectural work can inform other projects, even if they do not build a P2P currency exchange. For example:

- **Wallet teams:** add a buy/sell Bitcoin flow to an existing wallet, without replacing its custody model or recreating the negotiation and dispute workflow.
- **Marketplaces and payment applications:** study a Bitcoin escrow for a purchase or a freelance service, where delivery may be disputed. A platform could consider a bounded dispute-execution policy instead of holding a unilateral release key. Each application would still need to define its own contract, evidence and dispute process; these are possible use cases, not delivered Sails products.
- **Signing-tool and settlement teams:** study how to reject signing requests for the wrong trade or network, recover access after device loss, and reconcile a settlement after a restart without treating retries as new payments. The [signer tests](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/packages/sails-sdk/tests/gen2-signer.test.ts), [reconciliation runbook](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/docs/GEN2_SPEND_RECONCILIATION_RUNBOOK.md) and [regtest scenarios](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/tests/regtest/gen2.regtest.ts) provide concrete starting points for independent experiments with test keys and funds.

All these references point to the public source revision integrated on 28 December 2026 ([batch 7, PR #1024](https://github.com/sails-protocol/Sails-Protocol/pull/1024)). They show implementation and test scenarios that other engineers can inspect and reproduce, not a new security audit, publication to npm or a claim of live interoperability. The next challenge is to demonstrate the full workflow on a real partner wallet and with independent operators. See the [Gen-2 SDK integration guide](https://github.com/sails-protocol/Sails-Protocol/blob/405add2856dae8a9f2e0dd0cb9f7f0e65e266779/docs/SDK_GEN2_INTEGRATION.md) for the two proposed signing routes and their acceptance criteria.
