---
description: "How distributed validators and Charon carry over to post-quantum Ethereum"
sidebar_label: "Post-Quantum Ethereum"
slug: /learn/further-reading/post-quantum
---

# Distributed Validators on Post-Quantum Ethereum

Ethereum plans to move validator signatures from BLS to leanXMSS, a hash-based signature that resists quantum
computers. The upgrade is called Izar. Distributed validators carry over, and Charon's post-quantum work is well
advanced.

## What Changes and What Doesn't

The shape of a distributed validator stays the same:
- Operators agree on the duty data with QBFT, as today.
- Each operator's validator client holds one share of the validator's key.
- Charon combines the operators' partial signatures into one standard leanXMSS signature. The network verifies it
  like any solo validator's signature.

What's new is the signature scheme. A leanXMSS key is a large set of one-time keys, so Charon and the validator
clients make sure no one-time key is ever used twice. Threshold signing uses a two-round scheme. Its first round
travels inside Charon's existing consensus messages, so a post-quantum duty needs no extra network round trip compared
with BLS.

## Where It Stands

On Charon's post-quantum development branch today:
- **Key generation.** Operators create threshold leanXMSS keys together, with no single party ever holding a whole
  key. Every connection uses hybrid post-quantum encryption.
- **Signing.** A post-quantum validator client attests through Charon in an end-to-end test that includes a node
  restart and a node going offline.
- **Standards.** The signer interface is proposed upstream for Ethereum's remote-signing and key manager APIs.

**Performance fits within the slot.** In Charon's test, the combined signature is ready about 110 ms after the
validator client asks for the data to sign. Signing and combining take milliseconds of CPU per validator. A partial
signature is about 2 KB.

**Still to come:**
- running on a public post-quantum devnet;
- block proposals;
- a security audit before production use.

## Read More

- [Charon's post-quantum status and measured performance](https://github.com/ObolNetwork/charon/blob/oisin/pqdv/docs/pqdv.md)
- [The design repository](https://github.com/ObolNetwork/pqdv)
- [The threshold leanXMSS library](https://github.com/ObolNetwork/tlxmss)
- [Post-quantum distributed validators on ethresear.ch](https://ethresear.ch/t/26391)
