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

The store is reachable only by port-forward: it holds full addresses, an exception to the PII
mask (node #2859), so it is not in Grafana, VMAuth or VMAlert.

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
- A VM that lived less than 5 minutes may fall between snapshots and stay unmapped.
- One replica (`lvm-thin-r1`): losing the node that holds the volume loses the journal.
