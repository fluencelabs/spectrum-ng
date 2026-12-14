# KubeVirt

- `ks.yml` defines the `kubevirt` and `kubevirt-observability` Flux Kustomizations.
- `app/` contains the shared KubeVirt custom resource.
- `observability/` contains the dashboard, service monitor, and alerting and recording rules.

Render the custom resource from the repository root with `kubectl kustomize flux/apps/kubevirt/kubevirt/app`.

The `Plugins` feature gate allows `GuestDefinition` hooks but does not install a `Plugin` (graph `@cloudless/fluence`, node #7715).
