# Adding a new cluster

How to bring up a new spectrum-ng cluster end-to-end: the Flux bootstrap, the
out-of-band config (ConfigMaps + Secrets that are **not** in git), and the per-network
git overlays.

> spectrum-ng is **Flux-only**. The cluster, Talos config and apiserver are provisioned
> by **beam**, not by this repo. This repo only carries the GitOps workload manifests.
>
> A spectrum cluster is created by a **beam-agent** — one per provider, deployed on the
> infra cluster (e.g. `beam-cloudless` on infra-stage). The agent is configured (see its
> `beam-agent-config` ConfigMap) with:
> - `BEAM__K8S__DEFAULT__SPECTRUM__NETWORK=<env>` — beam injects this as `spectrum-vars.NETWORK`;
> - `BEAM__BOOTSTRAP__EXTRA_MANIFEST=…/spectrum-ng/…/bootstrap/bootstrap.yml` — beam applies
>   this repo's flux bootstrap automatically (so step 3 below is normally done *by* beam);
> - `BEAM__VAULT__MOUNT=beam` — the cluster's kubeconfig/talosconfig live in Vault, and the
>   apiserver is reached over beam's WireGuard tunnel (not a public endpoint). To inspect a
>   running spectrum cluster you go in via beam/Vault, not a downloaded kubeconfig.

There are two flavours of "add a cluster":

- **(A) New cluster of an existing network** (e.g. a second `testnet`) — the git overlays
  already exist; you only provision the cluster and seed its per-cluster vars/secrets.
  `CLUSTER_ID` is what makes it unique.
