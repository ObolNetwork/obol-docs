# Update a DV

It is highly recommended to upgrade your DV stack from time to time. This ensures that your node is secure, performant, up-to-date and you don't miss important hard forks.

To do this, follow these steps:

<Tabs>
<TabItem value="charon-distributed-validator-node" label="charon-distributed-validator-node">
```sh
cd charon-distributed-validator-node
```

#### Pull latest changes to the repo<a id="pull-latest-changes-to-the-repo"></a> {#pull-latest-changes-to-the-repo}
```sh
git pull
```

#### Create (or recreate) your DV stack<a id="create-or-recreate-your-dv-stack"></a> {#create-or-recreate-your-dv-stack}
```sh
docker compose up -d --build
```

:::info[Engine API secret]
Older releases shipped the same Engine API (JWT) secret, `jwt/jwt.hex`, to every operator. Current releases generate one per node, in a Docker volume. You don't need to do anything beyond the steps above: `docker compose up -d` creates the new secret and recreates the execution and consensus clients so that both use it, which restarts them once. Recreate both with the same command. If you only start one of them, it cannot authenticate to the other until that one is recreated too.

If `git pull` stops because you changed `jwt/jwt.hex`, run `git checkout jwt/jwt.hex` and pull again. If one of the two clients runs outside this repo and you need to keep your own secret, copy `jwt/jwt.hex` aside first and put it back after the pull. The stack then uses your secret instead of generating one.
:::

:::danger
If you run more than one node in a DV Cluster, please take caution upgrading them simultaneously. Particularly if you are updating or changing the validator client used or recreating disks. It is recommended to update nodes on a sequential basis to minimize liveness and safety risks.
:::

#### Conflicts<a id="conflicts"></a> {#conflicts}
You may get a `git conflict` error similar to this:

```sh
error: Your local changes to the following files would be overwritten by merge:
prometheus/prometheus.yml

Please commit your changes or stash them before you merge.
```

This is probably because you have made some changes to some of the files, for example to the `prometheus/prometheus.yml` file.

To resolve this error, you can either:

*   Stash and reapply changes if you want to keep your custom changes:

    ```sh
    git stash                       # Stash your local changes
    git pull                        # Pull the latest changes
    git stash apply                 # Reapply your changes from the stash
    docker-compose up -d --build    # Recreate your DV stack
    ```

    After reapplying your changes, manually resolve any conflicts that may arise between your changes and the pulled changes using a text editor or Git's conflict resolution tools.
*   Override changes and recreate configuration if you don't need to preserve your local changes and want to discard them entirely:

    ```sh
    git reset --hard                # Discard all local changes and override with the pulled changes
    git pull                        # Pull the latest changes
    docker-compose up -d --build    # Recreate your DV stack
    ```

    After overriding the changes, you will need to recreate your DV stack using the updated files. By following one of these approaches, you should be able to handle Git conflicts when pulling the latest changes to your repository, either preserving your changes or overriding them as per your requirements.
</TabItem>

<TabItem value="charon-distributed-validator-cluster" label="charon-distributed-validator-cluster">
```sh
cd charon-distributed-validator-cluster
```

#### Pull latest changes to the repo<a id="pull-latest-changes-to-the-repo"></a> {#pull-latest-changes-to-the-repo}
```sh
git pull
```

#### Create (or recreate) your DV stack<a id="create-or-recreate-your-dv-stack"></a> {#create-or-recreate-your-dv-stack}
```sh
docker compose up -d --build
```

:::info[Engine API secret]
Older releases shipped the same Engine API (JWT) secret, `jwt/jwt.hex`, to every operator. Current releases generate one per node, in a Docker volume. You don't need to do anything beyond the steps above: `docker compose up -d` creates the new secret and recreates the execution and consensus clients so that both use it, which restarts them once. Recreate both with the same command. If you only start one of them, it cannot authenticate to the other until that one is recreated too.

