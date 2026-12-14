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
hook and binary with the raw `kernel-module-load` events. Only host init's
kube-ovn veth requests should drop out (graph `@cloudless/fluence`, node #2722).
After rollout check the rule's health and alert state in `vmalert-stack-logs`.
