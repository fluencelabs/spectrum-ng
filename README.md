# spectrum-ng

## Post-bootstrap prerequisites

After bootstrapping a cluster, the following resources must be created manually.

### ConfigMap: `spectrum-vars` (namespace: `flux-system`)

Created automatically by beam. Contains:

| Variable | Description |
|---|---|
| `NETWORK` | Network name (e.g. `testnet`, `mainnet`, `stage`) |

### ConfigMap: `spectrum-manual-vars` (namespace: `flux-system`, optional)

Cluster-specific overrides, created manually.

| Variable | Description |
|---|---|
| `CLUSTER_ID` | Unique cluster identifier |
| `PROVIDER` | Infrastructure provider identifier |
| `PUBLIC_SUBNET_LIST` | Public subnet list for CRD operator |
| `ENVOY_PUBLIC_SUBNET` | Public subnet for Envoy proxy |
| `STORAGE_IFACE` | Name of the Talos VLANConfig carrying DRBD replication (e.g. `storage`); the LINSTOR satellite runs in hostNetwork and nic-sync registers this interface's address — every cluster |
| `STORAGE_PREF_NIC` | Name of the LINSTOR `NetInterface` DRBD replicates over, e.g. `storage` |
| `OVN_TUNNEL_IFACE` | Interface carrying Geneve traffic, kube-ovn `--iface` (optional; default is the interface holding the node IP) |
| `OVN_POD_MTU` | Pod MTU on overlay subnets, kube-ovn `--mtu` (optional; `0` = derived from the tunnel interface). Pin the current value before moving `OVN_TUNNEL_IFACE` to a jumbo interface |
| `OVS_OVN_CPU` | Integer CPU count of the `ovs-ovn` container, as both request and limit (optional). Set together with `OVS_OVN_MEMORY` for Guaranteed QoS and an exclusive cpuset from the static CPU manager; unset keeps Burstable `200m`/`2` |
| `OVS_OVN_MEMORY` | Memory of the `ovs-ovn` container, as both request and limit, e.g. `3Gi` (optional; set with `OVS_OVN_CPU`). Unset keeps Burstable `1Gi`/`3Gi` |
| `SERVICE_CIDR` | The cluster's real service range, for kube-ovn `--service-cluster-ip-range` (optional; defaults to the chart's `10.96.0.0/12`) |
| `POD_CIDR` | The v4 CIDR of kube-ovn's `ovn-default` subnet, which the golden Image importers' AdminNetworkPolicy passes to their NetworkPolicy (optional; defaults to kube-ovn's `10.16.0.0/16`; check with `kubectl get subnet ovn-default -o jsonpath='{.spec.cidrBlock}'`) |
| `JOIN_CIDR` | The v4 CIDR of kube-ovn's `join` subnet, where the nodes' `ovn0` addresses live, which crd-admission's NetworkPolicy admits same-node webhook calls from (optional; defaults to kube-ovn's `100.64.0.0/16`; check with `kubectl get subnets.kubeovn.io join -o jsonpath='{.spec.cidrBlock}'`) |
| `NODE_CIDR` | The v4 CIDR of the cluster's node network, where the node InternalIPs live, e.g. `10.103.0.0/24`. Required on every cluster that runs crd-operator: crd-admission's NetworkPolicy admits the webhook from it (and from `JOIN_CIDR`). Check with `ip -4 addr` on a node, or the node IPs from `kubectl get node -o wide` |
| `KUBEVIRT_MIGRATION_BANDWIDTH` | KubeVirt `bandwidthPerMigration`, the bandwidth cap on each live migration, as a Kubernetes quantity per second, e.g. `32Mi` (optional; default `0Mi` = unlimited). How to choose: graph `@cloudless/fluence`, node #4321 |
| `RUSTFS_STORAGE_CLASS` | StorageClass of the RustFS data volume — `lvm-thin-r1` on single-node stage, `lvm-thin-r2` on mainnet. Required on every cluster that includes `flux/apps/storage/rustfs`; left unset, the PVC falls to the cluster's default class. Sizes per cluster: graph `@cloudless/fluence`, node #6783 |
| `RUSTFS_VOLUME_SIZE` | Size of the RustFS data volume, e.g. `200Gi` — the ceiling of all S3 data on the cluster; grows online, never shrinks. Required with `RUSTFS_STORAGE_CLASS`; left unset, the pod has no data volume and fails to start |
| `CLOUDFLARE_TOKEN` | Cloudflare API token for DNS and cert-manager |
| `LOG_HASH_SALT` | Salt for the email hashes in stored pod logs; lives in Secret `spectrum-manual-secrets`, required wherever `observability` runs. Seed once (`openssl rand -hex 16`) and never change it: a new salt stops hashes matching older logs |

### Secret: `alertmanager-config` (namespace: `observability`)

Alertmanager configuration for VMAlertmanager. Must contain the key `alertmanager.yaml`.

```bash
kubectl create secret generic alertmanager-config \
  --namespace observability \
  --from-file=alertmanager.yaml=<PATH_TO_ALERTMANAGER_CONFIG>
```

### Secret: `netbird-api-token` (namespace: `networking`)

Required on every cluster that deploys the `networking` (NetBird) app group — i.e.
all clusters running the observability stack, since Grafana joins the mesh to reach
the mesh-only authentik.networking.infrahub.fluence for OIDC.

A hand-seeded admin PAT for the per-cluster NetBird service user `spectrum-<NETWORK>`
(e.g. `spectrum-testnet`). The service user, plus the shared `dev` access
group, must already exist on the centralized management at
`netbird.infrahub.cloudless.dev`. The `netbird-token-rotate` CronJob rotates this PAT
in place afterwards.

The secret key consumed by the operator and the setup/rotate jobs is `NB_API_KEY`
(not `token`):

```bash
kubectl create namespace networking
kubectl create secret generic netbird-api-token \
  --namespace networking \
  --from-literal=NB_API_KEY=<spectrum-NETWORK_admin_PAT>
```

The `netbird-gate` Flux Kustomization health-gates the whole NetBird stack on this
secret, so the rest of the cluster reconciles normally until it is present.

### Secret: `rustfs-root` (namespace: `storage`) — generated, do not create

On clusters that include `flux/apps/storage/rustfs`, the `rustfs-root-key` Job seeds the RustFS
root key once and never rewrites it; the `rustfs-users` Job then puts the Lightmare controller's
own key into `fluence/rustfs-lightmare-controller` (so the cluster must also run `flux/apps/fluence`).
Nothing to create by hand except `RUSTFS_STORAGE_CLASS` and `RUSTFS_VOLUME_SIZE` in
`spectrum-manual-vars`, which must be in place before the cluster picks the group up. To rotate the root
key, delete `rustfs-root` and restart the `rustfs` pod after the Job has seeded a new one.

## CVE dashboard

The `CVE scan` workflow (daily and on demand) renders the `mainnet` and `testnet`
clusters with flate, scans every image with trivy for fixable HIGH/CRITICAL CVEs
and keeps the open issue **CVE Dashboard 🛡️** (label `security`) up to date. New
findings are announced in a comment that mentions `@fluencelabs/DevOps`.

crd-operator's chart and images live in `containers.cloudless.dev`; set the repository
secrets `CLOUDLESS_REGISTRY_USERNAME` / `CLOUDLESS_REGISTRY_PASSWORD` to scan them too,
otherwise the dashboard lists them as left out.