If `git pull` stops because you changed `jwt/jwt.hex`, run `git checkout jwt/jwt.hex` and pull again. If one of the two clients runs outside this repo and you need to keep your own secret, copy `jwt/jwt.hex` aside first and put it back after the pull. The stack then uses your secret instead of generating one.
:::

:::danger
If you run more than one node in a DV Cluster, please take caution upgrading them simultaneously. Particularly if you are updating or changing the validator client used or recreating disks. It is recommended to update nodes on a sequential basis to minimize liveness and safety risks.
:::

#### Conflicts<a id="conflicts"></a> {#conflicts}
You may get a `git conflict` error similar to this:

```sh
error: Your local changes to the following files would be overwritten by merge:
prometheus/prometheus.yml

Please commit your changes or stash them before you merge.
```

This is probably because you have made some changes to some of the files, for example to the `prometheus/prometheus.yml` file.

To resolve this error, you can either:

*   Stash and reapply changes if you want to keep your custom changes:

    ```sh
    git stash                       # Stash your local changes
    git pull                        # Pull the latest changes
    git stash apply                 # Reapply your changes from the stash
    docker-compose up -d --build    # Recreate your DV stack
    ```

    After reapplying your changes, manually resolve any conflicts that may arise between your changes and the pulled changes using a text editor or Git's conflict resolution tools.
*   Override changes and recreate configuration if you don't need to preserve your local changes and want to discard them entirely:

    ```sh
    git reset --hard                # Discard all local changes and override with the pulled changes
    git pull                        # Pull the latest changes
    docker-compose up -d --build    # Recreate your DV stack
    ```

    After overriding the changes, you will need to recreate your DV stack using the updated files. By following one of these approaches, you should be able to handle Git conflicts when pulling the latest changes to your repository, either preserving your changes or overriding them as per your requirements.
</TabItem>

<TabItem value="helm" label="Helm">
#### Update the Helm repository

```sh
helm repo update obol
helm search repo obol/dv-pod --versions | head   # available chart versions
helm list -n dv-pod                               # the chart version you run now
```

#### Upgrade the release

Pin the chart version you're moving to:

```sh
helm upgrade my-dv-pod obol/dv-pod --version 0.25.0 -n dv-pod --reset-then-reuse-values
```

This upgrades your Charon and validator client containers to that chart version while keeping your existing configuration values. `--reset-then-reuse-values` (Helm 3.14 or later) also applies the new chart's defaults; plain `--reuse-values` keeps the old release's defaults too, which can leave out new settings such as 0.23's security context or 0.24's Charon version. Without `--version`, Helm installs whatever chart is newest in the repository.

