---
description: "Documenting a Distributed Validator Cluster in a standardized file format"
sidebar_label: "Cluster Configuration"
slug: /learn/charon/cluster-configuration
---

# Cluster Configuration

:::warning
These cluster definition and cluster lock files are a work in progress. The intention is for the files to be standardized for operating distributed validators via the [EIP process](https://eips.ethereum.org/) when appropriate.
:::

This document describes the configuration options for running a Charon client or cluster.

A Charon cluster is configured in two steps:

* `cluster-definition.json` which defines the intended cluster configuration before keys have been created in a distributed key generation ceremony.
* `cluster-lock.json` which includes and extends `cluster-definition.json` with distributed validator BLS public key shares.

In the case of a solo operator running a cluster, the [`charon create cluster`](charon-cli-reference.md#create-a-full-cluster-locally) command combines both steps into one and just outputs the final `cluster-lock.json` without a DKG step.

## Cluster Definition File

The `cluster-definition.json` is provided as input to the DKG which generates keys and the `cluster-lock.json` file.

### Using the CLI

The [`charon create dkg`](charon-cli-reference.md#creating-the-configuration-for-a-dkg-ceremony) command is used to create the `cluster-definition.json` file which is used as input to `charon dkg`.

The schema of the `cluster-definition.json` is defined as:

```json
{
  "name": "best cluster", // Optional cosmetic identifier
  "uuid": "1234-abcdef-1234-abcdef", // Random unique identifier.
  "creator": {
    "address": "0x123..abfc", //ETH1 address of the creator
    "config_signature": "0x123654...abcedf" // EIP712 Signature of config_hash using creator privkey
  },
  "version": "v1.10.0", // Schema version
  "num_validators": 1, // Number of distributed validators to be created in cluster-lock.json
  "threshold": 3, // Optional threshold required for signature reconstruction
  "dkg_algorithm": "default", // Optional DKG algorithm for key generation
  "fork_version": "0x10000910", // Chain/Network identifier
  "config_hash": "0xabcfde...acbfed", // Hash of the static (non-changing) fields
  "timestamp": "2025-01-01T12:00:00+00:00", // Creation timestamp
    "operators": [
    {
      "address": "0x123..abfc", // ETH1 address of the operator
      "enr": "enr://abcdef...12345", // Charon node ENR
      "enr_signature": "0x123654...abcedf", // EIP712 Signature of ENR by ETH1 address priv key
      "config_signature": "0x123456...abcdef" // EIP712 Signature of config_hash by ETH1 address priv key
    },
    {
      "address": "0x123..abfc", 
      "enr": "enr://abcdef...12345", 
      "enr_signature": "0x123654...abcedf", 
      "config_signature": "0x123456...abcdef" 
    },
    {
      "address": "0x123..abfc", 
      "enr": "enr://abcdef...12345", 
      "enr_signature": "0x123654...abcedf", 
      "config_signature": "0x123456...abcdef" 
    },
    {
      "address": "0x123..abfc", 
      "enr": "enr://abcdef...12345", 
      "enr_signature": "0x123654...abcedf", 
      "config_signature": "0x123456...abcdef" 
    }
  ],
  "definition_hash": "0xabcdef...abcedef", // Final hash of all fields
  "validators": [
    {
      "fee_recipient_address": "0x123..abfc", // ETH1 fee_recipient address of validator
      "withdrawal_address": "0x123..abfc" // ETH1 withdrawal address of validator
    }
  ],
  "deposit_amounts": [ // Optional partial deposit amounts in gwei (v1.8.0+)
    "32000000000"
  ],
  "consensus_protocol": "", // Optional preferred consensus protocol, e.g. "qbft" (v1.9.0+)
  "target_gas_limit": 36000000, // Preferred target gas limit, defaults to 36000000 (v1.10.0+)
  "compounding": false // Use 0x02 compounding withdrawal credentials (v1.10.0+)
}
```

#### Cluster definition versions

Charon defaults to schema version `v1.10.0` for new clusters and still reads clusters created with older versions. Recent versions added the following fields:

| Version | Added |
| --- | --- |
| `v1.10.0` | `target_gas_limit` (defaults to `36000000` when not set) and `compounding`, which creates validators with `0x02` compounding withdrawal credentials. |
| `v1.9.0` | `consensus_protocol`, the cluster's preferred [consensus protocol](../../advanced-and-troubleshooting/advanced/consensus-protocols.md#consensus-protocol). When not set, `qbft` is used. |
| `v1.8.0` | `deposit_amounts`, a list of [partial deposit](../../advanced-and-troubleshooting/advanced/partial-deposit.md) amounts in gwei that must sum to between 32 and 2048 ETH. When not set, deposits of 1 ETH and 32 ETH are generated. In the lock file, `deposit_data` is replaced by `partial_deposit_data`. |
| `v1.7.0` | `builder_registration` per distributed validator (pre-generated MEV registrations) and `node_signatures` in the lock file. |
| `v1.6.0` | `deposit_data` per distributed validator in the lock file, so anyone holding the lock, such as the creator, can activate the validators. |
| `v1.5.0` | The `validators` list, allowing a different fee recipient and withdrawal address for each validator. |
| `v1.4.0` | The `creator` structure, recording who created the definition (including non-operators). |

### Using the DV Launchpad

* A `leader/creator`, that wishes to coordinate the creation of a new Distributed Validator Cluster navigates to the launchpad and selects "Create new Cluster".
* The `leader/creator` uses the user interface to configure all of the important details about the cluster including:
  * The `Withdrawal Address` for the created validators;
  * The `Fee Recipient Address` for block proposals if it differs from the withdrawal address;
  * The number of distributed validators to create;
  * The list of participants in the cluster specified by Ethereum address(/ENS);
  * The threshold of fault tolerance required.
* These key pieces of information form the basis of the cluster configuration. These fields (and some technical fields like DKG algorithm to use) are serialized and merklized to produce the definition's `cluster_definition_hash`. This merkle root will be used to confirm that there is no ambiguity or deviation between definitions when they are provided to Charon nodes.
* Once the `leader/creator` is satisfied with the configuration they publish it to the launchpad's data availability layer for the other participants to access. (For early development the launchpad will use a centralized backend db to store the cluster configuration. Near production, solutions like IPFS or arweave may be more suitable for the long-term decentralization of the launchpad.)

## Cluster Lock File

The `cluster-lock.json` has the following schema:

```json
{
  "cluster_definition": {...},                              // Cluster definition json, identical schema to above,
  "distributed_validators": [                               // Length equal to cluster_definition.num_validators.
    {
      "distributed_public_key":  "0x123..abfc",             // DV root pubkey
      "public_shares": [ "abc...fed", "cfd...bfe"],         // Length equal to cluster_definition.operators
      "partial_deposit_data": [
        {
          "pubkey": "0x123..abfc",
          "withdrawal_credentials": "0x123..abfc",
          "amount": "32000000000",
          "signature": "0x123456...abcdef",
          "deposit_data_root": "0x123456...abcdef"
        }
      ],
      "builder_registration": {
        "message": {
          "fee_recipient": "0x123456...abcdef",
          "gas_limit": 30000000,
          "timestamp": 1696000704,
          "pubkey": "0x123456...abcdef"
        },
        "signature": "0x123456...abcdef"
        }
    }
  ],
  "signature_aggregate": "abcdef...abcedef",                 // BLS aggregate signature of the lock hash signed by each DV pubkey.
  "lock_hash": "abcdef...abcedef",                          // definition_hash plus distributed_validators
  "node_signatures": [
    "0x123456...abcdef",
    "0x123456...abcdef",
    "0x123456...abcdef",
    "0x123456...abcdef"
  ]
}
```

## Cluster Size and Resilience

The cluster size (the number of nodes/operators in the cluster) determines the resilience of the cluster; its ability to remain operational under diverse failure scenarios. Larger clusters can tolerate more faulty nodes. However, increased cluster size implies higher operational costs and potential network latency, which may negatively affect performance.

Optimal cluster size is therefore a trade-off between resilience (larger is better) vs cost-efficiency and performance (smaller is better).

Cluster resilience can be broadly classified into two categories:

* [**Byzantine Fault Tolerance (BFT)**](https://en.wikipedia.org/wiki/Byzantine_fault) - the ability to tolerate nodes that are actively trying to disrupt the cluster.
* [**Crash Fault Tolerance (CFT)**](https://en.wikipedia.org/wiki/Fault_tolerance) - the ability to tolerate nodes that have crashed or are otherwise unavailable.

Different cluster sizes tolerate different counts of byzantine vs crash nodes. In practice, hardware and software crash relatively frequently, while byzantine behavior is relatively uncommon. However, Byzantine Fault Tolerance is crucial for trust minimized systems like distributed validators. Thus, cluster size can be chosen to optimize for either BFT or CFT.

The table below lists different cluster sizes and their characteristics:

* `Cluster Size` - the number of nodes in the cluster.
* `Threshold` - the minimum number of nodes that must collaborate to reach consensus quorum and to create signatures.
* `BFT #` - the maximum number of byzantine nodes that can be tolerated.
* `CFT #` - the maximum number of crashed nodes that can be tolerated.

| Cluster Size | Threshold | BFT # | CFT # | Note                               |
| ------------ | --------- | ----- | ----- | ---------------------------------- |
| 1            | 1         | 0     | 0     | ❌ Invalid: Not CFT nor BFT!        |
| 2            | 2         | 0     | 0     | ❌ Invalid: Not CFT nor BFT!        |
| 3            | 2         | 0     | 1     | ⚠️ Warning: CFT but not BFT!       |
| 4            | 3         | 1     | 1     | ✅ CFT and BFT optimal for 1 faulty |
| 5            | 4         | 1     | 1     |                                    |
| 6            | 4         | 1     | 2     | ✅ CFT optimal for 2 crashed        |
| 7            | 5         | 2     | 2     | ✅ BFT optimal for 2 byzantine      |
| 8            | 6         | 2     | 2     |                                    |
| 9            | 6         | 2     | 3     | ✅ CFT optimal for 3 crashed        |
| 10           | 7         | 3     | 3     | ✅ BFT optimal for 3 byzantine      |
| 11           | 8         | 3     | 3     |                                    |
| 12           | 8         | 3     | 4     | ✅ CFT optimal for 4 crashed        |
| 13           | 9         | 4     | 4     | ✅ BFT optimal for 4 byzantine      |
| 14           | 10        | 4     | 4     |                                    |
| 15           | 10        | 4     | 5     | ✅ CFT optimal for 5 crashed        |
| 16           | 11        | 5     | 5     | ✅ BFT optimal for 5 byzantine      |
| 17           | 12        | 5     | 5     |                                    |
| 18           | 12        | 5     | 6     | ✅ CFT optimal for 6 crashed        |
| 19           | 13        | 6     | 6     | ✅ BFT optimal for 6 byzantine      |
| 20           | 14        | 6     | 6     |                                    |
| 21           | 14        | 6     | 7     | ✅ CFT optimal for 7 crashed        |
| 22           | 15        | 7     | 7     | ✅ BFT optimal for 7 byzantine      |

The table above is determined by the QBFT consensus algorithm with the following formulas from [this](https://arxiv.org/pdf/1909.10194.pdf) paper:

```shell
n = cluster size

Threshold: min number of honest nodes required to reach quorum given size n
Quorum(n) = ceiling(2n/3)

BFT #: max number of faulty (byzantine) nodes given size n
f(n) = floor((n-1)/3)

CFT #: max number of unavailable (crashed) nodes given size n
crashed(n) = n - Quorum(n)
```
