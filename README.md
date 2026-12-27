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
| `JOIN_CIDR` | The v4 CIDR of kube-ovn's `join` subnet, where the nodes' `ovn0` addresses live, which crd-admission's NetworkPolicy admits same-node webhook calls from; the value is also reserved against tenant Subnets through crd-operator `reservedSubnetCidrs` (optional; defaults to kube-ovn's `100.64.0.0/16`; check with `kubectl get subnets.kubeovn.io join -o jsonpath='{.spec.cidrBlock}'`) |
| `NODE_CIDR` | The v4 CIDR of the cluster's node network, where the node InternalIPs live, e.g. `10.103.0.0/24`. Required on every cluster that runs crd-operator: crd-admission's NetworkPolicy admits the webhook from it (and from `JOIN_CIDR`). Check with `ip -4 addr` on a node, or the node IPs from `kubectl get node -o wide` |
| `KUBEVIRT_MIGRATION_BANDWIDTH` | KubeVirt `bandwidthPerMigration`, the bandwidth cap on each live migration, as a Kubernetes quantity per second, e.g. `32Mi` (optional; default `0Mi` = unlimited). How to choose: graph `@cloudless/fluence`, node #4321 |
| `FLOWLOG_PUBLIC_SRC_REGEX` | The cluster's public-IP pools (the underlay subnets in `PUBLIC_SUBNET_LIST`) as one regex over a whole IPv4 address; the flow attribution journal drops connections from these addresses. Optional; unset journals public-IP traffic too. Format, examples and the check before setting it: `docs/flow-attribution-journal.md`, "Public-IP pools" — a wrong value stops all of alloy-logs, not only the journal |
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

### Secret: `crd-operator-keyring` (namespace: `fluence`)

HMAC keyring of the crd-operator Secret module. It must exist **before** a crd-operator
chart that supports `controller.secret` reaches the cluster: without it neither the
controller nor crd-api starts.

Each data key name is a key id (lowercase letters, digits and `-`, up to 32 characters),
its value is the key: at least 32 random bytes. Every cluster has its own key; never
commit it or show it. The command below does not print it:

```bash
keyfile=$(mktemp)
head -c 32 /dev/urandom > "$keyfile"
kubectl create secret generic crd-operator-keyring \
  --namespace fluence \
  --from-file=k1="$keyfile"
rm -f "$keyfile"
```

Back the Secret up: once the key is lost, the digests already stored can no longer be
checked. The keyring is read only at start, so a change to it takes effect at the next
restart of the controller and crd-api.

To rotate the key, add the new one under an id that sorts after the old one byte by byte:
`k2` after `k1`, but not a date (digits sort before letters) and not `k10` after `k9`
(`k10` sorts before `k2`). Restart the controller first, then crd-api. Remove the old id
only after every Secret has been written again under the new one; a Secret still on the
removed id is reported `UnknownDigestKey`.

## CVE dashboard

The `CVE scan` workflow (daily and on demand) renders the `mainnet` and `testnet`
clusters with flate, scans every image with trivy for fixable HIGH/CRITICAL CVEs
and keeps the open issue **CVE Dashboard 🛡️** (label `security`) up to date. New
findings are announced in a comment that mentions `@fluencelabs/DevOps`.

crd-operator's chart and images live in `containers.cloudless.dev`; set the repository
secrets `CLOUDLESS_REGISTRY_USERNAME` / `CLOUDLESS_REGISTRY_PASSWORD` to scan them too,
otherwise the dashboard lists them as left out.
