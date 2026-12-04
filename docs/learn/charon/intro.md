---
description: "Charon - The Distributed Validator Client"
sidebar_label: "Introduction to Charon"
slug: /learn/charon/intro
---

# Introduction to Charon

This section introduces and outlines the Charon _\[kharon]_ middleware, Obol's implementation of DVT. Please see the [key concepts](../intro/key-concepts.md) section as background and context.

## What is Charon?

Charon is a GoLang-based, HTTP middleware built by Obol to enable any existing Ethereum validator clients to operate together as part of a distributed validator.

Charon sits as a middleware between a normal validating client and its connected beacon node, intercepting and proxying API traffic. Multiple Charon clients are configured to communicate together to come to consensus on validator duties and behave as a single unified proof-of-stake validator together. The nodes form a cluster that is _byzantine-fault tolerant_ and continues to progress assuming a supermajority of working/honest nodes is met.

![Diagram showing Charon sitting as middleware between a validator client and the execution and consensus clients.](/img/gitbook/image-20-1.png)

## Charon Architecture

Charon is an Ethereum proof of stake distributed validator (DV) client. Like any validator client, its main purpose is to perform validation duties for the Beacon Chain, primarily attestations and block proposals. The beacon client handles a lot of the heavy lifting, leaving the validator client to focus on fetching duty data, signing that data, and submitting it back to the beacon client.

Charon is designed as a generic event-driven workflow with different components coordinating to perform validation duties. All duties follow the same flow, the only difference being the signed data. The workflow can be divided into phases consisting of one or more components:

![Diagram of Charon&#x27;s internal architecture — an event-driven workflow with discrete components.](/img/gitbook/image-21.png)

### Determine **when** duties need to be performed

The beacon chain is divided into [slots](https://eth2book.info/capella/part3/config/types/#slot) and [epochs](https://eth2book.info/capella/part3/config/types/#epoch), which divides it into deterministically fixed-size time chunks. The first step is to determine when (which slot/epoch) duties need to be performed. This is done by the `scheduler` component. It queries the beacon node to detect which validators defined in the cluster lock are active, and what duties they need to perform for the upcoming epoch and slots. When such a slot starts, the `scheduler` emits an event indicating which validator needs to perform what duty.

### Fetch and come to consensus on **what** data to sign

A DV cluster consists of multiple operators each provided with one of the M-of-N threshold BLS private key shares per validator. The key shares are imported into the validator clients which produce partial signatures. Charon threshold aggregates these partial signatures before broadcasting them to the Beacon Chain. _But to threshold aggregate partial signatures, each validator must sign the same data._ The cluster must therefore coordinate and come to a consensus on what data to sign.

`Fetcher` fetches the unsigned duty data from the beacon node upon receiving an event from `Scheduler`. For attestations, this is the unsigned attestation, for block proposals, this is the unsigned block.

The `Consensus` component listens to events from Fetcher and starts a [QBFT](https://docs.besu-eth.org/private-networks/how-to/configure/consensus/qbft) consensus game with the other Charon nodes in the cluster for that specific duty and slot. See [Consensus](#consensus) for how it works. When consensus is reached, the resulting unsigned duty data is stored in the `DutyDB`.

### **Wait** for the VC to sign

Charon is a **middleware** distributed validator client. That means Charon doesn’t have access to the validator private key shares and cannot sign anything on demand. Instead, operators import the key shares into industry-standard validator clients (VC) that are configured to connect to their local Charon client instead of their local Beacon node directly.

Charon, therefore, serves the [Ethereum Beacon Node API](https://ethereum.github.io/beacon-APIs/#/) from the `ValidatorAPI` component and intercepts some endpoints while proxying other endpoints directly to the upstream Beacon node.

The VC queries the `ValidatorAPI` for unsigned data which is retrieved from the `DutyDB`. It then signs it and submits it back to the `ValidatorAPI` which stores it in the `PartialSignatureDB`.

### **Share** partial signatures

The `PartialSignatureDB` stores the partially signed data submitted by the local Charon client’s VC. But it also stores all the partial signatures submitted by the VCs of other peers in the cluster. This is achieved by the `PartialSignatureExchange` component that exchanges partial signatures between all peers in the cluster. All Charon clients, therefore, store all partial signatures the cluster generates.

### **Threshold Aggregate** partial signatures

The `SignatureAggregator` is invoked as soon as sufficient (any M of N) partial signatures are stored in the `PartialSignatureDB`. It performs BLS threshold aggregation of the partial signatures resulting in a final signature that is valid for the beacon chain.

### **Broadcast** final signature

Finally, the `Broadcaster` component broadcasts the final threshold aggregated signature to the Beacon client, thereby completing the duty.

### Ports

The following is an outline of the services that can be exposed by Charon.

* **:3600** - The validator REST API. This is the port that serves the consensus layer's [beacon node API](https://ethereum.github.io/beacon-APIs/). This is the port validator clients should talk to instead of their standard consensus client REST API port. Charon subsequently proxies these requests to the upstream consensus client specified by `--beacon-node-endpoints`.
* **:3610** - Charon P2P port. This is the port that Charon clients use to communicate with one another via TCP. This endpoint should be port-forwarded on your router and exposed publicly, preferably on a static IP address. This IP address should then be set on the charon run command with `--p2p-external-ip` or `CHARON_P2P_EXTERNAL_IP`.
* **:3620** - Monitoring port. This port hosts a webserver that serves Prometheus metrics on `/metrics`, a readiness endpoint on `/readyz` and a liveness endpoint on `/livez`, and a pprof server on `/debug/pprof`. This port should not be exposed publicly.

## Consensus

As described in [the architecture above](#fetch-and-come-to-consensus-on-what-data-to-sign), the nodes of a cluster must agree on what to sign for each duty. Charon uses a Byzantine fault-tolerant consensus protocol for this, so the cluster reaches agreement even if some nodes are offline, slow, or malicious. How many depends on the cluster size, see [Cluster Size and Resilience](cluster-configuration.md#cluster-size-and-resilience).

### QBFT

QBFT is an implementation of the Istanbul Byzantine Fault Tolerant (BFT) consensus algorithm, and it has been Charon's consensus protocol since early releases. QBFT v2.0 is currently the only consensus protocol Charon supports. Charon's consensus layer is pluggable, so later releases can add other protocols, but QBFT v2.0 stays in every release as the fallback.

### Rounds and Leaders

Consensus runs in rounds, and each round has a leader. The leader proposes the value for the duty, for example the attestation data or the block it fetched from its beacon node, and the cluster decides once a quorum of nodes accept it. If a round does not reach a decision before its timer expires, for example because its leader is down, the nodes move to the next round with a new leader.

Leaders rotate through the operators in their cluster lock order: the leader of a round is `(slot + duty type + round) mod n`, where duty type is the duty's [number in Charon](https://github.com/ObolNetwork/charon/blob/3d2a93685c09631248d38033a6bac909646fd93f/core/types.go#L33-L50), for example 1 for proposer and 2 for attester duties, and `n` is the number of operators. So the leaders of consecutive rounds are operators with consecutive indices, the last operator is followed by the first, and the operator that leads the first round changes every slot. How long each round lasts depends on the duty and on the fork, and is described in [Round Timers](../../advanced-and-troubleshooting/advanced/consensus-protocols.md#round-timers).

## Getting started

For more information on running Charon, take a look at our [Quickstart Guides](../../run-a-dv/start/quickstart_overview.md).
