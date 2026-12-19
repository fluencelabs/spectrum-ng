# Tetragon

`ks.yml` installs the Helm release from `app/` before applying the tracing
policies, canary and alert rules from `policies/`. Both use per-network
overlays. The dev overlays disable Tetragon.

Render the policy overlay directly to inspect the `tetragon-vm-escape` VMRule:

```sh
kubectl kustomize flux/apps/kube-system/tetragon/policies/overlays/testnet
```

Replay the rendered `KernelModuleLoaded` expression in the cluster's VictoriaLogs
over the same 15-minute window as the original rule. Compare counts by node,
hook and binary with the raw `kernel-module-load` events. Only four kinds of
`security_kernel_module_request` should drop out (graph `@cloudless/fluence`,
nodes #2722, #8081):

- Host init's kube-ovn veth requests (PID 1, `/usr/bin/init`).
- MPTCP requests from the `observability/grafana-deployment` Deployment with
  `net-pf-2-proto-262` or `net-pf-2-proto-262-type-1` as the sole argument.
  The container and binary must match: `grafana` with `/usr/share/grafana/bin/grafana`
  or `netbird` with `/usr/local/bin/netbird`.
- Host Talos `LVMScanController` probes: `/sbin/lvm` outside any pod (empty pod
  name and namespace), spawned by `/usr/bin/init` (PID 1) with exact read-only
  `vgs`/`lvs`/`pvs` report arguments, requesting `block-major-252(-[0-9]+)?`.
- `storage/lvm-exporter` DaemonSet probes: `/sbin/lvm` in container
  `lvm-exporter`, spawned by `/prometheus-lvm-exporter`, requesting
  `block-major-252(-[0-9]+)?`.

Major `252` is the dynamically assigned `device-mapper` block major on Talos
`6.18.65-talos` (verified on `poz-bey-c01` and `fra-flix-01`, graph
`@cloudless/fluence`, node #8081); re-check `/proc/devices` if a kernel upgrade
shifts it.

Check that incomplete pod attribution does not suppress MPTCP or `lvm-exporter`
requests, that non-`block-major-252` requests from `/sbin/lvm` still count, and
that `security_kernel_read_file` and `security_kernel_load_data` still count.
After rollout check the rule's health and alert state in `vmalert-stack-logs`.
