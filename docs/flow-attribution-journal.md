# Flow attribution journal — tracing an abuse complaint to a VM

Abuse complaints arrive days or weeks later and name only the cluster's hub NAT address, a
destination and a time. The journal answers "which VM was that" (graph `@cloudless/fluence`,
node #7343; the procedure — node #7347).

## What it holds

The `vlsingle-flowlog` VictoriaLogs store in `observability`, kept 8 weeks (or less, if the disk
ceiling evicts first — `flux/apps/observability/victoria-metrics/stack/flowlog/vlsingle.yml`):

- **Flow records** — new outbound TCP connections opened from a pod's veth (tenant VMs included),
  as goflow2 `syn` records shipped by Alloy (`alloy-logs`, branch `flow_journal`), unmasked.
  Outbound only: SYNs arriving at a VM are dropped before storage. NAT traffic only: a
  connection whose source is in the cluster's own public-IP pools (`FLOWLOG_PUBLIC_SRC_REGEX`,
  "Public-IP pools" below) left through a VM's public IP, which sits on the VM's own interface; a complaint
  against that IP names its holder directly (`crd.user_public_ips`), so these are dropped before
  storage and do not spend the VM's cap. Everything else is kept — a private source, or whatever
  range the tenant chose for its subnet, public-looking ones included. VictoriaLogs parses the
  JSON record into fields on ingestion, so they are queried directly: `node` (from Kubernetes),
  `interface_name`, `src_addr` (the VM's address in its subnet), `dst_addr`, `dst_port`,
  `time_flow_start_ns`.
- **Mapping snapshots** — every 5 minutes, one line per tenant veth (`kind:vm_iface_snapshot`):
  `node`, `interfaceName`, `pod_name`, `pod_namespace`, `vm_id`, `workspace_id`
  (CronJob `flowlog-vm-iface-snapshot`).
- **Fan-out records** — from the same CronJob, one line per VM that scanned in the last 5 minutes
  (`kind:vm_fanout`): `signal` (`peers` — more than 50 distinct /24 networks in a minute; `ports`
  — more than 50 ports on one /24), `value`, `window`, `node`, `pod_name`, `pod_namespace`,
  `vm_id`, `workspace_id`. They are derived from the main log store, where the PII mask zeroes the
  last IPv4 octet, so a destination there is a /24 network, not a host.

Flow records are capped at 100/s per veth (burst 1000) before they are stored, so one scanning
VM cannot fill the disk ceiling and evict everyone's history. A VM opening connections faster
than that keeps only a part of them: a complaint from one of its many destinations — a scan
victim, typically — may find no record of its own; the fan-out records then name the VM, as
long as the scan spans more than 50 /24 networks (or 50 ports on one).

The store holds full addresses, an exception to the PII mask (node #2859), so it is not in
Grafana, VMAuth or VMAlert. NetworkPolicy `vlsingle-flowlog` narrows who reaches its port: Alloy
logs pods and the snapshot CronJob write, vmagent `stack` scrapes metrics (and, on the same port,
could query). It does not make the store port-forward-only: Kube-OVN always lets node traffic
(the node IP and its join IP) through, so any hostNetwork pod on the node running the store
reaches it too. `kubectl port-forward` enters through the kubelet and is not subject to the
policy — that is the readers' path.

A second, short-lived unmasked path: anyone with `pods/log` (the spectrum-users `view` role
included) can read the same raw records with `kubectl logs -n kube-system ds/goflow2 -c syn`,
until the node rotates the container log.

Alerts (`flux/apps/observability/victoria-metrics/stack/alerting/flowlog.yml`):
`FlowJournalNearDiskCeiling` at 85% of the ceiling; `FlowJournalNotIngesting` when no flow record
arrives for 30 minutes while goflow2 receives SYNs; `FlowJournalNotScraped` when the store's
metrics are missing.

The store and its CronJob are applied by `vm-stack`, which has `prune: false`: removing them from
git leaves the VLSingle `flowlog`, its PVC, the CronJob and the NetworkPolicy on the cluster —
delete them by hand.

## Public-IP pools

`FLOWLOG_PUBLIC_SRC_REGEX` in ConfigMap `spectrum-manual-vars` names the cluster's public-IP pools
— the `cidrBlock` of each subnet in `PUBLIC_SUBNET_LIST` — as one regex matched against the
whole source address. Write a dot as `[.]`, list a pool smaller than a /24 by its last octets,
separate pools with a vertical bar. For `149.5.178.0/24`:

```
149[.]5[.]178[.][0-9]+
```

For `81.15.150.0/25` and `149.5.178.0/24` together:

```
81[.]15[.]150[.]([0-9]|[1-9][0-9]|1[01][0-9]|12[0-7])|149[.]5[.]178[.][0-9]+
```

No backslash, `"`, `$` or `{{`; a regex that matches an empty string drops the records without
`src_addr` too, and `.*` drops every record. Unset, it defaults to `none`, which matches no address.

The value is substituted straight into the whole alloy-logs config, not only the journal's
branch: a backslash makes the config fail to load (a reload is refused, a restarted pod does not
start), a broken regex (an unclosed `(` or `[`) panics Alloy. Either stops every branch on every
node — masked pod logs to the main store included. Check a value
before setting it (`yq` and `alloy` from `nix shell nixpkgs#yq-go nixpkgs#grafana-alloy`, Alloy at
the cluster's version; from the repo root):

```sh
kubectl kustomize flux/apps/observability/alloy/app \
  | LOG_HASH_SALT=x FLOWLOG_PUBLIC_SRC_REGEX='<value>' flux envsubst --strict \
  | yq 'select(.kind == "Alloy" and .metadata.name == "alloy-logs") | .spec.alloy.configMap.content' \
  > /tmp/alloy-logs.alloy
HOSTNAME=x LOG_HASH_SALT=x alloy validate /tmp/alloy-logs.alloy
# validate does not compile the regex; building the journal's branch does:
{ awk '/^loki.process "flow_journal"/,/^}/' /tmp/alloy-logs.alloy \
    | sed 's/loki.write.flowlog.receiver/loki.echo.check.receiver/'
  echo 'loki.echo "check" {}'; } > /tmp/flow-journal.alloy
timeout 5 alloy run --storage.path=/tmp/alloy-check /tmp/flow-journal.alloy; echo "exit $?"
```

`validate` must pass and the run must end with `exit 124` (still running when the timeout stopped
it); a panic or another code means the value is broken. After setting it, the alloy Kustomization
applies it at its next reconcile and the config reloads in place, without a new pod: watch
`kubectl -n observability get pods -l app.kubernetes.io/instance=alloy-logs` — every pod `2/2`
Ready with an unchanged restart count.

## Lookup

1. Open the store:

   ```sh
   kubectl -n observability port-forward svc/vlsingle-flowlog 9428:9428
   ```

   Queries below go to `http://127.0.0.1:9428/select/logsql/query` (`curl --data-urlencode
   'query=…'`) or the web UI at `http://127.0.0.1:9428/select/vmui`.

2. Find the connection — the destination from the complaint, a window around its time (UTC; widen
   it by a minute: a record is written up to 30s after the SYN):

   ```
   _time:[2026-12-01T10:00:00Z, 2026-12-01T10:20:00Z] container:syn
     dst_addr:="203.0.113.7" dst_port:=25
     | fields _time, node, interface_name, src_addr, dst_addr, dst_port
   ```

   The result names `node` and `interface_name`. No record — go to step 5.

3. Find the VM — the nearest snapshot at or before that time, on that node and veth:

   ```
   _time:[2026-12-01T09:55:00Z, 2026-12-01T10:05:00Z] kind:=vm_iface_snapshot
     node:="<node>" interfaceName:="<interface_name>"
     | sort by (_time desc) | limit 1
   ```

   It gives `vm_id`, `workspace_id` and `pod_namespace` (`workspace-…`). Check that the first
   snapshot after the connection names the same VM.

4. The owner — the Workspace resource of that workspace (namespace `pod_namespace`) names the
   user.

5. No record for the destination — the VM may have been scanning faster than the cap kept. Look for
   VMs fanning out in the same window, widened by a few minutes (a line covers the 5 minutes
   before its time):

   ```
   _time:[2026-12-01T09:55:00Z, 2026-12-01T10:30:00Z] kind:=vm_fanout
     | stats by (vm_id, workspace_id, pod_namespace, signal) max(value) as value
   ```

   This names the VMs that were scanning more than 50 distinct /24 networks (or 50 ports on one
   /24) at that time — not proof that one of them opened the connection in the complaint.
   The counts include a VM's traffic through its own public IP, which never left through the
   NAT address: before blaming a VM, check whether it holds a public IP (its PublicIp resource,
   `crd.user_public_ips`) — if that is its only way out, it is not the complaint's source.
   Continue with step 4 for each.

## Limits

- TCP only: the probe takes TCP SYNs; UDP traffic (reflection, amplification) is not journaled.
- IPv4 only: the probe filter is `0.0.0.0/0`.
- Outbound only: connections made to a VM are not journaled.
- NAT only: connections from the cluster's public-IP pools are not journaled. A tenant subnet
  whose range overlaps a pool loses its NAT records from the overlapping addresses too — the
  source address cannot tell the two apart. With `FLOWLOG_PUBLIC_SRC_REGEX` unset, public-IP
  traffic is journaled and spends the VM's cap.
- Per veth, connections above 100/s (after a burst of 1000) are not journaled; a scan shows up as
  a fan-out record instead — if it spans more than 50 /24 networks.
- A scan confined to one /24 (common in reports against hosting networks) produces no `vm_fanout`
  line unless it also probes more than 50 ports on it, so step 5 cannot name the VM; only the
  per-veth-capped connection records remain.
- A VM that lived less than 5 minutes may fall between snapshots and stay unmapped.
- One replica (`lvm-thin-r1`): losing the node that holds the volume loses the journal.
