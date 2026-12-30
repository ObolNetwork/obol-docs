---
description: "The proposer config: the signed file holding a cluster's fee recipients, gas limit and builders from the Gloas fork, how to set it up and how to change it."
sidebar_label: "Proposer Config"
slug: /advanced-and-troubleshooting/advanced/proposer-config
---

# Proposer Config

From the Gloas fork, a distributed validator cluster takes its fee recipients, gas limit and builders from the proposer config, a file Charon keeps at `.charon/vc-config/proposer-config.json`. The cluster's operators sign it, and every node holds the same proposer config. This page explains why the proposer config is needed, how to set it up for the Gloas fork and how to change it.

:::warning
The proposer config arrives in Charon `v2.0.0`. The `charon alpha proposer` and `charon alpha validator` commands are alpha and may change before they are finalised.
:::

## Why Charon Needs a Proposer Config

Before Gloas, the fee recipient and gas limit of each validator are set in the `cluster-lock.json` as a builder registration, signed during the DKG and only replaceable with [`charon feerecipient`](change-fee-recipient.md). Charon submits these registrations itself and fills in the lock's fee recipient when it fetches a block, so the validator client's own fee recipient and gas limit settings are not used.

From Gloas, the validator client signs these settings itself, ahead of each proposal, in two messages:

- **Proposer preferences** advertise the validator's fee recipient and gas limit to the P2P builders, which bid for the validator's block over the Ethereum p2p network.
- **Builder preferences** authorise Charon to request bids from each direct builder, a builder that Charon asks for bids directly.

Each validator client in the cluster signs these messages with its key share, and Charon combines a threshold of matching partial signatures into one signature, as for any other duty. A validator client with a different fee recipient, gas limit or list of builders signs a different message, so its partial signature is left out. It still signs the validator's blocks. If fewer than a threshold of validator clients sign the same message, the validator has no proposer preferences or builder preferences for that proposal and can only propose a locally built block.

The validator clients read these values from their own settings files, so every validator client in the cluster needs the same settings. The proposer config is the one source for them: the operators sign every change to it, and each operator then runs `charon alpha validator config <client>` to render it into their validator client's own format and restarts the validator client, as described in [Validator Clients](#validator-clients). Charon also uses the proposer config itself, requesting bids from the direct builders it lists and checking the preferences each validator client signs against it.

## The Proposer Config File

```json
{
  "version": "v1.0.0",
  "lock_hash": "0x4c0e...",
  "revision": 2,
  "revision_hash": "0x77ab...20d4",
  "proposer_config": {
    "0x8f2c...": {
      "fee_recipient": "0x456..."
    }
  },
  "default_config": {
    "fee_recipient": "0x123...",
    "gas_limit": "200000000",
    "builder": {
      "min_bid": "0",
      "builder_boost_factor": "100",
      "max_execution_payment": "0",
      "builders": [
        { "url": "https://builder-a.example" },
        { "url": "https://builder-b.example" }
      ]
    }
  },
  "signatures": [
    { "operator": 0, "signature": "0xab..." },
    { "operator": 1, "signature": "0xcd..." },
    { "operator": 2, "signature": "0xef..." }
  ]
}
```

`default_config` holds the settings of every validator. `proposer_config` only lists the validators whose fee recipient differs from the default, keyed by this node's public key share of the validator, which is how the validator client knows its validators. The keys therefore differ between nodes, while the rest of the file is the same on every node.

| Field | Meaning |
| --- | --- |
| `fee_recipient` | The address that receives the execution layer rewards of the validator's proposals. |
| `gas_limit` | The target gas limit of the validator's blocks, `200000000` by default. |
| `builder` | The direct builders and how their bids are valued. Without it, the validators only use P2P builders and local blocks. |
| `min_bid` | The minimum bid in gwei. A lower bid loses to the locally built block. |
| `builder_boost_factor` | The percentage applied to bids when comparing them to the locally built block, `100` by default. |
| `max_execution_payment` | The maximum execution layer payment in gwei counted when valuing a bid. `0`, the default, counts only trustless bids. |
| `builders` | The direct builders' URLs. Charon sorts them by URL, so their order does not matter. Each entry holds only a `url`: `min_bid`, `builder_boost_factor` and `max_execution_payment` apply to every builder. |

### Revisions

Each version of the proposer config has a revision number:

