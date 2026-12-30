---
description: "How and where to run DVs"
sidebar_label: "How and Where To Run DVs"
slug: /run-a-dv/prepare/how_where_dvs
---

# How and Where To Run DVs

## Launchers and Deployment Tooling

* [Obol CDVN](https://github.com/ObolNetwork/charon-distributed-validator-node)
* [Obol K8s](https://github.com/ObolNetwork/charon-k8s-distributed-validator-node)
* [Obol Helm Charts](https://github.com/ObolNetwork/helm-charts)
* [Obol Ansible Playbooks](https://github.com/ObolNetwork/obol-ansible)
* [Dappnode](https://docs.dappnode.io/docs/user/staking/ethereum/dvt-technologies/obol-network/)
* [Stereum](https://stereum.net/)
* [Sedge](https://github.com/ObolNetwork/sedge/blob/develop/docs/docs/quickstart/charon.mdx)
* [Terraform Charon Relay](https://github.com/ObolNetwork/terraform-charon-relay)
* [Terraform Grafana Charon dashboards](https://github.com/ObolNetwork/terraform-grafana-dashboards)

## Quickstart Guides

* [Run a DV alone](../start/create-a-dv-alone.mdx)
* [Run a DV as a group](../start/create-a-dv-with-a-group.mdx)

## Client Versions {#client-versions}

Mainnet disables attester slashings ([EIP-8560](https://eips.ethereum.org/EIPS/eip-8560)) at 2027-01-07 06:27:35 UTC, and forks to Gloas at 2027-01-26 14:40:23 UTC. Update your clients before the first date, and Charon before the second. See [Prepare for Gloas on Mainnet](../running/update-a-dv.mdx#prepare-for-gloas-on-mainnet).

Charon `v2.0.0` is released with these beacon node and validator client versions, which the CDVN and LCDVN repositories use from Charon `v2.0.0`:

| Client | Version |
| --- | --- |
| Charon | `v2.0.0` |
| Teku | `26.12.1` |
| Lighthouse | `v9.0.0` |
| Lodestar | `v2.1.1` |
| Nimbus | `v26.12.1` |
| Prysm | `v7.5.0` |

For each client team's release for the January 7 upgrade, including Grandine, see the Ethereum Foundation's [Consensus Layer upgrade for January 7, 2027](https://blog.ethereum.org/2026/12/29/cl-upgrade-jan727). Charon reports whether your beacon node, validator client and execution client are ready for a scheduled fork in its `app_fork_readiness` metric.

The beacon node and validator client combinations tested with each Charon version are in its [release notes](https://github.com/ObolNetwork/charon/releases/). A Teku beacon node needs the `--validators-graffiti-client-append-format=DISABLED` flag to produce blocks properly.
