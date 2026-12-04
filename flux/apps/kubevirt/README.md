# KubeVirt

- `kustomization.yml` includes the namespace and the KubeVirt/CDI Flux Kustomizations.
- `kubevirt-operator/app/kustomization.yml` pins the upstream operator manifest.
- `kubevirt/app/kubevirt.yml` configures the KubeVirt installation; its Flux
  Kustomization depends on `kubevirt-operator`.
- `kubevirt/observability/` contains the dashboard, rules and ServiceMonitor.
- `kubevirt-cdi-operator/` pins and patches the CDI operator manifest.
- `kubevirt-cdi/` configures CDI.

Render the operator and installation separately from the cluster overlays:

```sh
kubectl kustomize flux/apps/kubevirt/kubevirt-operator/app
kubectl kustomize flux/apps/kubevirt/kubevirt/app
kubectl kustomize clusters/stage
```

Upgrade integration: graph `@cloudless/fluence`, node #3204.
Network-change verification: node #5741. Cluster delivery: node #2389.
