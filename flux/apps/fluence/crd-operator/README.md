# Lightmare CRD operator

`ks.yml` selects `app/overlays/${NETWORK}`. Each overlay patches the shared
HelmRelease in `app/base`. Render the application directly, for example:

```sh
kubectl kustomize flux/apps/fluence/crd-operator/app/overlays/mainnet
```

## Private subnet MTU

Mainnet sets `LTM_CRD_CTRL__PRIVATE_NETWORK__MTU` to `"8900"` for new and
existing managed private subnets. Verify that every node's overlay MTU is
9000 before the first Flux bootstrap on a new mainnet cluster or before
switching the release tag on an existing one (graph `@cloudless/fluence`, node #7711).

Running VMs keep their current MTU. `RestartRequired` with reason
`NetworkMtuChanged` signals that the client needs to stop and start the VM
to recreate its launcher. Until then, large UDP packets from a new interface
to an old one can be lost (node #5033).

To roll back, set `"1400"` explicitly and verify the managed KubeOVN
subnets' `spec.mtu` before removing the setting. Reverting the tag alone
does not reset existing subnets. The same launcher recreation rule applies.
