# Multus

Multus delegates the default pod network and NetworkAttachmentDefinition (NAD)
attachments to the configured CNI plugins.

## Layout

- `ks.yml`: Flux Kustomization for `app/`, targeting `kube-system`, with pruning disabled.
- `app/kustomization.yml`: upstream thick-plugin manifest and one image digest
  applied to both the daemon and the CNI binary installer.
- `app/talos.yml`: Talos network-namespace host path and daemon resource settings.

Deployment decision and acceptance conditions: (graph `@cloudless/fluence`, node #7557).
Default-network deletion defect: (graph `@cloudless/fluence`, node #7556).

## Validation

```sh
kubectl kustomize flux/apps/kube-system/multus/app
```

Check both `kube-multus` and `install-multus-binary` in the rendered DaemonSet
when updating the image. Keep the upstream manifest release and image release
aligned. Render every affected cluster before pushing.

After the stage rollout, correlate a default-network pod's ADD and DEL by
ContainerID in Multus and kube-ovn-cni logs. Confirm that DEL reaches kube-ovn,
the matching OVS port disappears without garbage collection, and the
`server_socket is required` error is absent for that lifecycle. Also check the
VM NAD attachment path. Runtime acceptance uses the live cluster as described
in the root `REALITY.md`.
