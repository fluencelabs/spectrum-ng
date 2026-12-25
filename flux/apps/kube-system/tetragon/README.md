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
hook and binary with the raw `kernel-module-load` events (graph
`@cloudless/fluence`, nodes #2722, #7599, #8401):

- `KernelModuleLoaded` fires on actual module load attempts
  (`security_kernel_read_file` and `security_kernel_load_data`) by any process,
  and on `security_kernel_module_request` only when the caller binary is
  `/usr/libexec/qemu-kvm`.
- Raw `security_kernel_module_request` events from all other processes (veth
  lookups, Go MPTCP probes, LVM device-mapper probes) remain in VictoriaLogs
  for post-incident correlation without paging.

Verify with a positive control on `vlsingle-stack` that both cases (module load
hooks and `qemu-kvm` autoload requests) match as intended, and after rollout
check the rule's health and alert state in `vmalert-stack-logs`.
