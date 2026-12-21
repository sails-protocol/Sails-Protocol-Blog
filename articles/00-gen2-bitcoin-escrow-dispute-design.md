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

**In words:** buyer and seller sign the cooperative release. In a dispute, one arbitrator decides the case. The favored party and at least two of the three designated operators sign the transaction. The operators check the recorded decision and authorized destination; they do not judge the case again. The losing party does not have to cooperate.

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

[Peach](https://peachbitcoin.com/terms-and-conditions/) is another close precedent: it documents dispute paths the platform can unlock for the favored party. [Bisq 1](https://bisq.wiki/Dispute_Resolution_in_Bisq_1/) uses escrow controlled by the two traders and a different arbitration procedure. [RoboSats](https://learn.robosats.org/docs/escrow/) uses Lightning hold invoices; [P2P.me](https://www.p2p.me/tnc) settles USDC through contracts on Base. These are different answers to the same question, not an overall ranking.

## What we give up

Separating decision from execution limits the power of a single key, not the risk of a poor ruling. Two operators must be available and check the details. This can slow a dispute. The favored party must still be able to sign or recover access. And three keys are not three independent operations if one administrator or one outage can affect them all.

That is our trade-off between self-custody, recourse and simplicity. Keep the ordinary path between the two traders. Limit additional authority in exceptional cases. If a condition for spending has not been met, explain why the user is waiting rather than nudging them to pay or sign again.

## Evidence and next tests

Internal regtest reports for a local candidate describe resuming a trade after a browser closure and a node restart, a cooperative release reaching three confirmations, and the interface displaying a dispute ruling. A separate interrupted-refund test reports one restoration of offer capacity after restart. These are preliminary engineering observations from a test network with no real funds; the candidate evidence is not linked publicly here. They are not independent verification, and displaying a ruling does not prove dispute execution with operators running the final code.

Next we want to measure **steps and time for a normal release** and **time to execute a dispute with one operator unavailable and no help from the losing party**, using operators with genuinely separate failure domains. Separate the wait for operators from the wait for Bitcoin confirmations. Gen-2 is not available in production.

For wallet developers, see the [Gen-2 SDK integration guide](https://github.com/sails-protocol/Sails-Protocol/blob/main/docs/SDK_GEN2_INTEGRATION.md).