In the Obol Stack, a dv-pod installed with `obol app` is upgraded with `obol app upgrade <app>/<id> --version <version>`; see [Run Your Part of a DV](../../obol-stack/run-a-dv.md#upgrade-or-remove).

:::info
Check the [chart changelog](https://github.com/ObolNetwork/helm-charts/releases) before upgrading to review any breaking changes or new configuration options.
:::

:::warning[Upgrading from a chart older than 0.22.0]
Chart 0.22.0 reworks how the pod starts. Read the chart's [upgrade notes](https://github.com/ObolNetwork/helm-charts/tree/main/charts/dv-pod#upgrading-from-chart--022) first. In short:

* The pod gets new init containers (`dkg-sidecar`, `charon-dkg`, `dkg-report`) that run on **every** start, including on nodes that already have a cluster-lock, where they finish straight away. The upgrade restarts the pod, and it can't start until it can pull the `obolnetwork/charon-dkg-sidecar` image version that the chart uses. Check that image is published before you upgrade.
* Your node keeps its identity. The chart reuses the ENR Secret the release already mounts, and it never generates a new key on upgrade. New installs get a per-release Secret, `<release>-enr-key`.
* Existing releases keep `mode: auto`, which works out the same behaviour as before from your values.
* The values schema is now strict: unknown keys are rejected. Remove typos, and keys the chart never had, from your values.
* `charon.builderApi` and `charon.directConnectionEnabled` are booleans, and `"false"` now really turns them off.
* A readiness probe (`/readyz`) is on, and volumes are kept when the StatefulSet is deleted or scaled down.

After the upgrade, check that the pod is `Running` and Charon is ready (`kubectl get pod my-dv-pod-0 -n dv-pod`).
:::

:::warning[Upgrading from a chart older than 0.23.0]
Chart 0.23.0 hides your key shares from the Charon container, which never reads them. Read the chart's [upgrade notes](https://github.com/ObolNetwork/helm-charts/tree/main/charts/dv-pod#upgrading-from-chart--023) first. In short:

* Back up `charon-data` from the `validator-client` container (`kubectl cp … -c validator-client`). A copy from the Charon container (`-c dv-pod`) now has an empty `validator_keys/`.
* Charon commands that need the key shares, such as `charon exit sign` and `charon edit`, no longer work through `kubectl exec -c dv-pod`. Run them with a local Charon of the same version against a backup copy of `charon-data`.
* The Charon container now runs as a non-root user with a default seccomp profile, and every container has a memory limit. Upgrade with `--reset-then-reuse-values` so these defaults apply. If you override `containerSecurityContext`, keep Charon non-root and without `CAP_SYS_ADMIN`.
* The rolling update only replaces a pod that is ready. Afterwards, check that `kubectl exec my-dv-pod-0 -n dv-pod -c dv-pod -- ls -A /charon-data/validator_keys` prints nothing. If it lists files, delete the pod (`kubectl delete pod my-dv-pod-0 -n dv-pod`) so it restarts on the new spec.
:::

:::warning[Upgrading from a chart older than 0.25.0]
Chart 0.25.0 makes Hoodi and Sepolia DVs Gloas-ready. Read the chart's [upgrade notes](https://github.com/ObolNetwork/helm-charts/tree/main/charts/dv-pod#upgrading-from-chart--025-hoodi-gloas) first. In short:

* On Hoodi and Sepolia it runs Charon `v2.0.0-rc6` and validator clients that schedule Gloas (Lighthouse `v8.4.0-rc.1` on Hoodi). Every node of a Hoodi cluster needs Charon v2.0.0-rc5 or newer before the fork, at 2026-12-15 19:12:24 UTC. Mainnet stays on Charon `v1.11.4`.
* Upgrade with `--reset-then-reuse-values`. Plain `--reuse-values` keeps the old `image.tag: v1.11.4`, which now fails the render on Hoodi and Sepolia. Remove `charon.p2pAllowlist` / `p2pDenylist` too: Charon v2 removed them.
* For now, the chart doesn't pass Charon v2's proposer config to the validator client, so after the fork the cluster proposes locally built blocks only.
:::

:::warning[Upgrading from a chart older than 0.24.0]
Chart 0.24.0 runs Charon `v1.11.4` and newer default validator client images. Read the chart's [upgrade notes](https://github.com/ObolNetwork/helm-charts/tree/main/charts/dv-pod#upgrading-from-chart--024) first. In short:

* The Charon version is a chart value. Upgrade with `--reset-then-reuse-values`, or `--reuse-values` keeps Charon `v1.11.3`. Validator client images you pinned with `validatorClient.image.tag` stay as they are.
* Charon v1.11 doesn't support the Gloas fork. For Hoodi and Sepolia, go on to chart 0.25.0 (above).
* The new `mode: enr` publishes a node's ENR before a cluster definition exists, without running a pod. Don't switch a running validator to it.
:::

:::tip[Let Claude do this]
With the [Obol agent skills](../../agent-skills/README.md) installed, paste this into Claude Code:

```text
Upgrade my DVpod to the latest dv-pod chart release, pinned with --version. Review the changelog for breaking changes first and confirm the cluster is healthy afterwards.
```
:::

:::danger
If you run more than one node in a DV Cluster, please take caution upgrading them simultaneously. Particularly if you are updating or changing the validator client used or recreating disks. It is recommended to update nodes on a sequential basis to minimize liveness and safety risks.
:::
</TabItem>
</Tabs>