- **Revision 0** is unsigned. A node of an existing cluster writes it on its first start of Charon `v2.0.0`, with the cluster lock's fee recipients, and the gas limit and direct builders from the `--proposer-config-*` flags, as described in [Setting Up for the Gloas Fork](#setting-up-for-the-gloas-fork).
- **Revision 1 and later** are signed by at least a threshold of operators. The `revision_hash` covers the proposer config and is the same on every node, and each operator signs it with its Charon ENR private key. Charon verifies the signatures against the operators in the cluster lock on start.

`charon alpha proposer` shows the proposer config and names its revision as `N:hash`, for example `2:0x77ab…20d4`. Nodes with the same proposer config show the same name.

Charon reloads the proposer config when the file changes. A file with an invalid signature is logged as an error and still used, since the validator client reads it regardless. Charon does not start with a proposer config of another cluster.

## Setting Up for the Gloas Fork

An existing cluster has no proposer config before Charon `v2.0.0`. Charon writes revision 0 on its first start, so prepare the settings that go into it before upgrading:

The whole upgrade, including the client updates due before 2027-01-07, is in [Prepare for Gloas on Mainnet](../../run-a-dv/running/update-a-dv.mdx#prepare-for-gloas-on-mainnet).

1. **Agree on the settings with the other operators.** The fee recipients come from the cluster lock, or from the builder registration overrides file if you [changed a fee recipient](change-fee-recipient.md). The gas limit and the direct builders come from flags on `charon run`:

   | Setting | Flag | Default |
   | --- | --- | --- |
   | Gas limit | `--proposer-config-gas-limit` | `200000000` |
   | Direct builders | `--proposer-config-builder-urls` | none, P2P builders only |
   | Minimum bid | `--proposer-config-builder-min-bid` | `0` gwei |
   | Builder boost factor | `--proposer-config-builder-boost-factor` | `100` |
   | Maximum execution payment | `--proposer-config-builder-max-execution-payment` | `0` gwei |

   Set these flags identically on every node, so that every node writes the same revision 0. P2P builders need no configuration. If `--builder-api` is enabled and the proposer config has no direct builders, Charon warns on start.

   - **Gas limit:** leave it at the default of `200000000`, the gas limit Charon proposes for every cluster.
   - **Relays as direct builders:** relays bid with trusted payments, which a maximum execution payment of `0` counts as nothing, so the cluster would never take a relay's block. If the direct builders are relays, set `--proposer-config-builder-max-execution-payment` too, to `18446744073709551615` (uncapped) or a cap the operators agree on. See the values in [Accept Relay Bids After the DKG](#accept-relay-bids-after-the-dkg).
   - **CDVN and LCDVN** (from Charon `v2.0.0`) set the builder URLs from `MEV_RELAYS`, unless `CHARON_PROPOSER_CONFIG_BUILDER_URLS` is set. Check that `MEV_RELAYS` is the same for every operator. If it lists relays, CDVN users add `CHARON_PROPOSER_CONFIG_BUILDER_MAX_EXECUTION_PAYMENT=18446744073709551615` to their `.env`. LCDVN passes only the builder URLs to Charon, so LCDVN clusters raise the cap with step 5 below.
   - **Commit-Boost** can't serve Charon `v2.0.0`'s builder requests after the fork, as it needs builder authorisation data that Charon does not send. List the relays themselves as direct builders instead.

2. **Upgrade every node to Charon `v2.0.0` before the fork**, on mainnet at 2027-01-26 14:40:23 UTC. Each node writes revision 0 to `.charon/vc-config/proposer-config.json` on start.

3. **Check that all nodes hold the same proposer config.** `charon alpha proposer` should show the same settings on every node. Charon warns and sets `app_peerinfo_proposer_config_mismatch` to 1 for each peer whose proposer config differs from its own.

4. **Configure the validator client with the proposer config**, as described in [Validator Clients](#validator-clients).

5. **If revision 0 lists relays with a maximum execution payment of `0`,** raise it, either by correcting revision 0 as described below while it is unsigned, or with an edit ceremony, which every operator runs with `--publish`:

   ```sh
   docker run -u $(id -u):$(id -g) --rm -it -v "$(pwd)/:/opt/charon" obolnetwork/charon:v2.0.0 alpha proposer edit \
     --builder-max-execution-payment=18446744073709551615 --publish
   ```

The flags only seed revision 0. Once the file exists, changing them changes nothing: Charon warns that the flags differ from the file and keeps using the file. Change the proposer config with an [edit ceremony](#changing-the-proposer-config) instead, which signs revision 1. Until then, Charon warns after the fork that the proposer config is unsigned.

To correct a mistake in revision 0, such as a typo in a builder URL, there is no need for an edit ceremony: stop charon, delete `.charon/vc-config/proposer-config.json`, correct the flags and start Charon again, which writes revision 0 again from the corrected flags. Do this only while the proposer config is unsigned. Then update the validator client, as described in [Validator Clients](#validator-clients).

## New Clusters

A cluster created with Charon `v2.0.0` gets a signed revision 1 at creation: `charon dkg` and `charon create cluster` sign it with the operators' keys. Its settings come from the cluster definition:

| Setting | Taken from |
| --- | --- |
| Fee recipients | The definition's fee recipient of each validator. |
| Gas limit | The definition's target gas limit, `--target-gas-limit` of `charon create dkg` and `charon create cluster`, or `200000000` if it has none. |
| Direct builders | The definition's builders, new in cluster definition `v1.12.0`: the trusted block builders chosen on the [DV Launchpad](../../learn/intro/launchpad.md), or `--proposer-config-builder-urls` of `charon create dkg` and `charon create cluster`. An older definition has none. |
| Other builder settings | Their defaults: a minimum bid of `0`, a builder boost factor of `100` and a maximum execution payment of `0`. |

Run `charon alpha proposer` after the DKG to check revision 1. A cluster can change any of these settings later with an [edit ceremony](#changing-the-proposer-config).

The edit commands that change the cluster lock, such as adding operators or validators, sign the current proposer config again for the new lock. They write it to `vc-config/proposer-config.json` in their output directory, so use the whole output directory when switching to the new lock.

### Accept Relay Bids After the DKG {#accept-relay-bids-after-the-dkg}

Relays bid with trusted payments. A bid's `value`, which the beacon chain pays from the builder's balance, is `0`, and the payment is an execution payment the relay promises to make in the block it delivers. A maximum execution payment of `0`, the default, counts none of it, so a new cluster whose definition lists relays never takes their blocks and builds its own instead.

If the cluster definition lists builders, raise the maximum execution payment right after the DKG, while the operators are still online together. Every operator runs this from the node's directory and confirms the change with `y`, as in [Change a Setting](#change-a-setting):

```sh
docker run -u $(id -u):$(id -g) --rm -it -v "$(pwd)/:/opt/charon" obolnetwork/charon:v2.0.0 alpha proposer edit \
  --builder-max-execution-payment=18446744073709551615 --publish
```

The DV Launchpad shows this command on its DKG step for a cluster with builders. Pick the value with the other operators:

| Value | Effect |
| --- | --- |
| `18446744073709551615` (2^64-1 gwei) | Counts a trusted payment in full, the trust that MEV-Boost gives relays before Gloas. A relay that doesn't pay what it promised costs the validator that proposal's reward from an honest bid. |
| A lower value, in gwei | Counts a trusted payment up to that amount. |
| `0`, the default | Takes only bids whose payment the beacon chain enforces. Skip the ceremony. |

The value can be changed at any time with the same command. Then update the validator client, as described in [Validator Clients](#validator-clients). Lodestar needs `--allowDangerousTrustedPayments` for a value above 0, which `charon alpha validator config lodestar` adds to `vc-flags.txt`.

## Validator Clients

No validator client reads Charon's proposer config directly. `charon alpha validator config <client>` writes it in the client's own format, for `teku`, `prysm`, `lodestar`, `nimbus` or `lighthouse`:

```sh
docker compose exec charon charon alpha validator config lodestar
```

It writes the client's settings files and `vc-flags.txt` to `.charon/validator-config/<client>`. `vc-flags.txt` lists the flags the validator client needs in a distributed validator, one per line, to add to its command. If `charon run` has `--builder-api` enabled, pass `--builder-api` to `alpha validator config` too, so the validator client keeps requesting builder blocks before the Gloas fork. At the time of writing, the validator clients take the proposer config as follows:

| Client | Fee recipients and gas limit | Direct builders |
| --- | --- | --- |
| Teku | `teku-proposer-config.json` | In `teku-proposer-config.json`, from Teku `26.11.0` |
| Prysm | `prysm-proposer-settings.json`, with an entry for every validator | In `prysm-proposer-settings.json` |
| Lodestar | `lodestar-proposer-settings.yml` | In `lodestar-proposer-settings.yml`. A maximum execution payment above 0 needs `--allowDangerousTrustedPayments` |
| Nimbus | `suggested_fee_recipient.hex` and `suggested_gas_limit.json` in each validator's key directory | As flags in `vc-flags.txt`, one `--payload-builder-url` per builder |
| Lighthouse | `validator_definitions.yml` | `builder_definitions.yml` |

Nimbus and Lighthouse read their settings from the directory holding the validator keys. `charon alpha validator keys <client>` lays out the key shares the way the client expects, and Lighthouse needs `--lighthouse-dir` set to its data directory as Lighthouse sees it, for example `/root/.lighthouse/hoodi` in its container.

The validator clients read their settings on start. After every change to the proposer config, run `charon alpha validator config <client>` again and restart the validator client: a restart alone keeps the old settings.

:::tip
From Charon `v2.0.0`, the [CDVN](https://github.com/ObolNetwork/charon-distributed-validator-node) and [LCDVN](https://github.com/ObolNetwork/lido-charon-distributed-validator-node) repositories, and the `dv-pod` Helm chart from 0.26.0, render the validator client's settings from the proposer config when the node starts, so there is no need to run `charon alpha validator config` yourself. To apply a changed proposer config, run `docker compose down` and then `docker compose up -d`, or restart the dv-pod. Check which Charon version your node runs with `docker compose exec charon charon version`.
:::

## Changing the Proposer Config

Every change to the proposer config, such as a new fee recipient, gas limit or builder, is signed by the operators together in an edit ceremony, like a DKG. The nodes keep running throughout. Run every command below from the node's directory, the one holding `.charon`.

### Change a Setting

1. **Check that every node holds the same proposer config.** Each operator runs:

   ```sh
   docker run -u $(id -u):$(id -g) --rm -v "$(pwd)/:/opt/charon" obolnetwork/charon:v2.0.0 alpha proposer
   ```

   It shows the revision as `N:hash`, the operators that signed it, the default fee recipient, the gas limit and the direct builders. Every operator should see the same revision. `alpha proposer list` also lists the validators whose fee recipient differs from the default.

2. **Agree with the other operators on the change and a time to run the ceremony.** Pick the flags for the change. Several changes can be combined into one ceremony:

   | To change | Flags |
   | --- | --- |
   | The fee recipient of some validators | `--validator-public-keys` with `--fee-recipient-addresses`, paired in order |
   | The fee recipient of every validator | `--all` with a single address in `--fee-recipient-addresses` |
   | The gas limit | `--gas-limit` |
   | The direct builders | `--builder-urls`, which replaces the current list. Optionally `--builder-min-bid`, `--builder-boost-factor` and `--builder-max-execution-payment` |
   | Remove the direct builders | `--no-builders` |

   To make sure every operator runs exactly the same change, one person can write it into a candidate proposer config file and send it to the others, as described in [Share the Change as a Candidate Proposer Config](#share-the-change-as-a-candidate-proposer-config).

3. **At the agreed time, every operator runs the ceremony with the same flags.** For example, to raise the gas limit:

   ```sh
   docker run -u $(id -u):$(id -g) --rm -it -v "$(pwd)/:/opt/charon" obolnetwork/charon:v2.0.0 alpha proposer edit \
     --gas-limit=300000000
   ```

   The command waits until every operator has joined, with no time limit.

4. **Confirm the change.** The command shows the change and asks each operator to confirm it before signing. Check it and answer `y`. If an operator declines, the ceremony fails for everyone and nothing changes. If an operator does not join, the others keep waiting: stop the command with `Ctrl+C` and run it again later, or go ahead without them as described in [Change a Setting Without Every Operator](#change-a-setting-without-every-operator).

5. **Check the result.** Once every operator has signed, each node writes the new revision to `.charon/vc-config/proposer-config.json` and keeps the previous one as `proposer-config-revision-<N>.json` next to it. Charon picks up the new file without a restart. Run `alpha proposer` again: every operator should see the new revision.

6. **Update the validator client.** Run `charon alpha validator config <client>` again and restart the validator client, as described in [Validator Clients](#validator-clients). Until then, the validator client keeps signing with the old settings.

### Share the Change as a Candidate Proposer Config

Instead of every operator typing the change flags, one person prepares the change once:

1. **Write the candidate proposer config file.** Anyone with the cluster lock and the proposer config of any node can do this, an operator or not:

   ```sh
   docker run -u $(id -u):$(id -g) --rm -v "$(pwd)/:/opt/charon" obolnetwork/charon:v2.0.0 alpha proposer prepare \
     --output-file=.charon/candidate-proposer-config.json \
     --gas-limit=300000000
   ```

2. **Send `candidate-proposer-config.json` to every operator**, who puts it in their `.charon` directory. Alternatively, host it at an HTTP URL, which every operator passes to `--candidate-proposer-config-file` instead of the path.

3. **At the agreed time, every operator runs the ceremony with the file** in place of the change flags, then continues from step 4 of [Change a Setting](#change-a-setting):

   ```sh
   docker run -u $(id -u):$(id -g) --rm -it -v "$(pwd)/:/opt/charon" obolnetwork/charon:v2.0.0 alpha proposer edit --candidate-proposer-config-file=.charon/candidate-proposer-config.json
   ```

A candidate proposer config file only applies to the revision it was prepared for. Once the proposer config has changed, prepare a new one.

### Change a Setting Without Every Operator

By default every operator must join the ceremony. If some cannot, the others can go ahead as long as at least a threshold of operators take part: every participant adds `--participating-operator-enrs` with the same list of participating operators' ENRs, their own included.

An operator that missed a ceremony shows up as `app_peerinfo_proposer_config_mismatch` on its peers. It catches up by joining the next ceremony, where it takes the latest revision from its peers.

### Back Up and Restore the Proposer Config

The Obol API can keep a copy of every signed revision, so a node that loses its proposer config can restore it without a new ceremony. Revision 0 is unsigned and is not published.

1. **Publish each new revision.** Add `--publish` to `alpha proposer edit`, or to `charon dkg` or `charon create cluster` for a new cluster. To publish the revision a node already has:

   ```sh
   docker run -u $(id -u):$(id -g) --rm -v "$(pwd)/:/opt/charon" obolnetwork/charon:v2.0.0 alpha proposer publish
   ```

2. **To restore a lost proposer config, fetch it.** Only the cluster's operators can fetch it, and Charon checks the fetched revision against the cluster lock before writing it:

   ```sh
   docker run -u $(id -u):$(id -g) --rm -v "$(pwd)/:/opt/charon" obolnetwork/charon:v2.0.0 alpha proposer fetch
   ```

   It writes the latest published revision, or the one given with `--revision`.

3. **Update the validator client** as in step 6 of [Change a Setting](#change-a-setting).

## What the Proposer Config Replaces

From the Gloas fork, Charon no longer submits builder registrations and takes the fee recipients and gas limit from the proposer config. The following become obsolete from the fork, and the builder registrations will be removed from the cluster lock in a later version of the cluster configuration format:

| Obsolete | Replaced by |
| --- | --- |
| `builder_registration` of each validator in `cluster-lock.json` | Proposer preferences, signed ahead of each proposal |
| `target_gas_limit` in the cluster definition, as the gas limit of builder registrations | `gas_limit` in the proposer config |
| `fee_recipient_address` of each validator in the cluster definition, once the proposer config exists | `fee_recipient` in the proposer config. The definition's fee recipients still seed the proposer config of a new cluster |
| The builder registration overrides file and the `charon feerecipient` commands | `charon alpha proposer edit`. `charon feerecipient fetch` refuses to run from the fork |

[Change Fee Recipient](change-fee-recipient.md) applies to clusters before the Gloas fork only.

## Observability

| Metric | Meaning |
| --- | --- |
| `app_proposer_config_revision` | The revision of the loaded proposer config, 0 while it is unsigned. |
| `app_proposer_config_invalid` | 1 while the proposer config fails verification or cannot be loaded. |
| `app_peerinfo_proposer_config_mismatch` | 1 for each peer whose proposer config revision hash differs from this node's. |
| `core_validatorapi_proposer_preferences_mismatch_total` | Proposer preferences signed by the validator client with another fee recipient or gas limit than the proposer config, by `field`. |
| `core_validatorapi_builder_preferences_mismatch_total` | Builder preferences missing for a direct builder in the proposer config (`reason="missing"`), or signed for a builder not in it (`reason="unknown"`), by `builder`. |

A rising mismatch counter usually means the validator client still runs with old settings: run `charon alpha validator config <client>` again and restart it.
