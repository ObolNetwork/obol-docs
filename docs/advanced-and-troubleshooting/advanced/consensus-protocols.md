---
description: "How to configure Charon's consensus round timers, including the Gloas attester and proposer timers."
sidebar_label: "Configure Consensus"
slug: /advanced-and-troubleshooting/advanced/consensus-protocols
---

# Configure Consensus

Before a distributed validator cluster can sign anything, its nodes must agree on exactly what they are signing. This page covers how to adjust that agreement, mainly how long consensus rounds last for each duty. For how Charon's consensus works, including rounds, leaders and how a cluster selects its protocol, see [Consensus](../../learn/charon/intro.md#consensus) in the Introduction to Charon.

## Round Timers

Consensus runs in rounds, each with a leader, as described in [Rounds and Leaders](../../learn/charon/intro.md#rounds-and-leaders). A round timer sets when each round ends, and with it when the next leader takes over. Every node in a cluster must use the same timer, otherwise nodes disagree about when each round, and so its leader, takes over. Charon has four timers:

| Timer | `timer` label | Rounds |
| --- | --- | --- |
| Eager double linear | `eager_dlinear` | Equal rounds, 1s by default, counted from the duty's due time in the slot, so every node's rounds line up. |
| Increasing | `inc` | Round 1 lasts 1s and each later round 250ms longer. Each node counts from when it starts the duty, so rounds drift apart between nodes. |
| Linear | `linear` | A long first round, in which nodes fetch the block, then short rounds that grow by a fixed step, so a slow leader is skipped quickly. Proposer duties only. |
| Eager ahead split | `eager_ahead_split` | Starts one 3s interval before the duty's due time, then splits the duty's own interval into three 1s rounds. |

The `timer` label on the [consensus metrics](#observability) shows which timer each consensus instance used.

### Timer Extensions

Extensions adjust a timer's rounds without changing the timer itself. Most act when a node receives the round leader's proposal, extending the round so the cluster has time to decide on it:

| Extension | When it acts | Effect | Used by |
| --- | --- | --- | --- |
| `reset_on_rearm` | The node receives the leader's proposal | Restarts the round, so it lasts its full duration again from that moment | Increasing and linear timers before Gloas |
| `double_total_on_rearm` | The node receives the leader's proposal | Extends the round from its end by the time since the first round started, doubling the total | Eager double linear timer, except for attester and proposer duties from Gloas |
| `double_round_on_rearm_min_1s` | The node receives the leader's proposal | Extends the round from its end by the round's duration, by at least 1s. For a round that starts before the duty's due time, only the part after the due time counts | Eager ahead split timer, and the proposer timer from Gloas |
| `proposal_timeout` | The first round starts | Adds 500ms to the first round, for fetching the block | Proposer duties before Gloas, while the `proposal_timeout` feature flag is enabled |

Because `double_total_on_rearm` and `double_round_on_rearm_min_1s` extend from the round's scheduled end, rather than from when the proposal arrived, extended rounds still end at the same time on every node. Each node logs its timer and extensions at debug level when a consensus instance starts, for example `timer=eager_dlinear timer_extensions=[double_total_on_rearm proposal_timeout]`.

## Round Timers from the Gloas Fork {#gloas-round-timers}

From the Gloas fork, a 12 second slot is split into four 3 second intervals: block proposal (0-3s), attestation (3-6s), aggregation (6-9s) and payload attestation (9-12s). Each interval is named after what is sent at its start: blocks at 0s, attestations at 3s, aggregates at 6s and payload attestations at 9s. Attestations are due at 3s instead of 4s, so Charon's default round timers change to fit more leaders into the time that matters for each duty:

| Duty | Before Gloas | From Gloas |
| --- | --- | --- |
| Attester | Timer: eager double linear<br />Extensions: `double_total_on_rearm` | Timer: eager ahead split, starting at the start of the slot<br />Extensions: `double_round_on_rearm_min_1s` |
| Proposer | Timer: eager double linear<br />Extensions: `double_total_on_rearm`, `proposal_timeout` (1.5s first round) | Timer: eager double linear, 1.5s rounds<br />Extensions: `double_round_on_rearm_min_1s` |
| Payload attestation | – | Timer: eager ahead split, starting at 6s<br />Extensions: `double_round_on_rearm_min_1s` |
| Other duties | Timer: eager double linear<br />Extensions: `double_total_on_rearm` | Timer: eager double linear<br />Extensions: `double_total_on_rearm` |

![Gloas consensus rounds across a 12s slot. Proposer rounds start at the slot start and end at 1.5s, 3s and 4.5s by default, or 1.5s, 2.1s, 3s and 4.2s with linear. Attester rounds start at the slot start, 3s before attestations are due, and end at 4s, 5s and 6s, then 8s and 11s. Payload attestation rounds start at 6s, 3s before payload attestations are due, and end at 10s, 11s and 12s.](/img/consensus/gloas-slot-rounds.svg)

The sections below cover each duty in detail.

### Attester and Payload Attestation Duties {#gloas-attester-timer}

The slot's block should arrive and be processed within the first 3 seconds, so 3s is the safe point to fetch the data to attest to, including the new head block. That data is available as soon as the block arrives, though, so most validator clients already request it earlier, upon the beacon node's head event, and Charon does the same: it starts consensus at the start of the slot, one interval ahead of the 3s due time. Before the Gloas hardfork, attestations were due at 4s, and 1s rounds ended at 5s, 6s, 7s and so on. From the hardfork:

- As soon as a beacon node reports the slot's block as the new head, Charon fetches the attestation data from that beacon node, and the first round's leader proposes it. With a block on time, the cluster usually decides within the block proposal interval, so the data is ready both for validator clients that request it upon the head event and for those that wait until 3s.
- If no block arrives by 3s, Charon fetches the attestation data from its beacon nodes then, voting for the previous head.
- The first round lasts until 4s. The rest of the attestation interval is split into two 1s rounds, so three leaders get a chance before aggregators aggregate attestations at 6s. Later rounds grow by a further second each.

| Round | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Ends | 4s | 5s | 6s | 8s | 11s |
| Ends, once its leader has proposed | 5s | 6s | 7s | 10s | 14s |

![Gloas attester rounds when leaders are down. Leader 1's round lasts until 4s, or 5s once it has proposed. With leader 1 down, leader 2 takes over at 4s, until 5s or 6s once it has proposed. With leaders 1 and 2 down, leader 3 takes over at 5s, still before aggregation at 6s. With leaders 1 to 3 down, leader 4 only takes over at 6s, too late for this slot's aggregation, so the attestation is picked up in the next slot's.](/img/consensus/gloas-attester-leaders-down.svg)

With the first-round leader down, the second leader takes over at 4s, and with two down leaders in a row the third takes over at 5s, both still in time for this slot's aggregation at 6s. With three in a row, the fourth leader only takes over at 6s, too late for this slot's aggregation, so the attestations are picked up in the next slot's. Since leaders rotate with the slot, each operator leads the first round in 1 in `n` slots, so with one operator down, consensus on attestations waits until 4s in 1 in `n` slots.

Payload attestation duties, for validators in the payload timeliness committee, use the same timer one interval later. Consensus starts at 6s, when the execution payload is due, and payload attestations are due at 9s. Charon fetches the payload attestation data at 6s and proposes it right away if its beacon node reports both the payload and its blob data as seen. Otherwise, it fetches the data again at 9s, since either may still arrive. Payload attestations of a slot can only be included in the next slot's block, so the first three rounds give three leaders a chance before the next slot starts at 12s:

| Round | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Ends | 10s | 11s | 12s | 14s | 17s |
| Ends, once its leader has proposed | 11s | 12s | 13s | 16s | 20s |

![Gloas payload attestation rounds when leaders are down. Leader 1's round starts at 6s and lasts until 10s, or 11s once it has proposed. With leader 1 down, leader 2 takes over at 10s, until 11s or 12s once it has proposed. With leaders 1 and 2 down, leader 3 takes over at 11s, still before the next slot's block at 12s. With leaders 1 to 3 down, leader 4 only takes over at 12s, too late for the next slot's block.](/img/consensus/gloas-payload-attestation-leaders-down.svg)

### Proposer Duties {#gloas-proposer-rounds}

Validator clients request a block at the start of the slot, and the block has to reach attesters before attestations are due at 3s. A block published after 3s is missed, since attesters have already voted for the previous block. Before the fork, attestations were due at 4s, and rounds ended at 1.5s, 2.5s, 3.5s and so on, giving three leaders a chance. From the fork:

- At the start of the slot, every node aggregates its RANDAO reveal and fetches a block from its beacon node, and the first round's leader proposes its block.
- The first round lasts 1.5s, because block production can be slow, especially in the first slot of an epoch, when beacon nodes process the epoch transition. A shorter first round would often expire before the leader's block is ready and cause needless round changes.
- Later rounds also last 1.5s by default. The cluster has to agree on a block by about 2.7s, to leave time to exchange partial signatures and broadcast the signed block before 3s, so two leaders get a chance at a timely block.
- A leader that only takes over at 3s or later can't get a block published in time, so the proposal is missed. Consensus is cancelled at 4s.

| Round | 1 | 2 | 3 |
| --- | --- | --- | --- |
| Ends | 1.5s | 3s | 4.5s |
| Ends, once its leader has proposed | 3s | 4.5s | 6s |

![Gloas proposer rounds when leaders are down, default shape. Leader 1's round lasts until 1.5s, or 3s once it has proposed. With leader 1 down, leader 2 takes over at 1.5s, in time for a timely block. With leaders 1 and 2 down, leader 3 only takes over at 3s, so the block is missed. With leaders 1 to 3 down, consensus is cancelled at 4s, before leader 4 takes over, and there is no block.](/img/consensus/gloas-proposer-leaders-down.svg)

With the first-round leader down, the second leader takes over at 1.5s, still in time for a timely block. With two down leaders in a row, the third only takes over at 3s, so the block is missed. Since leaders rotate with the slot, a proposal is only missed when its first two leaders are both down, which takes two operators with consecutive indices to be down at the same time. The linear shape below gives a third leader a chance, but only suits a narrow set of clusters.

#### Linear Shape {#gloas-proposer-timer}

The linear shape gives a third leader a chance at a timely block. Its first round still lasts 1.5s, but by the second round nodes usually already have a block, so its later rounds are shorter: 600ms and 900ms, then growing by 300ms each. To enable it, set `--feature-set-enable=linear` on every node:

| Shape | How to select it | Round ends | Round ends, once its leader has proposed | Leaders with a chance at a timely block |
| --- | --- | --- | --- | --- |
| Default | Nothing to configure | 1.5s, 3.0s, 4.5s, … | 3.0s, 4.5s, 6.0s, … | Two |
| Linear | `--feature-set-enable=linear` on every node | 1.5s, 2.1s, 3.0s, 4.2s, … | 3.0s, 3.1s, 4.0s, 5.4s, … | Three |

![Timeline of the Gloas proposer consensus rounds. By default, rounds end at 1.5s, 3s and 4.5s, so only the first two leaders start before the 3s attestation due time. With linear, rounds end at 1.5s, 2.1s, 3s and 4.2s, so three leaders start before it.](/img/consensus/gloas-proposer-rounds.svg)

With the linear shape, leaders 2 and 3 both take over before 3s, so a proposal is only missed when its first three leaders are down:

![Gloas proposer rounds when leaders are down, linear shape. Leader 1's round lasts until 1.5s, or 3s once it has proposed. With leader 1 down, leader 2 takes over at 1.5s, and with leaders 1 and 2 down, leader 3 takes over at 2.1s, both in time for a timely block. Only with leaders 1 to 3 down does leader 4 take over at 3s, so the block is missed.](/img/consensus/gloas-proposer-linear-leaders-down.svg)

Nodes with different round ends would disagree on when each round, and so its leader, takes over, so the whole cluster must use the same shape, even though `linear` is set per node. Nodes agree on it once per epoch: in the last slot of each epoch, every node proposes the shape it is configured with. Once a threshold of nodes propose `linear`, every node uses it from the next epoch, including nodes that didn't enable it. Otherwise, every node uses the default.

:::warning
Enable `linear` on every node in the cluster, not only on a threshold of them. The whole cluster uses the default for the next epoch when fewer than a threshold of nodes propose `linear` in the agreement slot. With exactly a threshold, a single node that is offline in that slot is enough.
:::

A node that restarts uses the default until the cluster next agrees, which is at most one epoch, even when every node enables `linear`. Until then, its rounds end at different times from those of the rest of the cluster.

To check which shape your cluster is using, look at the `timer` label on the consensus metrics for proposer duties: `linear` or `eager_dlinear` for the default. The `round` label of `core_consensus_decided_total` shows how often proposals need more than one round, and the `leader` label of `core_consensus_round_timeouts_total` shows which operators' rounds time out.

To decide whether your cluster should use it, see [Choosing a Proposer Timer Shape](#choosing-a-proposer-timer-shape).

### Choosing a Proposer Timer Shape

With the default shape, a proposal is only missed when the first two leaders of its slot are both down. Since the leaders of consecutive rounds are operators with consecutive indices, that takes two operators with **consecutive** indices to be down at the same time. With `linear`, it takes three operators with consecutive indices.

![Leader rotation in a 7 node cluster. With operators 3 and 4 down, the slots whose first leader is operator 3 have their second leader down too, so 1 in 7 proposals is missed by default, while with linear, operator 5 still proposes in time. With operators 1 and 4 down, no two consecutive leaders are down, so all proposals are timely with either shape.](/img/consensus/gloas-proposer-leaders.svg)

| Cluster | Operators down | Default | Linear |
| --- | --- | --- | --- |
| 4 nodes | Any 1 | All timely | All timely |
| 7 nodes | Any 1 | All timely | All timely |
| 7 nodes | 2 not consecutive, for example 1 and 4 | All timely | All timely |
| 7 nodes | 2 consecutive, for example 3 and 4 | 1 in 7 missed | All timely |
| 10 nodes | 2 consecutive | 1 in 10 missed | All timely |
| 10 nodes | 3 consecutive | 2 in 10 missed | 1 in 10 missed |

The table assumes the remaining nodes are healthy and quick enough.

The default suits most clusters, in particular those that do not have nodes down. Only consider `linear` if both of the following hold:

- **Consecutive outages are a real risk.** Your cluster has 6 or more nodes, so it keeps signing with two operators down, and operators with consecutive indices are likely to be down at the same time, for example because they share a hosting provider, a data centre or a maintenance window.
- **Every node is highly performant.** With `linear`, the second leader has 600ms and the third 900ms to get its proposal to the other nodes, instead of 1.5s each. That leaves no room for a slow beacon node or high latency between nodes.

If either doesn't hold, keep the default. With `linear`, a leader that is up but slow is skipped, so a slow node can cause missed proposals that the default would have produced in time.

## Round Timers Before the Gloas Fork

Before the fork, these [feature flags](feature-flags.md) select the timers, and each only affects the node it is set on, so set them on every node:

| Flag | Default | Effect before the Gloas fork |
| --- | --- | --- |
| `eager_double_linear` | Enabled | Uses the eager double linear timer for all duties. Disabling it, with `--feature-set-disable=eager_double_linear`, falls back to the increasing timer. |
| `proposal_timeout` | Enabled | Adds the `proposal_timeout` [extension](#timer-extensions): 500ms more in the first round of proposer duties, for fetching the block. |
| `linear` | Disabled | Uses the linear timer for proposer duties, with a 1s first round and 200ms steps, taking precedence over `eager_double_linear`. From the fork, it selects the [proposer timer shape](#gloas-proposer-timer) instead. |

## Observability

The following consensus metrics are exposed by Charon:

- `core_consensus_decided_rounds`.
- `core_consensus_decided_leader_index`.
- `core_consensus_decided_total`.
- `core_consensus_decided_delay_seconds`.
- `core_consensus_duration_seconds`.
- `core_consensus_error_total`.
- `core_consensus_insufficient_round_changes_total`.
- `core_consensus_phase_duration_seconds`.
- `core_consensus_round_timeouts_total`.
- `core_consensus_timeout_total`.

Each of these metrics carries a `protocol` label, the consensus protocol of the instance, which is always QBFT v2.0 today.

For debugging, Charon exposes a `/debug/consensus` HTTP endpoint on the [debug address](../../learn/charon/charon-cli-reference.md), which returns a `consensus_messages.pb.gz` file containing the most recent consensus messages. Each message is tagged with the protocol it belongs to.

## Consensus Protocol

Charon can switch a cluster to another consensus protocol, but so far only QBFT v2.0 has been deemed viable, so there is nothing to configure. The `consensus_protocol` field in the cluster definition file and the `--consensus-protocol` flag only accept `qbft`, which is also the default.

## Related Topics

- [Introduction to Charon](../../learn/charon/intro.md), for how consensus works.
- [CLI Reference](../../learn/charon/charon-cli-reference.md).
- [Charon Networking](../../learn/charon/charon-networking.md).