- **(B) A brand-new network** (e.g. `foonet`) — additionally create the git overlays
  (see [§5](#5-new-network-extra-git-changes)).

**Mainnet:** Verify an overlay MTU of 9000 on every node before beam
bootstraps Flux. The mainnet crd-operator overlay sets private subnet MTU
to 8900 (graph `@cloudless/fluence`, node #7711).

All per-cluster configuration is injected out-of-band through **three substitution
sources** plus a handful of **standalone secrets**. None of these live in git.

---

## 1. Substitution sources (namespace `flux-system`)

Almost every Flux Kustomization sets `postBuild.substituteFrom` over these. `${VAR}`
tokens in the manifests are filled from them at apply time.

| Object | Kind | Created by | `optional` | Holds |
|---|---|---|---|---|
| `spectrum-vars` | ConfigMap | **beam** | `false` (always required) | `NETWORK` |
| `spectrum-manual-vars` | ConfigMap | **manual** | required for cert-manager / envoy / external-dns / piraeus; optional elsewhere | `CLUSTER_ID`, `PROVIDER`, `PUBLIC_SUBNET_LIST`, `ENVOY_PUBLIC_SUBNET`, `GRAFANA_OIDC_CLIENT_ID`, `STORAGE_SATELLITE_IPS`, `STORAGE_NAD`, `STORAGE_PREF_NIC`, `REGISTRY_PULL_SECRET` |
| `spectrum-manual-secrets` | Secret | **manual** | optional; required for alloy | `GRAFANA_OIDC_CLIENT_SECRET`, `CLOUDFLARE_TOKEN`, `LOG_HASH_SALT` |

> ⚠️ `optional: true` means the *source object* may be absent — **not** that the
> variables are optional. `CLUSTER_ID` etc. are still required for manifests to render
> correctly; leaving them unset bakes literal `${CLUSTER_ID}` into hostnames and breaks
> things silently.

### Variable → source → consumer

| Variable | Source | Consumed by | Notes |
|---|---|---|---|
| `NETWORK` | `spectrum-vars` (beam) | everything; also selects every `overlays/${NETWORK}` path | the master switch |
| `CLUSTER_ID` | `spectrum-manual-vars` | grafana `root_url`, NetworkRouter name and DNS zone, crd-api host | unique per cluster |
| `PROVIDER` | `spectrum-manual-vars` | external-dns `txtOwnerId`, crd-api host | required (external-dns ks requires manual-vars) |
| `PUBLIC_SUBNET_LIST` | `spectrum-manual-vars` | crd-operator controller public-network subnets | |
| `REGISTRY_PULL_SECRET` | `spectrum-manual-vars` | `secretRef` of `OCIRepository crd-operator`; `imagePullSecrets` of the LINSTOR satellite pod | name of the hand-applied `.dockerconfigjson` secret for `containers.cloudless.dev`, present in both `fluence` and `storage`. No default: an unset value fails the crd-operator and linstor-cluster builds (StrictPostBuildSubstitutions) instead of rendering an empty name |
| `ENVOY_PUBLIC_SUBNET` | `spectrum-manual-vars` | envoy proxy | required (envoy ks requires manual-vars) |
| `CLOUDFLARE_TOKEN` | `spectrum-manual-secrets` | baked into Secrets `cloudflare-certmanager-token` / `cloudflare-external-dns-token` (key `token`) | sensitive. `cluster-issuers` and `external-dns-cloudflare` list the Secret **after** the ConfigMaps, so it overrides a leftover plaintext copy while a cluster is being migrated |
| `GRAFANA_OIDC_CLIENT_ID` | `spectrum-manual-vars` | grafana `auth.generic_oauth.client_id` | non-secret |
| `GRAFANA_OIDC_CLIENT_SECRET` | `spectrum-manual-secrets` | baked into Secret `grafana-oidc` (key `client_secret`) | sensitive |
| `LOG_HASH_SALT` | `spectrum-manual-secrets` | baked into Secret `alloy-log-hash-salt` (key `salt`) → env of alloy-logs, salts the `email:<hash>` written instead of addresses | sensitive. Seed once with `openssl rand -hex 16` and never change it: a new salt stops hashes matching older logs. A missing key renders an empty salt without any error |
| `STORAGE_PREF_NIC` | `spectrum-manual-vars` | `PrefNic` on the LINSTOR satellite; `NIC_NAME` of nic-sync | name of the LINSTOR `NetInterface` DRBD replicates over, e.g. `storage`; nic-sync registers it, see §3 |
| `STORAGE_IFACE` | `spectrum-manual-vars` | `IFACE` of nic-sync | name of the Talos `VLANConfig` carrying replication, e.g. `storage`; see §3 |
| `OVN_TUNNEL_IFACE` | `spectrum-manual-vars` | kube-ovn `agent.interface` → `--iface` | the interface Geneve leaves on. Unset means the interface holding the node IP — the 1G management port on every Kabat node, so all east-west shares it. Setting it needs an address on that interface first (Talos, beam); see §6 |
| `OVS_OVN_CPU` | `spectrum-manual-vars` | kube-ovn `ovsOvn.resources` cpu request and limit | optional; an integer. Set **both** `OVS_OVN_CPU` and `OVS_OVN_MEMORY` and `ovs-ovn` becomes Guaranteed, so the static CPU manager pins it to an exclusive cpuset and OVS stops recreating its per-cpu upcall handlers each time a dedicated-CPU VM changes the shared pool. Unset keeps today's Burstable `200m` request / `2` limit. Changing it restarts `ovs-ovn` |
| `OVS_OVN_MEMORY` | `spectrum-manual-vars` | kube-ovn `ovsOvn.resources` memory request and limit | optional, e.g. `3Gi`; set with `OVS_OVN_CPU` (one alone leaves the pod Burstable). Unset keeps today's `1Gi` request / `3Gi` limit. Changing it restarts `ovs-ovn` |
| `SERVICE_CIDR` | `spectrum-manual-vars` | kube-ovn `networking.services.cidr.v4` → `--service-cluster-ip-range` | must equal what the apiserver actually allocates from (`kubectl -n default get svc kubernetes`). Defaults to the chart's `10.96.0.0/12`, which is **not** what every cluster runs — stage serves `10.112.0.0/12`. Nothing detects the mismatch; see gotcha #5 |
| `KUBE_DNS_IP` | `spectrum-manual-vars` | second nameserver in the kube-oidc-proxy and grafana `dnsConfig` (first is the NetBird sidecar on `127.0.0.1`) | `kubectl -n kube-system get svc kube-dns -o jsonpath='{.spec.clusterIP}'`. required, no default: stage, testnet and mainnet poz-bey-c01 are `10.112.0.10`, mainnet fra-flix-01 is `10.208.0.10`. Unset renders an empty nameserver and the Deployments are rejected; a wrong value leaves both pods without cluster DNS |
| `NODE_PUBLIC_CIDRS` | `spectrum-manual-vars` | appended to crd-operator's `controller.workspaceEgress.denyCidrs` (the `crd-operator-workspace-egress` values ConfigMap) and to smokescreen's `deny_ranges` (`flux/apps/fluence/smokescreen`) | the cluster's public node addresses — every node ExternalIP and any public underlay the nodes hold addresses in — as CIDRs, each **preceded by a comma and a space**: `, 203.0.113.10/32, 203.0.113.11/32` (it is appended after the last entry of a YAML flow list). Read the ExternalIPs with `kubectl get nodes -o jsonpath='{range .items[*]}{.metadata.name}{": "}{.status.addresses[?(@.type=="ExternalIP")].address}{"\n"}{end}'`. Defaults to empty: the shared default (every private and special range) then stands alone and the nodes' public addresses stay reachable from workspace pods and through the proxy |
| `FLOWLOG_PUBLIC_SRC_REGEX` | `spectrum-manual-vars` | the `flow_journal` branch of alloy-logs (`flux/apps/observability/alloy/app/logs/alloy.yml`): a Loki label regex over `src_addr`, records it matches are not journaled | the cluster's public-IP pools — the `cidrBlock` of each subnet in `PUBLIC_SUBNET_LIST` — as one regex anchored to the whole address. Defaults to `none`, which no address matches: public-IP traffic is journaled too. Format, examples and the check before setting it — `docs/flow-attribution-journal.md`, "Public-IP pools": the value goes into the whole alloy-logs config, and a wrong one stops every branch of it |
| `POD_CIDR` | `spectrum-manual-vars` | the `pod-network` Pass of AdminNetworkPolicy `smokescreen-images-importer-egress` (`flux/apps/fluence/smokescreen/images-policy`) | the v4 `cidrBlock` of kube-ovn's `ovn-default` subnet, one CIDR: `kubectl get subnet ovn-default -o jsonpath='{.spec.cidrBlock}'` (on a dual-stack subnet, the v4 half). Defaults to kube-ovn's `10.16.0.0/16`, verified on stage only. A wrong value fails closed: the golden Image importers in `cloudless-images` lose DNS and the proxy, their imports fail, nothing opens. Never set it wider than the pod network: what it covers is handed to the NetworkPolicy, which cannot close the node's own addresses |

`NETID`, `NEWEST_AGE`, `RENEW_AFTER_DAYS` are **not** bootstrap variables — they are
shell variables inside Jobs (escaped `$${NETID}`) or hardcoded Job env, not Flux
substitutions.

---

## 2. Standalone secrets (created directly, not via substitution)

| Secret | Namespace | Key(s) | Consumer | Needed when |
|---|---|---|---|---|
| `spectrum-manual-secrets` | `flux-system` | `GRAFANA_OIDC_CLIENT_SECRET`, `LOG_HASH_SALT` | grafana OIDC, alloy-logs email hashes (via substitution) | observability present |
| `netbird-api-token` | `networking` | `NB_API_KEY` | netbird operator + rotate CronJob | `networking` group present (= every cluster with observability/Grafana mesh) |
| `alertmanager-config` | `observability` | `alertmanager.yaml` | VMAlertmanager | observability present |
| `fluence-mesh-intermediate` | `observability` | `ca.crt` + `tls.crt` + `tls.key` | cert-manager `fluence-intermediate` Issuer → issues `grafana-spectrum-tls`; Grafana also mounts its `ca.crt` | observability present (Grafana mesh TLS/OIDC) |
| `lightmare-ssh-creds` | `fluence` | `identity` + `known_hosts` | crd-operator chart `GitRepository lightmare` | **stage only** — testnet/mainnet pull the chart from OCI and need no SSH secret |
| `crd-operator-keyring` | `fluence` | one per key id, e.g. `k1`: at least 32 random bytes | crd-operator controller and crd-api (HMAC keyring of the Secret module) | **all clusters**, before a crd-operator chart that supports `controller.secret` arrives — without it neither the controller nor crd-api starts. Each cluster has its own key: back it up, never commit or show it. See `README.md` |
| `${REGISTRY_PULL_SECRET}` (`fluence-regcred` on stage and mainnet, `regcred` on testnet) | `fluence`, `storage` | `.dockerconfigjson` for `containers.cloudless.dev` (user `node-puller`) | crd-operator chart `OCIRepository crd-operator` (`secretRef`), the satellite pod (`nic-sync` sidecar), and the crd-operator workloads (patched onto their ServiceAccounts/Deployments by hand) | **all clusters** — cluster nodes carry no registry credentials, so every pull from `containers.cloudless.dev` needs this secret, under the same name in both namespaces. Without it the next chart bump silently never arrives (Flux keeps the old chart and reports nothing but a stale revision) and the satellite pod stays NotReady, which stops piraeus-operator from updating the node address. Applied by hand, not in Git; the name is whatever the cluster already had and is set in `REGISTRY_PULL_SECRET` |

> `netbird-api-token` is a hand-seeded admin PAT for the per-cluster NetBird service user
> `spectrum-<NETWORK>` (e.g. `spectrum-testnet`). The service user, plus the shared
> `dev` access group, must already exist on the central management at
> `netbird.infrahub.cloudless.dev`. `netbird-gate` health-gates the whole NetBird stack
> on this secret, so the cluster reconciles normally until it is seeded.
>
> `fluence-mesh-intermediate` is this cluster's intermediate CA (cert+key), signed by the
> single Fluence Mesh Root on infrahub and name-constrained to
> `<CLUSTER_ID>.<NETWORK>.spectrum`. Hand-delivered (copy-flow); the root key never leaves
> infrahub.

### Auto-managed (no manual step — listed for awareness)

| Secret | How it's created |
|---|---|
| `cloudflare-certmanager-token`, `cloudflare-external-dns-token` | rendered from `${CLOUDFLARE_TOKEN}` |
| `grafana-oidc` | rendered from `${GRAFANA_OIDC_CLIENT_SECRET}` |
| `grafana-admin-credentials` | random, seeded by the `grafana-admin-bootstrap` Job (no Vault/ESO) |
| `grafana-spectrum-tls`, `cloudless-dev-tls`, `cloudless-dev-key` | issued by cert-manager |

---

## 3. Node prerequisites (beam)

- Storage nodes must carry the label `beam/linstor_ready=true` — the piraeus
  `LinstorCluster` satellite `nodeSelector` targets it.

### Dedicated storage network (per node, Talos)

DRBD replication leaves the node on a VLAN interface that **Talos creates at boot** — a
`VLANConfig` document named `storage` in the node's config patch (beam, patch weight 500),
with an address from the cluster's storage CIDR. The LINSTOR satellite runs in
`hostNetwork`, and the `nic-sync` sidecar reads the address of `STORAGE_IFACE` on the
node and registers it as the LINSTOR `NetInterface` named `STORAGE_PREF_NIC`; `PrefNic`
on the satellite points replication at it. Storage therefore keeps working while kube-ovn
or OVS is down, and there is no hand-made `NetInterface`, NAD or storage `Subnet`.

The satellite wiring (`satellite.yml`, `nic-sync.yml`) lives in the shared
`cluster/base` and is the same on every cluster; overlays add only what genuinely
differs (stage: TLS). A cluster whose nodes have no `storage` VLAN interface must not run
this release: nic-sync finds no address and DRBD falls back to the pod network.

Both values come from `spectrum-manual-vars` and have no default on purpose — an empty
`PrefNic` is accepted by the CRD and breaks replication silently:

| Variable | Typical value |
|---|---|
| `STORAGE_IFACE` | `storage` — the `VLANConfig` name, the same on every node |
| `STORAGE_PREF_NIC` | `storage` — the LINSTOR `NetInterface` name |

The node side — addresses, CIDR outside the service and pod CIDRs, MTU, duplicate-address
check, the order of switching — is the host-network migration method in the graph
(`@cloudless/fluence`, node #2387). Verify on a node:

```bash
linstor node interface list <node>     # default-ipv4 AND storage with the VLAN address
linstor node list-properties <node>    # PrefNic = storage
```

The satellite's control connection to the controller stays on `default-ipv4`; only
replication moves.

### Which interface and VLAN carries what

A Kabat node has three traffic classes, and only two of them ride a VLAN today:

| Traffic | How it leaves the node | Owner of the objects |
|---|---|---|
| Public (Kabat ASN) | tagged, through the underlay `ProviderNetwork` bridge | beam (`ProviderNetwork` + `Vlan` + the public `Subnet`, labelled `fluence/created-by=beam`) |
| Storage / DRBD replication | tagged, on the Talos VLAN interface `storage` (beside OVS, not in it) | Talos `VLANConfig` in the node patch (beam); this repo keeps the satellite wiring, see above |
| Pod east-west (Geneve) | **untagged, on whichever interface holds the node IP** | kube-ovn default, until `OVN_TUNNEL_IFACE` is set |

The third row is the one to check on a new cluster. kube-ovn picks the tunnel endpoint
from the node IP, which on the Kabat nodes is the 1G management port — so pod-to-pod
traffic shares a 1G link with the control plane while the 10G ports carry only public
and storage. Nothing warns about it; the cluster is simply slower than its cabling.

Moving it is not a GitOps-only change. `OVN_TUNNEL_IFACE` names an interface that must
already hold an address, which is a Talos machine-config fact owned by beam. When
kube-ovn has taken that port into a provider bridge it migrates the address onto the
bridge, so the value to set is then `br-underlay`, not the physical port.

Whether the underlay carries one VLAN or several is a data question, not a code one: a
`ProviderNetwork` holds a list of VLANs, so a second `Vlan` with the same `provider:`
plus a `Subnet` referencing it is all that separates, say, public traffic from other
underlay subnets on the same trunk. Testnet already runs two (public and storage) off a
single `ProviderNetwork`. The site has to trunk the VLAN to that port first.

Per-node interface names differ, and beam handles that with
`ProviderNetwork.spec.customInterfaces` — testnet's underlay is `enp36s0f0` by default
with `enp65s0f0` overridden for `kabat-02`. A new node with different NICs needs that
list extended, or its bridge never initializes.

Verify on a running cluster:

```bash
kubectl get provider-networks -o wide      # DEFAULTINTERFACE + READY
kubectl get vlans                          # ID → provider
kubectl get subnets.kubeovn.io -o wide     # which subnet rides which VLAN
kubectl get node <node> -o jsonpath='{.metadata.annotations}' | tr ',' '\n' \
  | grep provider-network                  # per-node interface actually taken
```

The last one is the honest check: `ProviderNetwork.status.ready` keeps its last good
value, so a bridge that was torn down still reads `ready: true` while the node
annotations are gone.

---

## 4. Bootstrap sequence

1. **beam** provisions the Talos cluster, creates `spectrum-vars` (`NETWORK=<env>`, from
   the agent's `BEAM__K8S__DEFAULT__SPECTRUM__NETWORK`) in `flux-system`, and labels
   storage nodes (`beam/linstor_ready=true`). For an existing network this just means
   pointing/adding a beam-agent for the new provider.

2. **Seed the manual config** (substitution sources + standalone secrets):

   ```bash
   # Substitution ConfigMap
   kubectl -n flux-system create configmap spectrum-manual-vars \
     --from-literal=CLUSTER_ID=<id> \
     --from-literal=PROVIDER=<provider> \
     --from-literal=PUBLIC_SUBNET_LIST=<list> \
     --from-literal=ENVOY_PUBLIC_SUBNET=<cidr> \
     --from-literal=GRAFANA_OIDC_CLIENT_ID=<oidc_client_id>

   # Substitution Secret (anything sensitive)
   kubectl -n flux-system create secret generic spectrum-manual-secrets \
     --from-literal=GRAFANA_OIDC_CLIENT_SECRET=<oidc_client_secret> \
     --from-literal=CLOUDFLARE_TOKEN=<cf_token> \
     --from-literal=LOG_HASH_SALT=$(openssl rand -hex 16)

   # Standalone secrets
   kubectl create namespace networking
   kubectl -n networking create secret generic netbird-api-token \
     --from-literal=NB_API_KEY=<spectrum-NETWORK_admin_PAT>

   kubectl create namespace observability
   kubectl -n observability create secret generic alertmanager-config \
     --from-file=alertmanager.yaml=<path>
   kubectl -n observability create secret generic fluence-mesh-intermediate \
     --from-file=ca.crt=<root-or-chain.crt> \
     --from-file=tls.crt=<intermediate.crt> --from-file=tls.key=<intermediate.key>

   kubectl create namespace fluence
   keyfile=$(mktemp)
   head -c 32 /dev/urandom > "$keyfile"
   kubectl -n fluence create secret generic crd-operator-keyring \
     --from-file=k1="$keyfile"
   rm -f "$keyfile"

   # stage only (testnet/mainnet use the OCI chart, no SSH secret):
   # kubectl -n fluence create secret generic lightmare-ssh-creds \
   #   --from-file=identity=<ssh_key> --from-file=known_hosts=<known_hosts>
   ```

3. **Bootstrap Flux** (flux-operator + FluxInstance + spectrum source, pointing at
   `./clusters/bootstrap`). Normally **beam does this for you** — its
   `BEAM__BOOTSTRAP__EXTRA_MANIFEST` points at this repo's `bootstrap/bootstrap.yml`. To
   do it by hand (e.g. a non-beam cluster):

   ```bash
   kubectl apply --server-side -k bootstrap/bootstrap
   # (or the pre-rendered bundle beam uses: kubectl apply -f bootstrap/bootstrap.yml)
   ```

   This brings up Flux and the minimal `clusters/bootstrap` set (`kube-system` +
   `flux-system`).

4. **Select the environment.** `flux-spectrum` renders the env overlay by `${NETWORK}` and
   repoints the root Kustomization from `./clusters/bootstrap` to `./clusters/<env>`.

5. **Pin the version.** The `spectrum` GitRepository is owned by the cluster, not by git:
   no manifest in this repo sets its ref, so Flux never resets it. Bootstrap leaves it on
   the latest release; set the ref the cluster should run:

   ```bash
   # testnet / mainnet: a release tag
   kubectl -n flux-system patch gitrepository spectrum --type merge \
     -p '{"spec":{"ref":{"tag":"v0.3.13"}}}'
   # stage / dev: follow main
   kubectl -n flux-system patch gitrepository spectrum --type json \
     -p '[{"op":"replace","path":"/spec/ref","value":{"branch":"main"}}]'
   ```

   Rolling a cluster to another version is the same patch.

6. **Watch it converge:**

   ```bash
   flux get kustomizations -A
   flux get helmreleases -A
   ```

---

## 5. New network: extra git changes

Because the per-app `ks.yml` files select their overlay by `path: .../overlays/${NETWORK}`,
a brand-new `NETWORK` needs an overlay directory in **every** such place or its
Kustomization fails to reconcile. For a new network `foonet`, add:

| Path | What |
|---|---|
| `clusters/foonet/kustomization.yml` | app-group list (copy from `testnet`; add `networking` if it runs Grafana) |
| `flux/apps/flux-system/flux-instance/app/spectrum/overlays/foonet/` | `kustomization.yml` + `spectrum.yml` (`path: ./clusters/foonet`) |
| `flux/apps/fluence/crd-operator/app/overlays/foonet/` | chart source — OCI (like testnet/mainnet) or git (like stage) |
| `flux/apps/storage/piraeus-operator/cluster/overlays/foonet/` | `kustomization.yml`; add `satellite.yml` only if the cluster has a hand-built storage VLAN |

> Any cluster that includes `flux/apps/observability` **must** also include
> `flux/apps/networking` — Grafana joins the mesh (creates `SetupKey`/`SidecarProfile`,
> labels its pod for sidecar injection, and serves on `grafana-service.observability.<id>.<net>.spectrum`
> over mesh-only `authentik.networking.infrahub.fluence`). Without the NetBird operator those CRs reference
> missing CRDs and OIDC login breaks.
>
> Mesh names come from `flux/apps/networking/netbird-network` (NetworkRouter + NetworkResources).
> Before the cluster's first sync, infra must have created its NetBird DNS zone
> `<CLUSTER_ID>.<NETWORK>.spectrum` and, for a new network, the network's group and access policy
> (crossplane, graph `@cloudless/fluence` #2376); until then the NetworkRouter stays not ready.

---

## 6. Gotchas

1. **`netbird-api-token` key is `NB_API_KEY`** (not `token`). The operator and the rotate CronJob
   both read `NB_API_KEY`.
2. **`CLOUDFLARE_TOKEN` moved out of the ConfigMap.** It used to sit in
   `spectrum-manual-vars` in plaintext, because `cluster-issuers` and
   `external-dns-cloudflare` had no Secret substitution source; they do now, and the
   token belongs in `spectrum-manual-secrets`. On a cluster still carrying the old copy,
   the Secret wins (it is listed last), so seed it first and drop the ConfigMap key
   afterwards. Either way the value is baked into Opaque Secrets at apply time.
3. **Don't force-remove NetBird CR finalizers** on teardown — the operator owns
   control-plane cleanup.
4. **`grafana-admin-credentials`** only adopts its seeded password on a *fresh* Grafana DB.
   If the PVC already has an admin user, delete the grafana PVC + pod once so first-init
   picks it up.
5. **kube-ovn's idea of the service range is a chart default, not the cluster's.**
   `--service-cluster-ip-range` comes from this repo (`SERVICE_CIDR`, defaulting to
   `10.96.0.0/12`); the range the apiserver actually allocates from comes from Talos
   (`cluster.network.serviceSubnets`) and is set by whoever provisions the cluster. On
   stage they disagreed — services live in `10.112.0.0/12` while kube-ovn was told
   `10.96.0.0/12` — and nothing surfaced it, because OVN load balancers serve ClusterIPs
   from the logical switch regardless. The range still governs what the CNI treats as
   service traffic for SNAT and routing, so check it on every new cluster:
   `kubectl -n default get svc kubernetes` names the range in one number.

---

## 7. Verified against spectrum-stage (2026-06-06)

The above was confirmed on the live `spectrum-stage` child cluster (reached via
`kubectl -n beam-cloudless exec <beam-agent pod> -- kubectl --kubeconfig /root/kubeconfig …`
on infra-stage):

| Object | Keys found on stage |
|---|---|
| `spectrum-vars` (CM) | `NETWORK` **only** — beam injects nothing else |
| `spectrum-manual-vars` (CM) | `CLUSTER_ID`, `PROVIDER`, `PUBLIC_SUBNET_LIST`, `ENVOY_PUBLIC_SUBNET`, `GRAFANA_OIDC_CLIENT_ID`, and since 2026-07-28 `STORAGE_CIDR`, `STORAGE_VLAN`, `STORAGE_SATELLITE_IPS`, `STORAGE_MTU`. `STORAGE_NAD` and `STORAGE_PREF_NIC` were **absent** at that observation — see the prerequisite note below |
| `spectrum-manual-secrets` (Secret) | `GRAFANA_OIDC_CLIENT_SECRET`, `CLOUDFLARE_TOKEN` |
| `netbird-api-token` (Secret, networking) | `NB_API_KEY` |
| `alertmanager-config` (Secret, observability) | `alertmanager.yaml` |
| `fluence-mesh-intermediate` (Secret, observability) | `ca.crt`, `tls.crt`, `tls.key` |
| `lightmare-ssh-creds` (Secret, fluence) | `identity`, `known_hosts` |

Stage's `spectrum-manual-vars` still carries the `STORAGE_*` trio from when this repo
rendered the `linstor` `Subnet`. `spectrum-vars` holds `NETWORK` only.

### Re-verified on spectrum-stage (`kabat-05`, 2026-08-18)

| Observed | Value |
|---|---|
| `spectrum-vars` keys | `NETWORK`, `STORAGE_VLAN` — beam still writes `STORAGE_VLAN`, read by nothing here |
| `spectrum-manual-vars` storage keys | `STORAGE_CIDR`, `STORAGE_MTU`, `STORAGE_SATELLITE_IPS`, `STORAGE_VLAN` |
| **`STORAGE_NAD`, `STORAGE_PREF_NIC`** | **absent** |
| Live `LinstorSatelliteConfiguration/talos-override` | `networks: storage/linstor`, `PrefNic: storage`, `ip_pool: 10.118.147.51` |
| Hand-applied objects present | NAD `storage/linstor`; `ProviderNetwork/storage` on `enp16s0f1`; `Vlan/504` provider `storage` |

> ⚠️ **Hard prerequisite before `satellite.yml` may consume variables.** It reads three
> keys — `STORAGE_NAD`, `STORAGE_SATELLITE_IPS`, `STORAGE_PREF_NIC`. Only the middle one
> exists on stage today. The other two must be added to `spectrum-manual-vars` on **every**
> cluster running a satellite *before* this repo is reconciled, matching the hand-applied
> objects — on stage `STORAGE_NAD=storage/linstor` and `STORAGE_PREF_NIC=storage`.
>
> `piraeus-operator/ks.yml` marks `spectrum-manual-vars` `optional: false`, so a cluster
> with no such ConfigMap fails the build loudly. That does **not** cover a ConfigMap that
> exists but lacks a key: flux substitutes an empty string and succeeds, and an empty
> `PrefNic` or NAD reference is accepted by the CRD — DRBD then replicates over the pod
> network via Geneve and the management NIC, with nothing failing. Check the keys with the
> commands below before merging a change that consumes them.

To re-verify on any cluster (keys only, no secret values leave the cluster):

```bash
kubectl -n flux-system get cm spectrum-vars        -o go-template='{{range $k,$v := .data}}{{$k}}{{"\n"}}{{end}}'
kubectl -n flux-system get cm spectrum-manual-vars -o go-template='{{range $k,$v := .data}}{{$k}}{{"\n"}}{{end}}'
kubectl -n flux-system get secret spectrum-manual-secrets -o go-template='{{range $k,$v := .data}}{{$k}}{{"\n"}}{{end}}'
```
