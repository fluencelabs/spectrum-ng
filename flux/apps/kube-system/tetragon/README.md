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
hook and binary with the raw `kernel-module-load` events. Only two kinds of
`security_kernel_module_request` should drop out (graph `@cloudless/fluence`,
node #2722):

- Host init's kube-ovn veth requests (PID 1, `/usr/bin/init`).
- MPTCP requests from the `observability/grafana-deployment` Deployment with
  `net-pf-2-proto-262` or `net-pf-2-proto-262-type-1` as the sole argument.
  The container and binary must match: `grafana` with `/usr/share/grafana/bin/grafana`
  or `netbird` with `/usr/local/bin/netbird`.

Check that incomplete pod attribution does not suppress MPTCP requests and that
`security_kernel_read_file` and `security_kernel_load_data` still count.
After rollout check the rule's health and alert state in `vmalert-stack-logs`.
