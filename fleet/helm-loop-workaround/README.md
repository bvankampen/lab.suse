# Helm upgrade loop workaround

Temporary fix for RKE2 and K3s v1.37.3, where some packaged Helm charts fail every
upgrade and are retried forever.

## Problem

The `helm-install-*` job in `kube-system` fails with:

```
Error: UPGRADE FAILED: invalid client update option(s): forceConflicts enabled when serverSideApply disabled
```

It only affects `HelmChart` objects with `takeOwnership: true`. For those, the job
(`klipper-helm`) disables server-side apply, but a wrong comparison in the script
leaves `--force-conflicts` in place. Helm 4 rejects that combination. RKE2 and K3s set
`forceConflicts: true` on their packaged charts, so the upgrade fails and, with
`failurePolicy: retry`, starts again every few seconds.

The constant jobs and release revisions cost CPU. On a small management cluster this
made Rancher very slow.

| Distribution | Affected charts                                |
| ------------ | ---------------------------------------------- |
| RKE2         | `rke2-gateway-api-crd`, `rke2-runtimeclasses`  |
| K3s          | `gateway-api-crd`                              |

Seen with `klipper-helm` `v0.14.0-build20261117` (RKE2) and `v0.14.0-build20261106` (K3s).

## Check a cluster

```sh
kubectl -n kube-system get secrets -l owner=helm --sort-by=.metadata.creationTimestamp --show-labels | tail
```

A release with a high, rising `version` label and `status=failed` points to this loop.

## Fix in this directory

A `HelmChartConfig` per affected chart, which overrides the packaged `HelmChart`:

- `forceConflicts: false` removes the flag that Helm rejects.
- `failurePolicy: retry` is set explicitly, because the `HelmChartConfig` default is
  `reinstall`, which uninstalls the release first and could delete CRDs.

| Bundle | Clusters (`management.cattle.io/cluster-display-name`) |
| ------ | ------------------------------------------------------ |
| `rke2` | `local` (rancher.suse), `demolab`                      |
| `k3s`  | `homelab`, `private-registry`                          |

`takeOwnership: true` in `fleet.yaml` lets Fleet adopt objects that were created by hand.

## Permanent fix and removal

The bug is fixed in `klipper-helm` `v0.14.2-build20261207`, which ships with
RKE2 `v1.37.4+rke2r1` and K3s `v1.37.4+k3s1`.

After upgrading a cluster, remove it from `overrideTargets` in the matching
`fleet.yaml`. Fleet then deletes the `HelmChartConfig`. Delete this directory when no
cluster is left.

## References

- [k3s-io/helm-controller#367](https://github.com/k3s-io/helm-controller/issues/367): takeOwnership charts fail every upgrade with Helm 4 (closed)
- [k3s-io/helm-controller#368](https://github.com/k3s-io/helm-controller/issues/368): the wrong comparison in `get_ssa_args()` (closed)
- [k3s-io/klipper-helm#151](https://github.com/k3s-io/klipper-helm/pull/151): the fix (merged 2026-12-07)
- [k3s-io/k3s#15097](https://github.com/k3s-io/k3s/issues/15097), [k3s-io/k3s#15100](https://github.com/k3s-io/k3s/issues/15100): reports for K3s (open on 2026-12-24)
- [rancher/rke2#12138](https://github.com/rancher/rke2/issues/12138): report for RKE2 (open on 2026-12-24)
