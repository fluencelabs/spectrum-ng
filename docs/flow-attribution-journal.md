# Flow attribution journal — tracing an abuse complaint to a VM

Abuse complaints arrive days or weeks later and name only the cluster's hub NAT address, a
destination and a time. The journal answers "which VM was that" (graph `@cloudless/fluence`,
node #7343; the procedure — node #7347).

## What it holds

The `vlsingle-flowlog` VictoriaLogs store in `observability`, kept 8 weeks (or less, if the disk
ceiling evicts first — `flux/apps/observability/victoria-metrics/stack/flowlog/vlsingle.yml`):

- **Flow records** — every new outbound TCP connection of a tenant VM, as seen on its veth:
  goflow2 `syn` records shipped by Alloy (`alloy-logs`, branch `flow_journal`), unmasked. Fields:
  `node` (from Kubernetes), and in the JSON message `interface_name`, `src_addr` (the VM's private
  address), `dst_addr`, `dst_port`, `flow_direction` (`0` — out of the VM), `time_flow_start_ns`.
- **Mapping snapshots** — every 5 minutes, one line per tenant veth (`kind:vm_iface_snapshot`):
  `node`, `interfaceName`, `pod_name`, `pod_namespace`, `vm_id`, `workspace_id`
  (CronJob `flowlog-vm-iface-snapshot`).

Flow records are capped at 100/s per veth (burst 1000) before they are stored, so one scanning
VM cannot fill the disk ceiling and evict everyone's history. A complaint against a VM that was
scanning may therefore find only some of its connections — but the VM still has records to that
destination in the window, and that is all attribution needs.

The store holds full addresses, an exception to the PII mask (node #2859), so it is not in
Grafana, VMAuth or VMAlert. NetworkPolicy `vlsingle-flowlog` admits only its writers (Alloy logs
pods, the snapshot CronJob) and the metrics scraper (vmagent `stack`, which could also query it);
humans read through `kubectl port-forward`, which the policy does not cover.

A second, short-lived unmasked path: anyone with `pods/log` (the spectrum-users `view` role
included) can read the same raw records with `kubectl logs -n kube-system ds/goflow2 -c syn`,
until the node rotates the container log.

`FlowJournalNearDiskCeiling` fires at 85% of the ceiling; `FlowJournalNotScraped` when the
store's metrics are missing (`flux/apps/observability/victoria-metrics/stack/alerting/flowlog.yml`).

The store and its CronJob are applied by `vm-stack`, which has `prune: false`: removing them from
git leaves the VLSingle `flowlog`, its PVC, the CronJob and the NetworkPolicy on the cluster —
delete them by hand.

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
   _time:[2026-12-01T10:00:00Z, 2026-12-01T10:20:00Z] container:syn "203.0.113.7"
     | unpack_json fields (dst_addr, dst_port, src_addr, interface_name, flow_direction)
     | filter dst_addr:="203.0.113.7" dst_port:=25 flow_direction:=0
     | fields _time, node, interface_name, src_addr, dst_addr, dst_port
   ```

   The result names `node` and `interface_name`.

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

## Limits

- TCP only: the probe takes TCP SYNs; UDP traffic (reflection, amplification) is not journaled.
- IPv4 only: the probe filter is `0.0.0.0/0`.
- Per veth, connections above 100/s (after a burst of 1000) are not journaled.
- A VM that lived less than 5 minutes may fall between snapshots and stay unmapped.
- One replica (`lvm-thin-r1`): losing the node that holds the volume loses the journal.
