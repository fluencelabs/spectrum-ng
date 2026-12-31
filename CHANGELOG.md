# Changelog

## [0.3.76](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.75...v0.3.76) (2026-12-31)


### Features

* **kata:** raise the sandbox memory overhead to 768Mi on stage ([#646](https://github.com/fluencelabs/spectrum-ng/issues/646)) ([54a0611](https://github.com/fluencelabs/spectrum-ng/commit/54a0611aef11d30e0f9b4f9ceb8faf241b5e3185))

## [0.3.75](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.74...v0.3.75) (2026-12-31)


### Bug Fixes

* Update ghcr.io/controlplaneio-fluxcd/charts/flux-operator Docker tag to v0.66.0 ([#627](https://github.com/fluencelabs/spectrum-ng/issues/627)) ([b64be5a](https://github.com/fluencelabs/spectrum-ng/commit/b64be5ab50cb5cca5620defbc009c4dca6f979b2))

## [0.3.74](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.73...v0.3.74) (2026-12-31)


### Features

* **kata:** lower the sandbox memory overhead to 576Mi on stage ([#640](https://github.com/fluencelabs/spectrum-ng/issues/640)) ([e36d1c2](https://github.com/fluencelabs/spectrum-ng/commit/e36d1c237ae46d9cfb2d061a3c04b53ec0a9ac62))
* **linstor:** run LINSTOR 1.36.0 on every cluster ([#643](https://github.com/fluencelabs/spectrum-ng/issues/643)) ([791321d](https://github.com/fluencelabs/spectrum-ng/commit/791321da4bb089ec82bae50af37253eaa1f32fa6))

## [0.3.73](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.72...v0.3.73) (2026-12-31)


### Features

* **crd-operator:** delete VMs without the settle grace on mainnet ([#637](https://github.com/fluencelabs/spectrum-ng/issues/637)) ([0f0af9b](https://github.com/fluencelabs/spectrum-ng/commit/0f0af9bb2a19bfdcee1fe84b6f9bf9350194ee1e))

## [0.3.72](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.71...v0.3.72) (2026-12-30)


### Features

* **crd-operator:** alert when kube-apiserver cannot call crd-admission ([#634](https://github.com/fluencelabs/spectrum-ng/issues/634)) ([3e73e1b](https://github.com/fluencelabs/spectrum-ng/commit/3e73e1b11c24751b656edd56c736dc9337c16309))
* **crd-operator:** delete VMs without the settle grace on testnet ([#633](https://github.com/fluencelabs/spectrum-ng/issues/633)) ([6692f15](https://github.com/fluencelabs/spectrum-ng/commit/6692f15d0abc9b90fa887c1d037d8917fc856d95))
* **crd-operator:** enable the pod binding fence on mainnet ([#635](https://github.com/fluencelabs/spectrum-ng/issues/635)) ([32043fe](https://github.com/fluencelabs/spectrum-ng/commit/32043fe7bb32a2583f3fc9ac7684b6ad1563ec2d))

## [0.3.71](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.70...v0.3.71) (2026-12-30)


### Features

* **crd-operator:** enable the pod binding fence on testnet ([#631](https://github.com/fluencelabs/spectrum-ng/issues/631)) ([a6a365b](https://github.com/fluencelabs/spectrum-ng/commit/a6a365b508dcbe2a36791d5f65f2363a7078cb5a))
* **crd-operator:** run Lightmare Containers under Kata on stage ([#630](https://github.com/fluencelabs/spectrum-ng/issues/630)) ([ecd686b](https://github.com/fluencelabs/spectrum-ng/commit/ecd686b17cedb3c026b1324b4286957aff83ff46))


### Bug Fixes

* **crd-operator:** Update containers.cloudless.dev/release/crd-admission Docker tag to v0.10.3 ([#628](https://github.com/fluencelabs/spectrum-ng/issues/628)) ([a7bd268](https://github.com/fluencelabs/spectrum-ng/commit/a7bd26816ebb5124a5674dadc7109be209d318da))

## [0.3.70](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.69...v0.3.70) (2026-12-30)


### Features

* **crd-operator:** alert when crd-admission has no replica ([#626](https://github.com/fluencelabs/spectrum-ng/issues/626)) ([6f980be](https://github.com/fluencelabs/spectrum-ng/commit/6f980be11477a58352795cf267211a6ab184e9d9))
* **crd-operator:** alert when the pod binding fence cannot read ([#625](https://github.com/fluencelabs/spectrum-ng/issues/625)) ([5ab2e79](https://github.com/fluencelabs/spectrum-ng/commit/5ab2e79e590a44f7d2dfe38bf07473367b1c9b1a))
* **crd-operator:** delete VMs without the settle grace on stage ([#623](https://github.com/fluencelabs/spectrum-ng/issues/623)) ([c3c3f2c](https://github.com/fluencelabs/spectrum-ng/commit/c3c3f2c9900bae5f9769823f776817c805a71f13))
* **crd-operator:** enable the pod binding fence on stage ([#621](https://github.com/fluencelabs/spectrum-ng/issues/621)) ([7ba8df5](https://github.com/fluencelabs/spectrum-ng/commit/7ba8df5dc7f1b8d6c046df78f86da95ef3513528))
* **linstor:** run LINSTOR 1.36.0 on stage ([#624](https://github.com/fluencelabs/spectrum-ng/issues/624)) ([feba421](https://github.com/fluencelabs/spectrum-ng/commit/feba421823608b55313963889d71ba14228717a6))


### Bug Fixes

* **crd-operator:** Update lightmare ([#617](https://github.com/fluencelabs/spectrum-ng/issues/617)) ([12621e4](https://github.com/fluencelabs/spectrum-ng/commit/12621e4a17b4d1089f03669eed5e8153ab3132c5))
* Update ghcr.io/netbirdio/netbird Docker tag to v0.86.1 ([#615](https://github.com/fluencelabs/spectrum-ng/issues/615)) ([eae7df7](https://github.com/fluencelabs/spectrum-ng/commit/eae7df77b1cd41ce9e5dcfcf5a6b60c69e3acabe))

## [0.3.69](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.68...v0.3.69) (2026-12-29)


### Features

* **fluence:** enable security group tiering ([#600](https://github.com/fluencelabs/spectrum-ng/issues/600)) ([65c2765](https://github.com/fluencelabs/spectrum-ng/commit/65c276585500122063c4ca0e1d576e4821124c39))
* **fluence:** set mainnet workspace subnet MTU to 8900 ([#587](https://github.com/fluencelabs/spectrum-ng/issues/587)) ([6af4a05](https://github.com/fluencelabs/spectrum-ng/commit/6af4a05708f94c8e5ac8bc73008b43946d262d28))

## [0.3.68](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.67...v0.3.68) (2026-12-29)


### Features

* **crd-operator:** move testnet and mainnet to lightmare chart 0.8.0 ([#616](https://github.com/fluencelabs/spectrum-ng/issues/616)) ([4f74214](https://github.com/fluencelabs/spectrum-ng/commit/4f742144809aebb74889eea7a9ba2853c31ebb4a))

## [0.3.67](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.66...v0.3.67) (2026-12-27)


### Features

* **crd-operator:** enable the Secret module ([#611](https://github.com/fluencelabs/spectrum-ng/issues/611)) ([e1006e7](https://github.com/fluencelabs/spectrum-ng/commit/e1006e7a1f2288e3fb9094c0070fa501967d887f))
* **crd-operator:** enforce VM disk I/O limits with the launcher sidecar ([#613](https://github.com/fluencelabs/spectrum-ng/issues/613)) ([b6e00c9](https://github.com/fluencelabs/spectrum-ng/commit/b6e00c913ab2b6c5c04e98d94988d0a5dca52159))
* **crd-operator:** install the KubeVirt Plugin for disk I/O limits ([#612](https://github.com/fluencelabs/spectrum-ng/issues/612)) ([595c89b](https://github.com/fluencelabs/spectrum-ng/commit/595c89b627ee68bb486dffed4a8f90cbd3e0c64a))
* **crd-operator:** require the front-proxy client certificate on the aggregated API ([#614](https://github.com/fluencelabs/spectrum-ng/issues/614)) ([9c43517](https://github.com/fluencelabs/spectrum-ng/commit/9c43517d04ee63c788eb480dd4c00ec28cf0bc87))


### Bug Fixes

* Update docker.io/tremolosecurity/kube-oidc-proxy:1.0.14 Docker digest to 0feb0a1 ([#610](https://github.com/fluencelabs/spectrum-ng/issues/610)) ([5586b1c](https://github.com/fluencelabs/spectrum-ng/commit/5586b1c7c4694815bbc4ec6eec76401a4ec3507e))

## [0.3.66](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.65...v0.3.66) (2026-12-25)


### Bug Fixes

* **kube-ovn:** exclude CDI helper pods from TenantAbuseSignalsMissing gate ([#607](https://github.com/fluencelabs/spectrum-ng/issues/607)) ([959fdfc](https://github.com/fluencelabs/spectrum-ng/commit/959fdfc5f8657821415494d75e1affe3f92b111c))
* **tetragon:** narrow KernelModuleLoaded to module loads and qemu-kvm probes ([#606](https://github.com/fluencelabs/spectrum-ng/issues/606)) ([219b959](https://github.com/fluencelabs/spectrum-ng/commit/219b959ddf954b01b4b8d82d2eae1c43587b3477))

## [0.3.65](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.64...v0.3.65) (2026-12-23)


### Features

* **fluence:** reserve the join and egress fabric networks against tenant subnets ([#601](https://github.com/fluencelabs/spectrum-ng/issues/601)) ([19b6020](https://github.com/fluencelabs/spectrum-ng/commit/19b6020757685c1f9f312d3643cae1750312fd1e))

## [0.3.64](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.63...v0.3.64) (2026-12-20)


### Bug Fixes

* **linstor:** disable LVM VG archive growth in lvm.conf ([#598](https://github.com/fluencelabs/spectrum-ng/issues/598)) ([8931a6a](https://github.com/fluencelabs/spectrum-ng/commit/8931a6a3f6420f44d19ef6e894368604ee0bcc28))
* Update alpine/k8s Docker tag to v1.38.0 ([#597](https://github.com/fluencelabs/spectrum-ng/issues/597)) ([2cefcf6](https://github.com/fluencelabs/spectrum-ng/commit/2cefcf62f11c9e01db5764b8fa9a951f7f019993))
* Update ghcr.io/netbirdio/netbird Docker tag to v0.85.2 ([#593](https://github.com/fluencelabs/spectrum-ng/issues/593)) ([3474259](https://github.com/fluencelabs/spectrum-ng/commit/3474259730c7d9de66fc9cc31d35b0cadbff6eba))
* Update ghcr.io/prometheus-community/charts/prometheus-node-exporter Docker tag to v6.0.1 ([#594](https://github.com/fluencelabs/spectrum-ng/issues/594)) ([4366a28](https://github.com/fluencelabs/spectrum-ng/commit/4366a28d68a452eb097815329df4b5ebdb474ce0))
* Update Helm release cert-manager to v1.22.0 ([#595](https://github.com/fluencelabs/spectrum-ng/issues/595)) ([a162997](https://github.com/fluencelabs/spectrum-ng/commit/a162997936a8cadb8913ddb8246b837068a7d150))
* Update netbird-operator Docker tag to v0.10.0 ([#596](https://github.com/fluencelabs/spectrum-ng/issues/596)) ([c558157](https://github.com/fluencelabs/spectrum-ng/commit/c558157fdcb703d28368656aadaf57418433582f))

## [0.3.63](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.62...v0.3.63) (2026-12-19)


### Features

* **kubevirt:** enable the Plugins feature gate ([#588](https://github.com/fluencelabs/spectrum-ng/issues/588)) ([d9d0d9d](https://github.com/fluencelabs/spectrum-ng/commit/d9d0d9d2a1fec1fe1625d6ff4126cccf3b861e59))


### Bug Fixes

* **tetragon:** exclude Grafana pod MPTCP probes from module alerts ([#584](https://github.com/fluencelabs/spectrum-ng/issues/584)) ([1ecc0f7](https://github.com/fluencelabs/spectrum-ng/commit/1ecc0f78ac8e2e375608209ee3113601add4b27e))
* **tetragon:** exclude lvm device-mapper autoload noise from KernelModuleLoaded ([#592](https://github.com/fluencelabs/spectrum-ng/issues/592)) ([ff437f0](https://github.com/fluencelabs/spectrum-ng/commit/ff437f01e8f0e2421364085df3d7cb020ddfb4f0))
* Update docker.io/library/alpine:3.25 Docker digest to deacde4 ([#590](https://github.com/fluencelabs/spectrum-ng/issues/590)) ([40acb6e](https://github.com/fluencelabs/spectrum-ng/commit/40acb6e819ed1bf1ca6e2abf9463141ac48f0b3c))
* Update docker.io/tremolosecurity/kube-oidc-proxy:1.0.14 Docker digest to a5f41d3 ([#591](https://github.com/fluencelabs/spectrum-ng/issues/591)) ([ab060c6](https://github.com/fluencelabs/spectrum-ng/commit/ab060c650df634d0500b9e0de7c4b7ed141f1f33))
* Update ghcr.io/grafana/helm-charts/alloy-operator Docker tag to v0.11.0 ([#586](https://github.com/fluencelabs/spectrum-ng/issues/586)) ([79d9602](https://github.com/fluencelabs/spectrum-ng/commit/79d9602b06b1f3ef598045e43888821ba4394d9f))
* Update ghcr.io/prometheus-community/charts/prometheus-operator-crds Docker tag to v34 ([#589](https://github.com/fluencelabs/spectrum-ng/issues/589)) ([15b2a84](https://github.com/fluencelabs/spectrum-ng/commit/15b2a84e83423213046d68789ab15bc20bbebd17))

## [0.3.62](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.61...v0.3.62) (2026-12-14)


### Bug Fixes

* **tetragon:** exclude host init veth lookups from KernelModuleLoaded ([#582](https://github.com/fluencelabs/spectrum-ng/issues/582)) ([692d9f1](https://github.com/fluencelabs/spectrum-ng/commit/692d9f15f2e060e14b5fc1000aceffcb0bfa7642))

## [0.3.61](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.60...v0.3.61) (2026-12-14)


### Bug Fixes

* **ci:** restore CVE scan with flate 0.8.2 ([#580](https://github.com/fluencelabs/spectrum-ng/issues/580)) ([5413600](https://github.com/fluencelabs/spectrum-ng/commit/5413600fccdc26ff1f76e4d2d60a31b17304cf87))
* **kube-system:** pin Multus release with conflist DEL fix ([#579](https://github.com/fluencelabs/spectrum-ng/issues/579)) ([4593e74](https://github.com/fluencelabs/spectrum-ng/commit/4593e744d284f508e5e312eda1858a0f32fa452c))

## [0.3.60](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.59...v0.3.60) (2026-12-13)


### Features

* **node-exporter:** alert on a filling or overflowing neighbour table ([#577](https://github.com/fluencelabs/spectrum-ng/issues/577)) ([e3f80d1](https://github.com/fluencelabs/spectrum-ng/commit/e3f80d15dd1ca110d462e7a008be4a84963b2c46))


### Bug Fixes

* **alloy:** scrape the kubelet directly so volume stats reach the PVC alerts ([#572](https://github.com/fluencelabs/spectrum-ng/issues/572)) ([98befb2](https://github.com/fluencelabs/spectrum-ng/commit/98befb25ca2e651f093e3c74a454e2860de8b9e7))
* **kube-state-metrics:** select node-exporter series by job="node" in node recording rules ([#576](https://github.com/fluencelabs/spectrum-ng/issues/576)) ([d87072e](https://github.com/fluencelabs/spectrum-ng/commit/d87072e3ca550a34910d3646dc701563def203c2))
* **node-exporter:** read the host network namespace so conntrack and NIC alerts see the node ([#575](https://github.com/fluencelabs/spectrum-ng/issues/575)) ([3af9f36](https://github.com/fluencelabs/spectrum-ng/commit/3af9f36574c53033e8b67c45fd1b0ea52a11926a))
* Update alpine/k8s Docker tag to v1.37.4 ([#578](https://github.com/fluencelabs/spectrum-ng/issues/578)) ([9208a70](https://github.com/fluencelabs/spectrum-ng/commit/9208a704f74f0acc930ac6dcbdb72956662bba0f))
* Update ghcr.io/netbirdio/netbird Docker tag to v0.85.1 ([#574](https://github.com/fluencelabs/spectrum-ng/issues/574)) ([7d79767](https://github.com/fluencelabs/spectrum-ng/commit/7d79767377ad48268154fe79246a7f28e11c99e9))

## [0.3.59](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.58...v0.3.59) (2026-12-12)


### Bug Fixes

* **victoria-metrics:** 30Gi vmsingle, drop goflow2 port-labelled series, store disk alerts ([#570](https://github.com/fluencelabs/spectrum-ng/issues/570)) ([99fb1c4](https://github.com/fluencelabs/spectrum-ng/commit/99fb1c45052843719a928bdee8eda1638f1443e8))

## [0.3.58](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.57...v0.3.58) (2026-12-12)


### Bug Fixes

* **kube-ovn:** bound goflow2 receive queue and size memory to it ([#568](https://github.com/fluencelabs/spectrum-ng/issues/568)) ([7c6655f](https://github.com/fluencelabs/spectrum-ng/commit/7c6655f6f4849ba2e2ee49b9d5428559b29fdf94))

## [0.3.57](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.56...v0.3.57) (2026-12-11)


### Bug Fixes

* **kube-ovn:** fire InconsistentPortBindings only on an unbroken stale-port floor ([#566](https://github.com/fluencelabs/spectrum-ng/issues/566)) ([15b0371](https://github.com/fluencelabs/spectrum-ng/commit/15b0371d99f34980635b82e35236cd176bd39858))

## [0.3.56](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.55...v0.3.56) (2026-12-11)


### Features

* **flowlog:** journal NAT traffic only, one goflow2 decode worker ([#565](https://github.com/fluencelabs/spectrum-ng/issues/565)) ([0e713c2](https://github.com/fluencelabs/spectrum-ng/commit/0e713c2131f1d6aa33a9fc5290f50e1d64377720))
* **observability:** flow attribution journal and flow probes on testnet/mainnet ([#563](https://github.com/fluencelabs/spectrum-ng/issues/563)) ([de02069](https://github.com/fluencelabs/spectrum-ng/commit/de0206937e7599b5e3ac14fde107546e4e077a26))


### Bug Fixes

* **storage:** raise LinstorErrorReportStorm threshold for the controller ([#561](https://github.com/fluencelabs/spectrum-ng/issues/561)) ([52767e0](https://github.com/fluencelabs/spectrum-ng/commit/52767e0bbf9fffcfb1adfdbf194944936923ca63))
* Update docker.io/envoyproxy/gateway-helm Docker tag to v1.10.1 ([#557](https://github.com/fluencelabs/spectrum-ng/issues/557)) ([8bcf86b](https://github.com/fluencelabs/spectrum-ng/commit/8bcf86b69ec3c8f22c0ff540dfc4a9aadfe10cad))
* Update docker.io/tremolosecurity/kube-oidc-proxy:1.0.14 Docker digest to 4fb1692 ([#560](https://github.com/fluencelabs/spectrum-ng/issues/560)) ([44110c2](https://github.com/fluencelabs/spectrum-ng/commit/44110c27c61c08d3e89235c82d51bfb03ae5f76a))
* Update ghcr.io/controlplaneio-fluxcd/charts/flux-operator Docker tag to v0.65.0 ([#559](https://github.com/fluencelabs/spectrum-ng/issues/559)) ([bfdee57](https://github.com/fluencelabs/spectrum-ng/commit/bfdee5755e0c04e80230788134fc7b3aea657cbc))
* Update ghcr.io/prometheus-community/charts/kube-state-metrics Docker tag to v9.2.0 ([#558](https://github.com/fluencelabs/spectrum-ng/issues/558)) ([d1d5773](https://github.com/fluencelabs/spectrum-ng/commit/d1d5773904418bf87641ce4997e2bb5392c6744b))
* Update Helm release kube-ovn-v2 to v1.16.23 ([#564](https://github.com/fluencelabs/spectrum-ng/issues/564)) ([37b2bdf](https://github.com/fluencelabs/spectrum-ng/commit/37b2bdfa15e977e32a2654fb7fd6642f2f5a8fd0))

## [0.3.55](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.54...v0.3.55) (2026-12-09)


### Bug Fixes

* **piraeus-operator:** keep Talos LVM scans off kubelet loop devices ([#554](https://github.com/fluencelabs/spectrum-ng/issues/554)) ([030f109](https://github.com/fluencelabs/spectrum-ng/commit/030f1094682d41ce11b1d6a624aef8e87d7c1506))
* Update docker.io/curlimages/curl Docker tag to v8.24.0 ([#555](https://github.com/fluencelabs/spectrum-ng/issues/555)) ([aa2b5d4](https://github.com/fluencelabs/spectrum-ng/commit/aa2b5d403bf9505c0bfc8362a277f4928d236817))

## [0.3.54](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.53...v0.3.54) (2026-12-08)


### Bug Fixes

* **storage:** alert when LINSTOR's replica balance task is stuck ([#552](https://github.com/fluencelabs/spectrum-ng/issues/552)) ([c52cafb](https://github.com/fluencelabs/spectrum-ng/commit/c52cafbc1e090ac6ee57d49d420d5815648dbaaa))

## [0.3.53](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.52...v0.3.53) (2026-12-08)


### Bug Fixes

* **storage:** keep Talos LVM scans off DRBD devices with a host lvm.conf ([#550](https://github.com/fluencelabs/spectrum-ng/issues/550)) ([b4bf76c](https://github.com/fluencelabs/spectrum-ng/commit/b4bf76c559cc4ab17be184dc4421f3b80dbf01ab))

## [0.3.52](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.51...v0.3.52) (2026-12-08)


### Bug Fixes

* **storage:** run the LINSTOR replica balance every 5 minutes ([#548](https://github.com/fluencelabs/spectrum-ng/issues/548)) ([aefb7d0](https://github.com/fluencelabs/spectrum-ng/commit/aefb7d0a89e33cc6f92fdd26f4eec94cc0b83490))
* Update Helm release kube-ovn-v2 to v1.16.22 ([#544](https://github.com/fluencelabs/spectrum-ng/issues/544)) ([e0b58d9](https://github.com/fluencelabs/spectrum-ng/commit/e0b58d957b102334032a06521216cc0773200a8c))

## [0.3.51](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.50...v0.3.51) (2026-12-08)


### Features

* **tetragon:** enable on testnet and mainnet and raise its memory limit ([#542](https://github.com/fluencelabs/spectrum-ng/issues/542)) ([e6adda7](https://github.com/fluencelabs/spectrum-ng/commit/e6adda733b05905cbaa75eb900897a0926efaef7))


### Bug Fixes

* **storage:** restart a stuck LINSTOR satellite and run linstor-csi v1.13.4 ([#547](https://github.com/fluencelabs/spectrum-ng/issues/547)) ([e87c4ca](https://github.com/fluencelabs/spectrum-ng/commit/e87c4cacd8be02da0daad170c70eb8f2ee05a965))
* Update ghcr.io/netbirdio/netbird Docker tag to v0.85.0 ([#546](https://github.com/fluencelabs/spectrum-ng/issues/546)) ([c09b6d2](https://github.com/fluencelabs/spectrum-ng/commit/c09b6d2672443a0d74be2b341ca4cc47561c3634))

## [0.3.50](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.49...v0.3.50) (2026-12-06)


### Features

* **crd-operator:** enable the VM create deadline on every cluster ([#541](https://github.com/fluencelabs/spectrum-ng/issues/541)) ([11aedb0](https://github.com/fluencelabs/spectrum-ng/commit/11aedb09025b2682850baa25d1b4e82745e3e2ca))
* **crd-operator:** golden image volumes in lvm-thin-r2 on testnet and mainnet ([#539](https://github.com/fluencelabs/spectrum-ng/issues/539)) ([e8fcfce](https://github.com/fluencelabs/spectrum-ng/commit/e8fcfce2ad7bae53d94fea5f1e71bbc788c129fa))
* **kata:** RuntimeClass and cpuset workaround for Kata on stage ([#535](https://github.com/fluencelabs/spectrum-ng/issues/535)) ([2a1c450](https://github.com/fluencelabs/spectrum-ng/commit/2a1c450386f8336cc48d464a2bce2e0172db07e1))


### Bug Fixes

* **kubevirt:** update operator to v1.10.0 ([#536](https://github.com/fluencelabs/spectrum-ng/issues/536)) ([073e1da](https://github.com/fluencelabs/spectrum-ng/commit/073e1da94de50f5e25c24d28d326d16df0229f01))
* Update docker.io/library/alpine Docker tag to v3.25 ([#540](https://github.com/fluencelabs/spectrum-ng/issues/540)) ([64e05c9](https://github.com/fluencelabs/spectrum-ng/commit/64e05c9bd379f7077fc847efc22e93606ef5ed3e))
* Update docker.io/tremolosecurity/kube-oidc-proxy:1.0.14 Docker digest to 7f398ff ([#538](https://github.com/fluencelabs/spectrum-ng/issues/538)) ([696ef89](https://github.com/fluencelabs/spectrum-ng/commit/696ef89ddb7f029883cbc5a6acf4a763b14f9214))

## [0.3.49](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.48...v0.3.49) (2026-12-04)


### Features

* **kube-oidc-proxy:** read-only diagnostics access for the ops-agent group ([#531](https://github.com/fluencelabs/spectrum-ng/issues/531)) ([284d517](https://github.com/fluencelabs/spectrum-ng/commit/284d517809acc104834caca381939c5ffaaba28f))


### Bug Fixes

* **crd-operator:** Update lightmare ([#532](https://github.com/fluencelabs/spectrum-ng/issues/532)) ([cccf356](https://github.com/fluencelabs/spectrum-ng/commit/cccf3567117b724fbc527dfaf4c1fbd5230f83a4))
* **kubevirt:** update operator to v1.9.1 ([#534](https://github.com/fluencelabs/spectrum-ng/issues/534)) ([0b6f945](https://github.com/fluencelabs/spectrum-ng/commit/0b6f9452b4596b1bd1af90526f2421cf902d7fd7))
* Update ghcr.io/prometheus-community/charts/prometheus-smartctl-exporter Docker tag to v0.20.1 ([#529](https://github.com/fluencelabs/spectrum-ng/issues/529)) ([9703716](https://github.com/fluencelabs/spectrum-ng/commit/97037162002a2a3ac4a8ab282e48824f82f26b0b))

## [0.3.48](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.47...v0.3.48) (2026-12-03)


### Bug Fixes

* **observability:** exclude intentionally stopped VMs from readiness alert ([#526](https://github.com/fluencelabs/spectrum-ng/issues/526)) ([ae7609c](https://github.com/fluencelabs/spectrum-ng/commit/ae7609c0c46dca923d11b9341efe69e0fef4e3a7))

## [0.3.47](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.46...v0.3.47) (2026-12-03)


### Bug Fixes

* **piraeus-operator:** stop LINSTOR managing the DRBD block size ([#524](https://github.com/fluencelabs/spectrum-ng/issues/524)) ([1f6e329](https://github.com/fluencelabs/spectrum-ng/commit/1f6e32905076ba212bf6482fe8eda46bce6ff608))
* Update ghcr.io/netbirdio/netbird Docker tag to v0.84.1 ([#521](https://github.com/fluencelabs/spectrum-ng/issues/521)) ([c3e93e1](https://github.com/fluencelabs/spectrum-ng/commit/c3e93e1adf254c3b836a3cf851d9e335cf3f4941))
* Update ghcr.io/prometheus-community/charts/kube-state-metrics Docker tag to v9.1.1 ([#522](https://github.com/fluencelabs/spectrum-ng/issues/522)) ([152c7b1](https://github.com/fluencelabs/spectrum-ng/commit/152c7b19927ca81c7ce5290fc4e45794ad56156e))

## [0.3.46](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.45...v0.3.46) (2026-12-01)


### Bug Fixes

* **piraeus-operator:** give the CSI provisioner 5m to create a volume ([#519](https://github.com/fluencelabs/spectrum-ng/issues/519)) ([985cb17](https://github.com/fluencelabs/spectrum-ng/commit/985cb17a5e415d9e3686d031df6011a62802bfe2))

## [0.3.45](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.44...v0.3.45) (2026-12-01)


### Bug Fixes

* **kube-ovn:** name the node in pinger alert descriptions ([#516](https://github.com/fluencelabs/spectrum-ng/issues/516)) ([5e782e0](https://github.com/fluencelabs/spectrum-ng/commit/5e782e03cf8a9b10ddf84996b20a360a6a8360d6))
* **piraeus-operator:** stop DrbdResourceIoSuspended firing on golden-image clones ([#518](https://github.com/fluencelabs/spectrum-ng/issues/518)) ([72acfe7](https://github.com/fluencelabs/spectrum-ng/commit/72acfe7a323344fee0bd96e04a34227f16d5cb7e))
* Update ghcr.io/grafana/helm-charts/alloy-operator Docker tag to v0.10.0 ([#511](https://github.com/fluencelabs/spectrum-ng/issues/511)) ([14d27fd](https://github.com/fluencelabs/spectrum-ng/commit/14d27fd43d88031f0373a24604a4e6fd50a1940f))
* Update ghcr.io/netbirdio/netbird Docker tag to v0.84.0 ([#510](https://github.com/fluencelabs/spectrum-ng/issues/510)) ([814ea33](https://github.com/fluencelabs/spectrum-ng/commit/814ea334216b558c3e8c40cf4d69bd3c4bed84b1))
* Update ghcr.io/prometheus-community/charts/prometheus-smartctl-exporter Docker tag to v0.19.3 ([#509](https://github.com/fluencelabs/spectrum-ng/issues/509)) ([72e60ed](https://github.com/fluencelabs/spectrum-ng/commit/72e60ed274e64ef0587451f72433a8b67b5e9339))
* Update quay.io/netobserv/netobserv-ebpf-agent Docker tag to v2.0.3 ([#517](https://github.com/fluencelabs/spectrum-ng/issues/517)) ([11e7486](https://github.com/fluencelabs/spectrum-ng/commit/11e7486200c74bd8b07a27b9566b25b1b2cfeab8))
* Update victoria-metrics-operator Docker tag to v0.69.0 ([#512](https://github.com/fluencelabs/spectrum-ng/issues/512)) ([6f8801b](https://github.com/fluencelabs/spectrum-ng/commit/6f8801b12d6fcb33e9988cc17d961933719a11a3))

## [0.3.44](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.43...v0.3.44) (2026-11-30)


### Bug Fixes

* Update alpine/k8s Docker tag to v1.37.3 ([#507](https://github.com/fluencelabs/spectrum-ng/issues/507)) ([8d61ea1](https://github.com/fluencelabs/spectrum-ng/commit/8d61ea1028804413f85b02b4798add46b6a1d5b8))
* Update docker.io/library/debian Docker tag to v13.8 ([#502](https://github.com/fluencelabs/spectrum-ng/issues/502)) ([5d311d3](https://github.com/fluencelabs/spectrum-ng/commit/5d311d3e385def80edde4f9e4f8ef6a3b51f07f0))
* Update gcr.io/distroless/static:nonroot Docker digest to 8ce6dd8 ([#492](https://github.com/fluencelabs/spectrum-ng/issues/492)) ([6746008](https://github.com/fluencelabs/spectrum-ng/commit/674600834567572cde3ad86dd3d787959afd461d))
* Update ghcr.io/controlplaneio-fluxcd/charts/flux-operator Docker tag to v0.64.0 ([#505](https://github.com/fluencelabs/spectrum-ng/issues/505)) ([c3f358b](https://github.com/fluencelabs/spectrum-ng/commit/c3f358b8017db1806e135ac7dd0210f3978d0052))
* Update Helm release external-dns to v1.24.0 ([#496](https://github.com/fluencelabs/spectrum-ng/issues/496)) ([bf608ef](https://github.com/fluencelabs/spectrum-ng/commit/bf608efac846b8f2ccfe6daa9e727e7524bd0a3c))
* Update Helm release kube-ovn-v2 to v1.16.21 ([#494](https://github.com/fluencelabs/spectrum-ng/issues/494)) ([44f97bd](https://github.com/fluencelabs/spectrum-ng/commit/44f97bd8293d59ed044d3b8c1aa2374ec4fb0801))
* Update Helm release snapshot-controller to v5.4.1 ([#501](https://github.com/fluencelabs/spectrum-ng/issues/501)) ([91e8589](https://github.com/fluencelabs/spectrum-ng/commit/91e8589a92bc96bfb474f0c08d0be81120c20326))
* Update Helm release tetragon to v1.8.0 ([#503](https://github.com/fluencelabs/spectrum-ng/issues/503)) ([d59ec37](https://github.com/fluencelabs/spectrum-ng/commit/d59ec37af06f630843eeb186e15559c9caa599ef))
* Update victoria-metrics-operator Docker tag to v0.68.2 ([#495](https://github.com/fluencelabs/spectrum-ng/issues/495)) ([d1e671a](https://github.com/fluencelabs/spectrum-ng/commit/d1e671a204a3fa35302851494c5c388c89548cbc))

## [0.3.43](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.42...v0.3.43) (2026-11-22)


### Features

* **crd-operator:** enable bridge-ovn-dhcp guest networking on every cluster ([#490](https://github.com/fluencelabs/spectrum-ng/issues/490)) ([7bf1ec0](https://github.com/fluencelabs/spectrum-ng/commit/7bf1ec03dbc84954179f09bafad55cb398c7aab9))

## [0.3.42](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.41...v0.3.42) (2026-11-22)


### Bug Fixes

* **node-exporter:** replace the deprecated mount-point flag that crashes node-exporter 1.13 ([#488](https://github.com/fluencelabs/spectrum-ng/issues/488)) ([f7db08b](https://github.com/fluencelabs/spectrum-ng/commit/f7db08bedbbcaa3475e22567d66defc507ff097b))

## [0.3.41](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.40...v0.3.41) (2026-11-22)


### Features

* **crd-operator:** enable bridge-ovn-dhcp guest networking on stage ([#485](https://github.com/fluencelabs/spectrum-ng/issues/485)) ([e5496c8](https://github.com/fluencelabs/spectrum-ng/commit/e5496c8525623399b5c09865fc1ed650b99a7be7))


### Bug Fixes

* Update docker.io/tremolosecurity/kube-oidc-proxy Docker tag to v1.0.14 ([#481](https://github.com/fluencelabs/spectrum-ng/issues/481)) ([aa34c7d](https://github.com/fluencelabs/spectrum-ng/commit/aa34c7d2810dbb888addfa96b43e9736afa65dc0))
* Update ghcr.io/controlplaneio-fluxcd/charts/flux-operator Docker tag to v0.63.1 ([#484](https://github.com/fluencelabs/spectrum-ng/issues/484)) ([8eb0933](https://github.com/fluencelabs/spectrum-ng/commit/8eb0933dea8680c5cd3c6147d9f0c33924c39e43))
* Update ghcr.io/prometheus-community/charts/kube-state-metrics Docker tag to v9.1.0 ([#487](https://github.com/fluencelabs/spectrum-ng/issues/487)) ([70fff77](https://github.com/fluencelabs/spectrum-ng/commit/70fff771a0dc35f1c194e09250e486b4a6d5e83e))
* Update ghcr.io/prometheus-community/charts/prometheus-node-exporter Docker tag to v6 ([#483](https://github.com/fluencelabs/spectrum-ng/issues/483)) ([8e6278d](https://github.com/fluencelabs/spectrum-ng/commit/8e6278d60b1fda9df36152da86111c0c5cbbfd94))

## [0.3.40](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.39...v0.3.40) (2026-11-21)


### Features

* **observability:** alert on LINSTOR thin-pool metadata usage ([#466](https://github.com/fluencelabs/spectrum-ng/issues/466)) ([9f69883](https://github.com/fluencelabs/spectrum-ng/commit/9f69883b209db7cf19a3be664d354a1c3ed36e00))
* **observability:** alert on NVMe health of LINSTOR storage nodes ([#463](https://github.com/fluencelabs/spectrum-ng/issues/463)) ([aa08e3f](https://github.com/fluencelabs/spectrum-ng/commit/aa08e3fcc896c7d61681585675c1d22d0d262af9))
* **piraeus-operator:** raise DRBD activity log to 6433 extents ([#473](https://github.com/fluencelabs/spectrum-ng/issues/473)) ([451ed2e](https://github.com/fluencelabs/spectrum-ng/commit/451ed2e199de8aaf8b480affb5633d006fc35a38))


### Bug Fixes

* **observability:** alert on abnormally low CPU frequency ([#478](https://github.com/fluencelabs/spectrum-ng/issues/478)) ([721452a](https://github.com/fluencelabs/spectrum-ng/commit/721452ac6d5110438bb478c1b5a4b9fdc17e67b1))
* Update docker.io/tremolosecurity/kube-oidc-proxy:1.0.13 Docker digest to ee039e2 ([#476](https://github.com/fluencelabs/spectrum-ng/issues/476)) ([a621e8a](https://github.com/fluencelabs/spectrum-ng/commit/a621e8a1be8e39fbd6d09dec5b344a15a78aabea))
* Update gcr.io/distroless/static:nonroot Docker digest to aafe993 ([#475](https://github.com/fluencelabs/spectrum-ng/issues/475)) ([25531d8](https://github.com/fluencelabs/spectrum-ng/commit/25531d8a65d7c88dd0015acbfbe2e01be755a064))
* Update ghcr.io/controlplaneio-fluxcd/charts/flux-operator Docker tag to v0.63.0 ([#479](https://github.com/fluencelabs/spectrum-ng/issues/479)) ([2afb638](https://github.com/fluencelabs/spectrum-ng/commit/2afb63895a0705fb05c40e245ea83af2ed1dd81a))
* Update ghcr.io/grafana/helm-charts/grafana-operator Docker tag to v5.26.0 ([#477](https://github.com/fluencelabs/spectrum-ng/issues/477)) ([02e67ab](https://github.com/fluencelabs/spectrum-ng/commit/02e67ab40b5c998fd65a761091346cbe9ad6db3c))
* Update ghcr.io/netbirdio/netbird Docker tag to v0.82.1 ([#467](https://github.com/fluencelabs/spectrum-ng/issues/467)) ([66f8bf8](https://github.com/fluencelabs/spectrum-ng/commit/66f8bf84be5148c6018556af7122b555350aa598))
* Update ghcr.io/netbirdio/netbird Docker tag to v0.83.2 ([#474](https://github.com/fluencelabs/spectrum-ng/issues/474)) ([b9ef095](https://github.com/fluencelabs/spectrum-ng/commit/b9ef095a0702b593612093d217a3ec0edf35bf82))
* Update ghcr.io/prometheus-community/charts/kube-state-metrics Docker tag to v9.0.1 ([#472](https://github.com/fluencelabs/spectrum-ng/issues/472)) ([dccda25](https://github.com/fluencelabs/spectrum-ng/commit/dccda25cbe787a76e0ad460fbe42155ad812674c))
* Update ghcr.io/prometheus-community/charts/prometheus-node-exporter Docker tag to v5.1.0 ([#468](https://github.com/fluencelabs/spectrum-ng/issues/468)) ([cb7e7b6](https://github.com/fluencelabs/spectrum-ng/commit/cb7e7b6c2adb3b6b5cd9f37d18086f60ae93c808))
* Update ghcr.io/prometheus-community/charts/prometheus-operator-crds Docker tag to v33.0.2 ([#469](https://github.com/fluencelabs/spectrum-ng/issues/469)) ([62179a4](https://github.com/fluencelabs/spectrum-ng/commit/62179a46dfe98639461d90d91b6296fdf7ebdcaa))
* Update ghcr.io/prometheus-community/charts/prometheus-smartctl-exporter Docker tag to v0.19.2 ([#465](https://github.com/fluencelabs/spectrum-ng/issues/465)) ([6169a59](https://github.com/fluencelabs/spectrum-ng/commit/6169a59750dd9930655c5c08bea6baca6a407d6d))

## [0.3.39](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.38...v0.3.39) (2026-11-08)


### Bug Fixes

* **crd-operator:** give the controller its own APF flow schema ([#459](https://github.com/fluencelabs/spectrum-ng/issues/459)) ([5b90cec](https://github.com/fluencelabs/spectrum-ng/commit/5b90ceca53c18aa6e44900a3964049e7c2209c89))
* **storage:** shorten linstor-csi resource cache to stop extra clone replicas ([#460](https://github.com/fluencelabs/spectrum-ng/issues/460)) ([d1ee629](https://github.com/fluencelabs/spectrum-ng/commit/d1ee62915c979d5591c00cecf8a1fc76abf90c53))

## [0.3.38](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.37...v0.3.38) (2026-11-08)


### Features

* **crd-operator:** bind image clones immediately ([#457](https://github.com/fluencelabs/spectrum-ng/issues/457)) ([9e7670b](https://github.com/fluencelabs/spectrum-ng/commit/9e7670b174ddf99b7d3889074092bb6a8b568df5))

## [0.3.37](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.36...v0.3.37) (2026-11-08)


### Features

* **kubevirt:** live-migrate VMs on node drain ([#449](https://github.com/fluencelabs/spectrum-ng/issues/449)) ([bdebe6e](https://github.com/fluencelabs/spectrum-ng/commit/bdebe6ed5261a64b22931d6a10fa326f2e663037))
* **tetragon:** watch qemu connect/setns/mount/ptrace and kill qemu exec on stage ([#454](https://github.com/fluencelabs/spectrum-ng/issues/454)) ([228ed00](https://github.com/fluencelabs/spectrum-ng/commit/228ed000aa23e8784933ca9ad4364e4521c6156d))


### Bug Fixes

* **storage:** set DRBD verify-alg and Cozystack's network timeouts ([#448](https://github.com/fluencelabs/spectrum-ng/issues/448)) ([fc1bec8](https://github.com/fluencelabs/spectrum-ng/commit/fc1bec8cc70f4f9008edcc39d35abf292511817a))
* **tetragon:** match unpacked event fields in VictoriaLogs rules ([#453](https://github.com/fluencelabs/spectrum-ng/issues/453)) ([c53921d](https://github.com/fluencelabs/spectrum-ng/commit/c53921d167cbb9e11c54330796175ec0c23bd170))
* Update docker.io/envoyproxy/gateway-helm Docker tag to v1.10.0 ([#451](https://github.com/fluencelabs/spectrum-ng/issues/451)) ([971ce7a](https://github.com/fluencelabs/spectrum-ng/commit/971ce7a720532b197a9439977fe4e26b73c8a162))
* Update docker.io/tremolosecurity/kube-oidc-proxy:1.0.13 Docker digest to 829242b ([#456](https://github.com/fluencelabs/spectrum-ng/issues/456)) ([30e1963](https://github.com/fluencelabs/spectrum-ng/commit/30e19634fc822cbd599c8e933bcb31e74a4e1dce))
* Update ghcr.io/prometheus-community/charts/prometheus-node-exporter Docker tag to v5 ([#455](https://github.com/fluencelabs/spectrum-ng/issues/455)) ([f859fcb](https://github.com/fluencelabs/spectrum-ng/commit/f859fcbeeeabfd1865838894c30203df22170caa))

## [0.3.36](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.35...v0.3.36) (2026-11-06)


### Features

* **tetragon:** detect tenant VM escape on stage (observe-only) ([#368](https://github.com/fluencelabs/spectrum-ng/issues/368)) ([87828a7](https://github.com/fluencelabs/spectrum-ng/commit/87828a795052c91b5127b9cf9a1a03ae995d1d9c))


### Bug Fixes

* **crd-operator:** Update lightmare ([#447](https://github.com/fluencelabs/spectrum-ng/issues/447)) ([f3a4f24](https://github.com/fluencelabs/spectrum-ng/commit/f3a4f24eba2a0a3d0ef9e5a4cbd530bf7a49e1a4))
* **storage:** cap LINSTOR thin-pool oversubscription at 1.5x ([#444](https://github.com/fluencelabs/spectrum-ng/issues/444)) ([88bb622](https://github.com/fluencelabs/spectrum-ng/commit/88bb6220f4d5bf7c2be70e8424c79cfb3198e03a))
* Update ghcr.io/prometheus-community/charts/prometheus-operator-crds Docker tag to v33.0.1 ([#446](https://github.com/fluencelabs/spectrum-ng/issues/446)) ([8691f04](https://github.com/fluencelabs/spectrum-ng/commit/8691f04050138bd15aecc4d9874e709af5d0745a))

## [0.3.35](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.34...v0.3.35) (2026-11-05)


### Bug Fixes

* **crd-operator:** admit crd-admission webhook from the node network and kube-ovn join subnet ([#438](https://github.com/fluencelabs/spectrum-ng/issues/438)) ([2de61e3](https://github.com/fluencelabs/spectrum-ng/commit/2de61e3e942215cc276faed947cfcf608f55ea61))
* **crd-operator:** restrict crd-admission webhook to per-cluster kube-apiserver peers ([#437](https://github.com/fluencelabs/spectrum-ng/issues/437)) ([939fe76](https://github.com/fluencelabs/spectrum-ng/commit/939fe76dd52b40c74482521bb4cd95871151706d))
* **kube-ovn:** skip the ARP IP-conflict probe on pod NICs ([#443](https://github.com/fluencelabs/spectrum-ng/issues/443)) ([6ad3f3a](https://github.com/fluencelabs/spectrum-ng/commit/6ad3f3ad08118a193e6afeb74fcd93bc1c47aaf3))
* **netbird:** remove the spent support-rbac-cleanup Job and its netbird-operator-config Kustomization ([#435](https://github.com/fluencelabs/spectrum-ng/issues/435)) ([5aaf70c](https://github.com/fluencelabs/spectrum-ng/commit/5aaf70cdb7771bf398492fe381c1cec3e9abfc6e))
* **storage:** let LINSTOR volumes attach from any node and move to the node using them ([#442](https://github.com/fluencelabs/spectrum-ng/issues/442)) ([0be71e6](https://github.com/fluencelabs/spectrum-ng/commit/0be71e6baa6db3312b7d350c8f83e50fc5f648f7))
* Update docker.io/tremolosecurity/kube-oidc-proxy:1.0.13 Docker digest to 9b7fc72 ([#439](https://github.com/fluencelabs/spectrum-ng/issues/439)) ([626111f](https://github.com/fluencelabs/spectrum-ng/commit/626111ff785e11cb65713c7785ca49b9b742ba3c))
* Update ghcr.io/prometheus-community/charts/kube-state-metrics Docker tag to v9 ([#440](https://github.com/fluencelabs/spectrum-ng/issues/440)) ([3c38a1f](https://github.com/fluencelabs/spectrum-ng/commit/3c38a1fcd9287698adf3de7adac338e710209c80))
* Update ghcr.io/prometheus-community/charts/prometheus-operator-crds Docker tag to v33 ([#441](https://github.com/fluencelabs/spectrum-ng/issues/441)) ([02c7fa0](https://github.com/fluencelabs/spectrum-ng/commit/02c7fa083920954a469ce9f32a09ba424b08d514))

## [0.3.34](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.33...v0.3.34) (2026-11-02)


### Features

* **crd-operator:** enable the crd-admission webhook NetworkPolicy on testnet ([#432](https://github.com/fluencelabs/spectrum-ng/issues/432)) ([c18c800](https://github.com/fluencelabs/spectrum-ng/commit/c18c800e8c262ba01c8acdef6e6fac47aa0f12b8))
* **crd-operator:** scrape crd-admission metrics and alert when the VMI create fence stops protecting ([#433](https://github.com/fluencelabs/spectrum-ng/issues/433)) ([cd66bec](https://github.com/fluencelabs/spectrum-ng/commit/cd66becfa5c91f4bcb6a27290f9422e5316e0a4d))


### Bug Fixes

* **crd-operator:** Update lightmare ([#434](https://github.com/fluencelabs/spectrum-ng/issues/434)) ([98f9493](https://github.com/fluencelabs/spectrum-ng/commit/98f949340f5e2f0a9da3190b66f64e0e8cd8b4ab))
* **netbird:** drop the NetworkRouter env override so operator 0.9.0 can apply its liveness probe ([#428](https://github.com/fluencelabs/spectrum-ng/issues/428)) ([0d524bd](https://github.com/fluencelabs/spectrum-ng/commit/0d524bd327f4b92fddf6e8d43755add83aa9cc0a))
* Update alpine/k8s Docker tag to v1.37.2 ([#431](https://github.com/fluencelabs/spectrum-ng/issues/431)) ([e0c9040](https://github.com/fluencelabs/spectrum-ng/commit/e0c904007269f22c39f4840392e40c90ad77705a))
* Update gcr.io/distroless/static:nonroot Docker digest to 25ac8f0 ([#430](https://github.com/fluencelabs/spectrum-ng/issues/430)) ([198751f](https://github.com/fluencelabs/spectrum-ng/commit/198751fe500d131d3341500a94c511d67b840a93))

## [0.3.33](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.32...v0.3.33) (2026-10-30)


### Features

* **fluence:** enable crd-admission VMI create fence by default ([#415](https://github.com/fluencelabs/spectrum-ng/issues/415)) ([2a96d23](https://github.com/fluencelabs/spectrum-ng/commit/2a96d23c01b7041b45cf04ae1f60ac2f7e728e51))


### Bug Fixes

* **renovate:** type Renovate bumps as fix so release-please releases them ([#427](https://github.com/fluencelabs/spectrum-ng/issues/427)) ([0b84d4c](https://github.com/fluencelabs/spectrum-ng/commit/0b84d4c66cd05f48b31405ef49377655f9e15218))

## [0.3.32](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.31...v0.3.32) (2026-10-27)


### Miscellaneous Chores

* release 0.3.32 ([#411](https://github.com/fluencelabs/spectrum-ng/issues/411)) ([2089ee9](https://github.com/fluencelabs/spectrum-ng/commit/2089ee9c71fc6ad6c9a674774699bd6ada6990ad))

## [0.3.31](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.30...v0.3.31) (2026-10-26)


### Features

* **fluence,kubevirt-cdi:** route CDI imports through a smokescreen egress proxy on every cluster ([#389](https://github.com/fluencelabs/spectrum-ng/issues/389)) ([e443cfc](https://github.com/fluencelabs/spectrum-ng/commit/e443cfc1195b0a9e6338c09fb3699eb7e46e1725))
* **fluence:** label the fluence namespace privileged for crd-operator heap dumps on hostPath ([#385](https://github.com/fluencelabs/spectrum-ng/issues/385)) ([f96891d](https://github.com/fluencelabs/spectrum-ng/commit/f96891de24d4ace18782277b0e11492a95487d73))
* **kube-ovn:** install network-policy-api CRDs and enable AdminNetworkPolicy ([#381](https://github.com/fluencelabs/spectrum-ng/issues/381)) ([979417e](https://github.com/fluencelabs/spectrum-ng/commit/979417ef1ff3f620345c2cac433afde1a73fd135))


### Bug Fixes

* **alloy:** scrape cAdvisor from the kubelet directly so container metrics land again ([#383](https://github.com/fluencelabs/spectrum-ng/issues/383)) ([c88af0b](https://github.com/fluencelabs/spectrum-ng/commit/c88af0b242cfa2a852f357697ba53f72f1cd12fe))
* **cdi:** allow filesystem overhead for checksum scratch ([#395](https://github.com/fluencelabs/spectrum-ng/issues/395)) ([343ad74](https://github.com/fluencelabs/spectrum-ng/commit/343ad745a4936983dfcf3657aaa38218901fb1b6))
* **crd-operator:** set the workspace egress deny list on stage ([#386](https://github.com/fluencelabs/spectrum-ng/issues/386)) ([6402500](https://github.com/fluencelabs/spectrum-ng/commit/6402500830be31bd289accef7cccb347f8ac3270))
* **crd-operator:** share one workspace egress deny list across clusters, extended by NODE_PUBLIC_CIDRS ([#388](https://github.com/fluencelabs/spectrum-ng/issues/388)) ([f36b698](https://github.com/fluencelabs/spectrum-ng/commit/f36b69862f0da4518f43d90dfa1cb10e94a71ea8))
* **fluence:** apply the smokescreen AdminNetworkPolicy after the proxy is up, so Kube-OVN writes its ACL ([#393](https://github.com/fluencelabs/spectrum-ng/issues/393)) ([ae1e637](https://github.com/fluencelabs/spectrum-ng/commit/ae1e63702b1464e8f153c61c94577fb8016c37a4))
* **fluence:** confine golden Image importers in cloudless-images to DNS and the smokescreen proxy ([#394](https://github.com/fluencelabs/spectrum-ng/issues/394)) ([a66e71a](https://github.com/fluencelabs/spectrum-ng/commit/a66e71ac5e5f733e127cd64bfd22200841edc86c))
* **kube-ovn:** run ovs-ovn as Guaranteed with a per-cluster integer CPU count ([#402](https://github.com/fluencelabs/spectrum-ng/issues/402)) ([bc4bc14](https://github.com/fluencelabs/spectrum-ng/commit/bc4bc14e1762a6e0775a2c6ceefc29c67e98c130))

## [0.3.30](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.29...v0.3.30) (2026-10-14)


### Bug Fixes

* **alloy:** tail pod logs per node from files with persisted positions ([#377](https://github.com/fluencelabs/spectrum-ng/issues/377)) ([50b2d5e](https://github.com/fluencelabs/spectrum-ng/commit/50b2d5ea6aba6befa186578157e53cd8bf77cba0))

## [0.3.29](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.28...v0.3.29) (2026-10-14)


### Features

* **alloy:** mask PII in pod logs at ingestion ([#375](https://github.com/fluencelabs/spectrum-ng/issues/375)) ([e280aab](https://github.com/fluencelabs/spectrum-ng/commit/e280aabcf2d1dc50c382505972ae1d79d930fd5e))

## [0.3.28](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.27...v0.3.28) (2026-10-10)


### Bug Fixes

* **kube-ovn:** drop the bcast ARP flood CronJob, fixed upstream in 1.16.10 ([#369](https://github.com/fluencelabs/spectrum-ng/issues/369)) ([41d9fba](https://github.com/fluencelabs/spectrum-ng/commit/41d9fba59d2467f30981fb09f4b1d316403cf1c3))

## [0.3.27](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.26...v0.3.27) (2026-10-10)


### Bug Fixes

* **netbird:** declare the NetworkRouter image so Flux owns it ([#366](https://github.com/fluencelabs/spectrum-ng/issues/366)) ([8919276](https://github.com/fluencelabs/spectrum-ng/commit/8919276d0a415831da76ff71c2ba08543dd1da81))

## [0.3.26](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.25...v0.3.26) (2026-10-10)


### Features

* **ci:** weekly CVE scan of cluster images into a dashboard issue ([#352](https://github.com/fluencelabs/spectrum-ng/issues/352)) ([40ed062](https://github.com/fluencelabs/spectrum-ng/commit/40ed062c40b3b510673cff40619e303eecf66ab0))


### Bug Fixes

* **alloy-operator:** bump to 0.8.0 for CVE fixes, Alloy v1.9.2 to v1.20.0 ([#362](https://github.com/fluencelabs/spectrum-ng/issues/362)) ([b1fab93](https://github.com/fluencelabs/spectrum-ng/commit/b1fab9331f985db84918d6a00e4a9930e68c6f23))
* **ci:** CVE alert ignores image tags, so a bump does not re-announce CVEs ([#360](https://github.com/fluencelabs/spectrum-ng/issues/360)) ([a09df12](https://github.com/fluencelabs/spectrum-ng/commit/a09df124b1300d11682252c878f03e8e96a2a177))
* **ci:** CVE scan setup and first-run alert ([#354](https://github.com/fluencelabs/spectrum-ng/issues/354)) ([7c6734e](https://github.com/fluencelabs/spectrum-ng/commit/7c6734e16201989c64bd54e9988641f583655c12))
* **ci:** scan only images that run; keep a failed image's CVEs on the dashboard ([#364](https://github.com/fluencelabs/spectrum-ng/issues/364)) ([dc50d58](https://github.com/fluencelabs/spectrum-ng/commit/dc50d58647244d61b30575c3b5f37a590bb3adf4))
* **external-dns:** bump chart to 1.23.0 (app v0.23.0) for CVE fixes ([#356](https://github.com/fluencelabs/spectrum-ng/issues/356)) ([00d857a](https://github.com/fluencelabs/spectrum-ng/commit/00d857aa413ac7f024d188c5b06db42f3b1614ab))
* **grafana-operator:** bump to 5.25.0 for CVE fixes, pin Grafana 11.3.0 ([#357](https://github.com/fluencelabs/spectrum-ng/issues/357)) ([3aa84fc](https://github.com/fluencelabs/spectrum-ng/commit/3aa84fc4faaf0ebeb7fe9d5e251606be0838b02a))
* **grafana:** upgrade Grafana 11.3.0 to 13.1.3 for CVE fixes ([#358](https://github.com/fluencelabs/spectrum-ng/issues/358)) ([8e2d883](https://github.com/fluencelabs/spectrum-ng/commit/8e2d8833f69cb548976c2a333214b97715ef7bd1))
* **kube-ovn:** bump to v1.16.12 ([#363](https://github.com/fluencelabs/spectrum-ng/issues/363)) ([fafbaa9](https://github.com/fluencelabs/spectrum-ng/commit/fafbaa905bee223d8ecb560bc1525c33ff707017))
* **netbird:** run the NetworkRouter on 0.80.0 with update settings unlocked ([#361](https://github.com/fluencelabs/spectrum-ng/issues/361)) ([0149845](https://github.com/fluencelabs/spectrum-ng/commit/0149845c101cb0110f370f41f843d947977910b5))
* **vm-operator:** bump to 0.68.1 (operator v0.75.0), migrate VLogs to VLSingle ([#359](https://github.com/fluencelabs/spectrum-ng/issues/359)) ([8b9c658](https://github.com/fluencelabs/spectrum-ng/commit/8b9c6586c2ba72c795cff9840aa3633482979be4))

## [0.3.25](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.24...v0.3.25) (2026-10-10)


### Features

* **oidc:** move Grafana and kube-oidc-proxy to authentik.networking.infrahub.fluence ([#350](https://github.com/fluencelabs/spectrum-ng/issues/350)) ([79921de](https://github.com/fluencelabs/spectrum-ng/commit/79921deb97634b352ce752a674b433930384aa92))

## [0.3.24](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.23...v0.3.24) (2026-10-09)


### Features

* **netbird:** crd-api on the mesh for stage and testnet only, in its own group ([#347](https://github.com/fluencelabs/spectrum-ng/issues/347)) ([5307674](https://github.com/fluencelabs/spectrum-ng/commit/53076748db185babaa00e78e845238184c192134))
* **netbird:** reach crd-api over the mesh with TLS and no JWT; drop crd-api-open ([#345](https://github.com/fluencelabs/spectrum-ng/issues/345)) ([727da0b](https://github.com/fluencelabs/spectrum-ng/commit/727da0bbc8471f7f94a73cbaba5871e583e450ca))

## [0.3.23](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.22...v0.3.23) (2026-10-09)


### Bug Fixes

* **mesh:** drop commonName from the mesh leaf certs ([#343](https://github.com/fluencelabs/spectrum-ng/issues/343)) ([b266403](https://github.com/fluencelabs/spectrum-ng/commit/b2664034833e1f13a8d4dad2cd2997755b5c4046))

## [0.3.22](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.21...v0.3.22) (2026-10-09)


### Features

* **netbird:** one mesh path for every network: NetworkRouter/NetworkResource ([#341](https://github.com/fluencelabs/spectrum-ng/issues/341)) ([05a41c6](https://github.com/fluencelabs/spectrum-ng/commit/05a41c69447a863192c5d559b00315731cdfddac))

## [0.3.21](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.20...v0.3.21) (2026-10-09)


### Bug Fixes

* **netbird:** keep the NetworkRouter on client 0.72.4 and out of Renovate ([#339](https://github.com/fluencelabs/spectrum-ng/issues/339)) ([753a4a1](https://github.com/fluencelabs/spectrum-ng/commit/753a4a1058646f584a893f10116b52d1cf5536c0))

## [0.3.20](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.19...v0.3.20) (2026-10-09)


### Features

* **netbird:** drop the v1 mesh path on stage ([#337](https://github.com/fluencelabs/spectrum-ng/issues/337)) ([d212f2a](https://github.com/fluencelabs/spectrum-ng/commit/d212f2a72c81d9a928092c4987f8873a4ccca121))
* **netbird:** publish grafana and kube-oidc-proxy through NetworkRouter/NetworkResource on stage ([#334](https://github.com/fluencelabs/spectrum-ng/issues/334)) ([93d3f6c](https://github.com/fluencelabs/spectrum-ng/commit/93d3f6c635f13eaefb756f673009ba6d8b9db32d))


### Bug Fixes

* **grafana:** escape the stage root_url variables from the root ks substitution ([#338](https://github.com/fluencelabs/spectrum-ng/issues/338)) ([e583004](https://github.com/fluencelabs/spectrum-ng/commit/e58300462b389617e97bcf358ced3852cfc56ec0))

## [0.3.19](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.18...v0.3.19) (2026-10-08)


### Bug Fixes

* **netbird:** keep the group's network resources when netbird-setup adds router peers ([#332](https://github.com/fluencelabs/spectrum-ng/issues/332)) ([26aa684](https://github.com/fluencelabs/spectrum-ng/commit/26aa684e488a31883a781588578cd55f18192027))

## [0.3.18](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.17...v0.3.18) (2026-10-08)


### Features

* **netbird:** dev is the only NetBird access group (support renamed, devops dropped) ([#330](https://github.com/fluencelabs/spectrum-ng/issues/330)) ([099c9f2](https://github.com/fluencelabs/spectrum-ng/commit/099c9f2f78c4c6cedcfad9916b47ffef58908831))


### Bug Fixes

* **netbird:** stop creating legacy service-CIDR routes in netbird-setup ([#328](https://github.com/fluencelabs/spectrum-ng/issues/328)) ([010086c](https://github.com/fluencelabs/spectrum-ng/commit/010086cce75167de3f0a4a2bb3f08247db53fbcf))

## [0.3.17](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.16...v0.3.17) (2026-10-08)


### Features

* **kube-oidc-proxy:** gate cluster access on spectrum-admins / spectrum-users ([#326](https://github.com/fluencelabs/spectrum-ng/issues/326)) ([cea1f2c](https://github.com/fluencelabs/spectrum-ng/commit/cea1f2cc26cce7bc0428ce3c659aeee0f46fd9ab))
* **netbird:** move sidecars to SidecarProfile, clean up legacy NetBird leftovers ([#231](https://github.com/fluencelabs/spectrum-ng/issues/231)) ([e83ca1b](https://github.com/fluencelabs/spectrum-ng/commit/e83ca1b713d0dfda6cbdf3f549b40308aacc625a))
* **piraeus-operator:** alert when a LINSTOR storage pool runs low on space ([#324](https://github.com/fluencelabs/spectrum-ng/issues/324)) ([154bb3a](https://github.com/fluencelabs/spectrum-ng/commit/154bb3a3fbd785af987601214dec0c73f89a3c29))

## [0.3.16](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.15...v0.3.16) (2026-10-05)


### Bug Fixes

* **piraeus-operator:** stop LinstorErrorReportStorm firing on controller reschedule ([#322](https://github.com/fluencelabs/spectrum-ng/issues/322)) ([1d7eb3b](https://github.com/fluencelabs/spectrum-ng/commit/1d7eb3b86aec106cccf6fc735325cffe40679c92))

## [0.3.15](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.14...v0.3.15) (2026-10-05)


### Features

* **storage:** run the mainnet LINSTOR satellite on a Talos-owned storage VLAN ([#319](https://github.com/fluencelabs/spectrum-ng/issues/319)) ([c0e435d](https://github.com/fluencelabs/spectrum-ng/commit/c0e435d1f0c2d4a018e49f0bc737f9b8e21a5602))

## [0.3.14](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.13...v0.3.14) (2026-10-05)


### Features

* **storage:** run the stage LINSTOR satellite on a Talos-owned storage VLAN ([#311](https://github.com/fluencelabs/spectrum-ng/issues/311)) ([07dae40](https://github.com/fluencelabs/spectrum-ng/commit/07dae404f7263f6ffb25d8da91239f3fece0f1f6))

## [0.3.13](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.12...v0.3.13) (2026-09-30)


### Features

* **flux:** pin the spectrum version in the cluster instead of git ([#312](https://github.com/fluencelabs/spectrum-ng/issues/312)) ([a2ef669](https://github.com/fluencelabs/spectrum-ng/commit/a2ef669b78c6b785c1ea8fec0644901d9becef11))

## [0.3.12](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.11...v0.3.12) (2026-09-30)


### Bug Fixes

* **flux:** keep the spectrum GitRepository when its manifest leaves the repo ([#307](https://github.com/fluencelabs/spectrum-ng/issues/307)) ([225693e](https://github.com/fluencelabs/spectrum-ng/commit/225693e24d250c743a3a265828cde6aec5949a57))

## [0.3.11](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.10...v0.3.11) (2026-09-30)


### Bug Fixes

* **cdi:** CDI 1.66.0 -&gt; 1.66.1, drop the importer pin to 1.64.0 ([#305](https://github.com/fluencelabs/spectrum-ng/issues/305)) ([f0679ad](https://github.com/fluencelabs/spectrum-ng/commit/f0679ad725d402be3ee1cc617f65ab0509319e98))

## [0.3.10](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.9...v0.3.10) (2026-09-29)


### Features

* **storage:** register the satellite storage NetInterface with linstor-nic-sync on stage ([#300](https://github.com/fluencelabs/spectrum-ng/issues/300)) ([4d8fa20](https://github.com/fluencelabs/spectrum-ng/commit/4d8fa2090bb2661258b5c3797cf8e131d88991d4))


### Bug Fixes

* **storage,crd-operator:** take the registry pull secret name from REGISTRY_PULL_SECRET ([#303](https://github.com/fluencelabs/spectrum-ng/issues/303)) ([7bd1655](https://github.com/fluencelabs/spectrum-ng/commit/7bd16554680660774a7537fe6cc49e94e00a1e96))
* **storage:** give the nic-sync sidecar a pull secret for containers.cloudless.dev ([#302](https://github.com/fluencelabs/spectrum-ng/issues/302)) ([e99d49b](https://github.com/fluencelabs/spectrum-ng/commit/e99d49bd6e3cdb463d66aadd858a0ecaadb4df68))

## [0.3.9](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.8...v0.3.9) (2026-09-28)


### Features

* **observability:** alert on DRBD suspended I/O, lost replication, and dead kube-ovn control plane ([#294](https://github.com/fluencelabs/spectrum-ng/issues/294)) ([916f857](https://github.com/fluencelabs/spectrum-ng/commit/916f857a2f1562ad85ee469659f3c9d4f7c129ef))


### Bug Fixes

* **kube-ovn:** keep NB bcast_arp_nd_req_flood=true so OVN answers ARP for SNAT EIPs ([#296](https://github.com/fluencelabs/spectrum-ng/issues/296)) ([a46bc5a](https://github.com/fluencelabs/spectrum-ng/commit/a46bc5afcf6a53975bcf0cd1574a8b34c731a7d7))
* **kube-ovn:** raise ovs-ovn memory limit to 3Gi ([#298](https://github.com/fluencelabs/spectrum-ng/issues/298)) ([894194d](https://github.com/fluencelabs/spectrum-ng/commit/894194dca8d42904f19258c668c74ea327d56e40))

## [0.3.8](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.7...v0.3.8) (2026-09-28)


### Bug Fixes

* **storage:** keep LVM on the satellites away from kubelet loop devices ([#291](https://github.com/fluencelabs/spectrum-ng/issues/291)) ([f0c4925](https://github.com/fluencelabs/spectrum-ng/commit/f0c49257dba8dd6b63ced488ac32598ed3999de1))

## [0.3.7](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.6...v0.3.7) (2026-09-28)


### Bug Fixes

* **crd-operator:** pull the chart from containers.cloudless.dev and bump to the 2026-09-28 release ([#244](https://github.com/fluencelabs/spectrum-ng/issues/244)) ([8208db6](https://github.com/fluencelabs/spectrum-ng/commit/8208db6e3a6a8af3fbd16c5121d3ace81f911445))
* **grafana:** reload TLS cert on cert-manager rotation ([#289](https://github.com/fluencelabs/spectrum-ng/issues/289)) ([b6f84d7](https://github.com/fluencelabs/spectrum-ng/commit/b6f84d75a655f9e3da92bc3ad62639c965bddee6))
* **netbird-token-rotate:** tell an unreachable API apart from a dead PAT ([#280](https://github.com/fluencelabs/spectrum-ng/issues/280)) ([b6269c6](https://github.com/fluencelabs/spectrum-ng/commit/b6269c64615ec340b76977f1aa2dac2ca3570568))

## [0.3.6](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.5...v0.3.6) (2026-09-12)


### Bug Fixes

* **kube-ovn:** drop TenantVmEgressAsymmetry, add TenantVmIngressBitrateHigh ([#274](https://github.com/fluencelabs/spectrum-ng/issues/274)) ([8cd5d6f](https://github.com/fluencelabs/spectrum-ng/commit/8cd5d6fe031c0fabfff71f9ecc75f802848e187c))

## [0.3.5](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.4...v0.3.5) (2026-09-12)


### Features

* **kube-ovn:** flow probes on stage — eBPF on VM veths into goflow2, port-aware abuse signals ([#270](https://github.com/fluencelabs/spectrum-ng/issues/270)) ([7910fb6](https://github.com/fluencelabs/spectrum-ng/commit/7910fb63ad55ba9e48f5896c619d1c5eb075cd7a))


### Bug Fixes

* **kube-ovn:** TenantVmEgressAsymmetry is info, not warning — alone it cannot tell spam from seeding ([37b72a6](https://github.com/fluencelabs/spectrum-ng/commit/37b72a6a8b02aefd7742bcd50cec9def159cac72))
* **kube-ovn:** TenantVmEgressAsymmetry is info, not warning ([#271](https://github.com/fluencelabs/spectrum-ng/issues/271)) ([37b72a6](https://github.com/fluencelabs/spectrum-ng/commit/37b72a6a8b02aefd7742bcd50cec9def159cac72))

## [0.3.4](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.3...v0.3.4) (2026-09-12)


### Features

* **storage:** storage-observability detectors + fix drbd scrape wiring ([#267](https://github.com/fluencelabs/spectrum-ng/issues/267)) ([3a4aa64](https://github.com/fluencelabs/spectrum-ng/commit/3a4aa6408241ebe29923aae45e6dff7c45296467))


### Bug Fixes

* **cdi:** stop cdis CRD flapping between flux and cdi-operator ([#269](https://github.com/fluencelabs/spectrum-ng/issues/269)) ([00f9fec](https://github.com/fluencelabs/spectrum-ng/commit/00f9fec12ae7cfaaa470cab2e75d80ef89e424cb))

## [0.3.3](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.2...v0.3.3) (2026-09-11)


### Bug Fixes

* **kube-ovn:** drop TenantVmInventoryMissing — it is noise on a tenantless cluster ([9d2d87e](https://github.com/fluencelabs/spectrum-ng/commit/9d2d87e161e01e7ea98269460f76fd6be566f4f9))
* **kube-ovn:** drop TenantVmInventoryMissing — noise on a tenantless cluster ([#265](https://github.com/fluencelabs/spectrum-ng/issues/265)) ([9d2d87e](https://github.com/fluencelabs/spectrum-ng/commit/9d2d87e161e01e7ea98269460f76fd6be566f4f9))

## [0.3.2](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.1...v0.3.2) (2026-09-11)


### Features

* **kube-ovn:** per-VM abuse signals, and repair of alerts that could never fire ([#251](https://github.com/fluencelabs/spectrum-ng/issues/251)) ([06b9a9d](https://github.com/fluencelabs/spectrum-ng/commit/06b9a9dda3141aedad53211c7c192ad8f36ac61e))


### Bug Fixes

* **crd-operator:** split WARN from ERROR in crd log alerts and raise the WARN threshold ([#253](https://github.com/fluencelabs/spectrum-ng/issues/253)) ([df5ef32](https://github.com/fluencelabs/spectrum-ng/commit/df5ef321633f6dd50ddb8da0956c597d946bf672))
* **kube-ovn:** give kube-ovn-monitor hostPID too ([#261](https://github.com/fluencelabs/spectrum-ng/issues/261)) ([dca6b5d](https://github.com/fluencelabs/spectrum-ng/commit/dca6b5de8bcc268b0be604cb2049871284e5d193))
* **kube-ovn:** give ovn-central hostPID so its pidfile means something ([#263](https://github.com/fluencelabs/spectrum-ng/issues/263)) ([aba615c](https://github.com/fluencelabs/spectrum-ng/commit/aba615c3e07eaeda00994e748fa698b196639bf9))
* **kube-ovn:** give the pinger hostPID so its health checks can see the daemons ([#258](https://github.com/fluencelabs/spectrum-ng/issues/258)) ([93aef01](https://github.com/fluencelabs/spectrum-ng/commit/93aef013b8baa3669198799d8c8725670de28a5a))
* **kube-ovn:** remove TenantVmCannotResolveDns — it alerts on documented behaviour ([#254](https://github.com/fluencelabs/spectrum-ng/issues/254)) ([3107b1f](https://github.com/fluencelabs/spectrum-ng/commit/3107b1f5b42c4732ed581bbe4eddd36ec3d3dd51))
* **kube-ovn:** restore the datapath alerts — the metrics were never gone ([#260](https://github.com/fluencelabs/spectrum-ng/issues/260)) ([16532e1](https://github.com/fluencelabs/spectrum-ng/commit/16532e185cdde1fbd3613230954f19bb408e6501))
* **kubevirt:** disable serial console logging cluster-wide ([#257](https://github.com/fluencelabs/spectrum-ng/issues/257)) ([107b1a7](https://github.com/fluencelabs/spectrum-ng/commit/107b1a7b0602cae4754d53ccb974e74d7c7e6ea4))
* **netbird:** expire finished token-rotate jobs instead of keeping corpses ([#264](https://github.com/fluencelabs/spectrum-ng/issues/264)) ([513ea85](https://github.com/fluencelabs/spectrum-ng/commit/513ea85db0ed7ed0916ea1ccd839300e9cf39a08))
* **observability:** scrape kube-state-metrics once, with honest labels ([#262](https://github.com/fluencelabs/spectrum-ng/issues/262)) ([26f823d](https://github.com/fluencelabs/spectrum-ng/commit/26f823de9468cf56040a64e3987c4d6d5a85ee8a))
* **observability:** stop collecting tenant VM guest consoles ([#255](https://github.com/fluencelabs/spectrum-ng/issues/255)) ([7d4ec29](https://github.com/fluencelabs/spectrum-ng/commit/7d4ec295eb8869ce56c8754812c5839fff148219))

## [0.3.1](https://github.com/fluencelabs/spectrum-ng/compare/v0.3.0...v0.3.1) (2026-09-11)


### Features

* **kubevirt:** register the managedtap network binding plugin ([#248](https://github.com/fluencelabs/spectrum-ng/issues/248)) ([81ba54d](https://github.com/fluencelabs/spectrum-ng/commit/81ba54d02b5fd2fdcb11e3506ed48327b2894855))

## [0.3.0](https://github.com/fluencelabs/spectrum-ng/compare/v0.2.4...v0.3.0) (2026-09-03)


### ⚠ BREAKING CHANGES

* **crd-operator:** bump lightmare components to the 2026-09-03 release ([#242](https://github.com/fluencelabs/spectrum-ng/issues/242))

### Bug Fixes

* **crd-operator:** bump lightmare components to the 2026-09-03 release ([#242](https://github.com/fluencelabs/spectrum-ng/issues/242)) ([3a36426](https://github.com/fluencelabs/spectrum-ng/commit/3a3642666f271a973202f4ad8acd0e0219529f2d))

## [0.2.4](https://github.com/fluencelabs/spectrum-ng/compare/v0.2.3...v0.2.4) (2026-08-28)


### Bug Fixes

* **crd-operator:** let Flux deliver CRD changes instead of leaving them to a hand-run apply ([#236](https://github.com/fluencelabs/spectrum-ng/issues/236)) ([15cc429](https://github.com/fluencelabs/spectrum-ng/commit/15cc429911085e97023b7b371491b40ba757ba3e))

## [0.2.3](https://github.com/fluencelabs/spectrum-ng/compare/v0.2.2...v0.2.3) (2026-08-26)


### Features

* **kube-ovn:** add OVN_TUNNEL_IFACE and SERVICE_CIDR, apply chart CRDs on upgrade ([#199](https://github.com/fluencelabs/spectrum-ng/issues/199)) ([0ccfc6c](https://github.com/fluencelabs/spectrum-ng/commit/0ccfc6cc18860b4a8973fc88c11262c98fd2095e))
* **observability:** alert when a VPC cannot attach to the egress fabric ([#217](https://github.com/fluencelabs/spectrum-ng/issues/217)) ([c110a4a](https://github.com/fluencelabs/spectrum-ng/commit/c110a4aef52e0353316d5379a1bb8e6cc090a169))
* **observability:** alert when tenant VMs cannot resolve DNS ([#218](https://github.com/fluencelabs/spectrum-ng/issues/218)) ([9e5ba85](https://github.com/fluencelabs/spectrum-ng/commit/9e5ba856a05a1772670c3e5316a8e2ea39c562d8))
* **observability:** alert when the OIDC layer is down or a mesh workload lost its NetBird sidecar ([#213](https://github.com/fluencelabs/spectrum-ng/issues/213)) ([9b7dddb](https://github.com/fluencelabs/spectrum-ng/commit/9b7dddb5c8aeb25e26adfbe5c98264b67e701449))
* **storage:** remove linstor Subnet and NAD from flux overlays ([#202](https://github.com/fluencelabs/spectrum-ng/issues/202)) ([40e16eb](https://github.com/fluencelabs/spectrum-ng/commit/40e16ebb1618f5a2e0dd84bb0b0a1b2569dd4be8))
* **storage:** scrape drbd-reactor and alert on DRBD quorum and connection loss ([#207](https://github.com/fluencelabs/spectrum-ng/issues/207)) ([c13f87c](https://github.com/fluencelabs/spectrum-ng/commit/c13f87c77ff6aa2c0f29d573d8730001333b699b))


### Bug Fixes

* **cdi:** pin the importer back to 1.64.0 — 1.65/1.66 cannot write 4K block devices ([#227](https://github.com/fluencelabs/spectrum-ng/issues/227)) ([bdd2309](https://github.com/fluencelabs/spectrum-ng/commit/bdd2309081f8c53f5c1803571d02ca84be51f557))
* **flux:** pair the operator's hostNetwork with a Recreate strategy ([#201](https://github.com/fluencelabs/spectrum-ng/issues/201)) ([f4ccbfe](https://github.com/fluencelabs/spectrum-ng/commit/f4ccbfec00fd7f5492f37b7ef0c1b082011ea7c6))
* **ingress:** pin the Envoy LoadBalancer external address ([#196](https://github.com/fluencelabs/spectrum-ng/issues/196)) ([d9bc726](https://github.com/fluencelabs/spectrum-ng/commit/d9bc726b2e1da72f5f313f340e710867b00c3dfe))
* **kube-ovn:** stop InconsistentPortBindings firing on completed setup Jobs ([#228](https://github.com/fluencelabs/spectrum-ng/issues/228)) ([0e89dd3](https://github.com/fluencelabs/spectrum-ng/commit/0e89dd3e41e1f6e79c7cb9c758ccc9e550cbda6c))
* **kubevirt:** CDI 1.65.0 -&gt; 1.66.0 to fix imports into 4k block devices ([#226](https://github.com/fluencelabs/spectrum-ng/issues/226)) ([5c5fd88](https://github.com/fluencelabs/spectrum-ng/commit/5c5fd88714d5cf625a745ccfca328e9b87972abe))
* **netbird:** make missed sidecar injection impossible instead of silent ([#229](https://github.com/fluencelabs/spectrum-ng/issues/229)) ([bd2b863](https://github.com/fluencelabs/spectrum-ng/commit/bd2b863058b2259dbea746304bbd0b58664bf4d2))
* **netbird:** scope PAT rotation to the cluster's own tokens, and stop leaking the PAT into an annotation ([#224](https://github.com/fluencelabs/spectrum-ng/issues/224)) ([f372eec](https://github.com/fluencelabs/spectrum-ng/commit/f372eec421c25384444508495693c6a39d302bf2))
* **netbird:** strip the leaked PAT annotation on every run, not only when rotating ([#225](https://github.com/fluencelabs/spectrum-ng/issues/225)) ([ae9d44c](https://github.com/fluencelabs/spectrum-ng/commit/ae9d44c244c9939ffa82b8e0e04c2063b2bb7f36))
* **observability:** put the crd-operator vlogs filters in expr — they were alerting on INFO logs ([#216](https://github.com/fluencelabs/spectrum-ng/issues/216)) ([a0012c3](https://github.com/fluencelabs/spectrum-ng/commit/a0012c3365e9e6a899f560e76f378bbb0d81db1c))
* **observability:** put the OIDC vlogs filter in expr — params.query is never applied ([#215](https://github.com/fluencelabs/spectrum-ng/issues/215)) ([89dceb8](https://github.com/fluencelabs/spectrum-ng/commit/89dceb8d47f9f622934bf510549888a4e993cea3))
* **observability:** restore cluster-wide rule discovery for both vmalert instances ([#210](https://github.com/fluencelabs/spectrum-ng/issues/210)) ([b20a7e6](https://github.com/fluencelabs/spectrum-ng/commit/b20a7e6462ab01c2047203fc8a1bf38dc6283042))
* **observability:** scope the egress guest-log alert per VM, bound vlogs disk ([#232](https://github.com/fluencelabs/spectrum-ng/issues/232)) ([ccd9f5d](https://github.com/fluencelabs/spectrum-ng/commit/ccd9f5d91c721390b93099915c235a706a4c564a))
* **observability:** scope the OIDC vlogs alert to a time window so it stops firing on old logs ([#214](https://github.com/fluencelabs/spectrum-ng/issues/214)) ([0fc63ea](https://github.com/fluencelabs/spectrum-ng/commit/0fc63ea37caaa961bd3e53526dc68ea97a1f8ae1))
* **observability:** split PromQL readiness rules out of the vlogs-labelled VMRule ([#211](https://github.com/fluencelabs/spectrum-ng/issues/211)) ([61f0621](https://github.com/fluencelabs/spectrum-ng/commit/61f06211dc523b713ddda247d37d35cd1e10a1d3))
* **observability:** stop the metrics vmalert from evaluating vlogs rules ([#209](https://github.com/fluencelabs/spectrum-ng/issues/209)) ([1db93ce](https://github.com/fluencelabs/spectrum-ng/commit/1db93ced90906bde38732ac6cfe52446e662b2d8))
* **storage:** scrape drbd-reactor through a Service so the DRBD alerts get data ([#208](https://github.com/fluencelabs/spectrum-ng/issues/208)) ([f3d4b4b](https://github.com/fluencelabs/spectrum-ng/commit/f3d4b4b9f7e6b3d97772a6bc52d28e3b188c53a4))

## [0.2.2](https://github.com/fluencelabs/spectrum-ng/compare/v0.2.1...v0.2.2) (2026-07-31)


### Features

* **storage:** point DRBD replication at the storage network on mainnet ([#190](https://github.com/fluencelabs/spectrum-ng/issues/190)) ([d35f16b](https://github.com/fluencelabs/spectrum-ng/commit/d35f16be134616c9f8dae8869028781d53779bbf))


### Bug Fixes

* **flux:** declare spec.kustomize on the GitOps FluxInstance to match bootstrap ([#189](https://github.com/fluencelabs/spectrum-ng/issues/189)) ([c67c8fa](https://github.com/fluencelabs/spectrum-ng/commit/c67c8fa3047a2603a0e11a5dc623eaaa6e03a11a))

## [0.2.1](https://github.com/fluencelabs/spectrum-ng/compare/v0.2.0...v0.2.1) (2026-07-31)


### Features

* **storage:** attach LINSTOR satellites to the storage network on mainnet and testnet ([#185](https://github.com/fluencelabs/spectrum-ng/issues/185)) ([ec3e3e2](https://github.com/fluencelabs/spectrum-ng/commit/ec3e3e28c0c266440178e8ce39ebdf0a9b000cb8))
* **storage:** point DRBD replication at the storage network on testnet ([#188](https://github.com/fluencelabs/spectrum-ng/issues/188)) ([84c9d50](https://github.com/fluencelabs/spectrum-ng/commit/84c9d5095300fee3f6b6b23b608d7cd7c97cecc3))
* **storage:** set the LINSTOR subnet MTU on mainnet and testnet ([#187](https://github.com/fluencelabs/spectrum-ng/issues/187)) ([4c9ec12](https://github.com/fluencelabs/spectrum-ng/commit/4c9ec128bf0383863e41752c3e3aabd90e44ab56))


### Bug Fixes

* **flux:** make the artifact store reachable across nodes, not just on source-controller's own ([#183](https://github.com/fluencelabs/spectrum-ng/issues/183)) ([148098f](https://github.com/fluencelabs/spectrum-ng/commit/148098f13ffc8a14926829754a16238bdbd91e4a))
* **observability:** ProviderNetworkNodeNotReady never fires — missing kube_customresource_ prefix ([#184](https://github.com/fluencelabs/spectrum-ng/issues/184)) ([fb3b772](https://github.com/fluencelabs/spectrum-ng/commit/fb3b772117cadb6c6335b0cd666767765a32c439))

## [0.2.0](https://github.com/fluencelabs/spectrum-ng/compare/v0.1.10...v0.2.0) (2026-07-30)


### ⚠ BREAKING CHANGES

* Migrate to crd operator ([#105](https://github.com/fluencelabs/spectrum-ng/issues/105))

### Features

* add crd readiness metrics/alets ([#134](https://github.com/fluencelabs/spectrum-ng/issues/134)) ([9572986](https://github.com/fluencelabs/spectrum-ng/commit/9572986b0e6d48472485172ddb375e8b50e97e47))
* add netbird operator stack for cluster mesh networking ([#128](https://github.com/fluencelabs/spectrum-ng/issues/128)) ([9d7e34a](https://github.com/fluencelabs/spectrum-ng/commit/9d7e34a8976daa465d5f61ed411921539c871831))
* **crd-operator:** upgrade to 2026-06-16 release + expose vm-api via gateway ([#136](https://github.com/fluencelabs/spectrum-ng/issues/136)) ([d36039a](https://github.com/fluencelabs/spectrum-ng/commit/d36039ac9c1e24e1d859aad75b660c85a1bfd856))
* **egress:** parameterize external-VPC egress per cluster ([#158](https://github.com/fluencelabs/spectrum-ng/issues/158)) ([606593b](https://github.com/fluencelabs/spectrum-ng/commit/606593b167e8951e47fee420fe5cf1716e64645f))
* Grafana OIDC login via Authentik ([#140](https://github.com/fluencelabs/spectrum-ng/issues/140)) ([b33e8bd](https://github.com/fluencelabs/spectrum-ng/commit/b33e8bd79cab01e21d4dcc8c96fec69c4d35c50a))
* Grafana OIDC token/userinfo over mesh-only authentik.infra ([#142](https://github.com/fluencelabs/spectrum-ng/issues/142)) ([5dbc165](https://github.com/fluencelabs/spectrum-ng/commit/5dbc16533dadbdc372f55c4bfe835e05bdf70aa3))
* **ingress:** read CLOUDFLARE_TOKEN from the Secret, not the ConfigMap ([#176](https://github.com/fluencelabs/spectrum-ng/issues/176)) ([de04bfe](https://github.com/fluencelabs/spectrum-ng/commit/de04bfeca24846394a0a81bfeeea231e311036bc))
* **ingress:** set resources for external-dns-cloudflare ([#169](https://github.com/fluencelabs/spectrum-ng/issues/169)) ([58e2fe9](https://github.com/fluencelabs/spectrum-ng/commit/58e2fe94c45599ecc56a93d285a1a63d37eda54d))
* kube-oidc-proxy — OIDC kubectl access to beam over mesh (Authentik) ([#145](https://github.com/fluencelabs/spectrum-ng/issues/145)) ([4510dab](https://github.com/fluencelabs/spectrum-ng/commit/4510dab2d81bc34fdf273fcfb4c789d017f26faf))
* **kubevirt:** enable VolumesUpdateStrategy + VolumeMigration gates ([#141](https://github.com/fluencelabs/spectrum-ng/issues/141)) ([131c583](https://github.com/fluencelabs/spectrum-ng/commit/131c583032d768532158393731cca10860424c68))
* Migrate to crd operator ([#105](https://github.com/fluencelabs/spectrum-ng/issues/105)) ([774d17a](https://github.com/fluencelabs/spectrum-ng/commit/774d17a7efa12437f23a8a87de7e0ee9a01e4704))
* **netbird:** upgrade operator to v0.6.0 (OCI chart) + inline routing-peer CR ([#146](https://github.com/fluencelabs/spectrum-ng/issues/146)) ([4bda518](https://github.com/fluencelabs/spectrum-ng/commit/4bda51808cb10ad19bed93623eefcc9319f33c1e))
* **networking:** deploy NetBird on testnet and mainnet so Grafana mesh OIDC works on all clusters ([#144](https://github.com/fluencelabs/spectrum-ng/issues/144)) ([bdce6ce](https://github.com/fluencelabs/spectrum-ng/commit/bdce6ce0e703744c828d8ae3753580d832674879))
* **observability:** alert when a ProviderNetwork is not ready on a node ([#179](https://github.com/fluencelabs/spectrum-ng/issues/179)) ([5c0f9ad](https://github.com/fluencelabs/spectrum-ng/commit/5c0f9ad1443ee3aeb92c012871aadc1772c822b1))
* remove kubevirt VMI alerts ([#138](https://github.com/fluencelabs/spectrum-ng/issues/138)) ([8475683](https://github.com/fluencelabs/spectrum-ng/commit/84756831b23bd4b2e68c10363c651d3594aec8df))
* **storage:** declare PrefNic for the stage LINSTOR satellite ([#172](https://github.com/fluencelabs/spectrum-ng/issues/172)) ([85076e7](https://github.com/fluencelabs/spectrum-ng/commit/85076e763f65853ffd0459c69d9e63d4ac584556))
* **storage:** dedicated LINSTOR network on stage, parameterize its CIDR ([#168](https://github.com/fluencelabs/spectrum-ng/issues/168)) ([65988bf](https://github.com/fluencelabs/spectrum-ng/commit/65988bff2524a4aa61af374d51242e95fc1bd535))
* **storage:** set the LINSTOR subnet MTU from STORAGE_MTU ([#174](https://github.com/fluencelabs/spectrum-ng/issues/174)) ([7425a56](https://github.com/fluencelabs/spectrum-ng/commit/7425a56d68823d24ec39f3b56a95435573160d14))


### Bug Fixes

* add grafana http router ([9553003](https://github.com/fluencelabs/spectrum-ng/commit/955300360fc84f0a0844d78f59555e531250d682))
* add grafana http router ([#114](https://github.com/fluencelabs/spectrum-ng/issues/114)) ([48785ca](https://github.com/fluencelabs/spectrum-ng/commit/48785ca65deb43ce162f7a1cca0e53da822e0050))
* add observability on stage ([#113](https://github.com/fluencelabs/spectrum-ng/issues/113)) ([b2a364c](https://github.com/fluencelabs/spectrum-ng/commit/b2a364c840b648b8386f24f7fb5ca9b186d31fb7))
* added a crd alerts ([#111](https://github.com/fluencelabs/spectrum-ng/issues/111)) ([482a69d](https://github.com/fluencelabs/spectrum-ng/commit/482a69da07cd8d419591e8878e722a6cf316edaf))
* crd condition metrics corrections ([#137](https://github.com/fluencelabs/spectrum-ng/issues/137)) ([927d997](https://github.com/fluencelabs/spectrum-ng/commit/927d9972e89e2c0665816a7f5f94275852021ad7))
* crd rules ([ee03233](https://github.com/fluencelabs/spectrum-ng/commit/ee03233d14176f72a477208e7b8b817f27dae5e3))
* crd rules logql ([#119](https://github.com/fluencelabs/spectrum-ng/issues/119)) ([ee03233](https://github.com/fluencelabs/spectrum-ng/commit/ee03233d14176f72a477208e7b8b817f27dae5e3))
* **crd:** update crd on mainnet ([#109](https://github.com/fluencelabs/spectrum-ng/issues/109)) ([adb8acb](https://github.com/fluencelabs/spectrum-ng/commit/adb8acb9e7e203f38aed54d771806715cf62dd56))
* **egress:** drop variables the controller has no fields for, rewrite the doc to the hub form ([#180](https://github.com/fluencelabs/spectrum-ng/issues/180)) ([432c4eb](https://github.com/fluencelabs/spectrum-ng/commit/432c4eb57c604c61d97d9a4f62c333245909f9a4))
* Fix flux observability ([#104](https://github.com/fluencelabs/spectrum-ng/issues/104)) ([9db5a2e](https://github.com/fluencelabs/spectrum-ng/commit/9db5a2e33c2749114c171954dec6331945382667))
* **flux:** escape shell vars from postBuild envsubst ([#167](https://github.com/fluencelabs/spectrum-ng/issues/167)) ([ac7cc11](https://github.com/fluencelabs/spectrum-ng/commit/ac7cc1129589db2dca7d78223fdd4a6683b95f84))
* **grafana:** source mesh root CA for tls_client_ca from fluence-mesh-intermediate secret ([#143](https://github.com/fluencelabs/spectrum-ng/issues/143)) ([2ce385a](https://github.com/fluencelabs/spectrum-ng/commit/2ce385aa774904dbb96ce1c7511d2456232d85e7))
* improved vm paused alerts ([#125](https://github.com/fluencelabs/spectrum-ng/issues/125)) ([8d3d4b2](https://github.com/fluencelabs/spectrum-ng/commit/8d3d4b245bbdeee0b8ef45d2965ae8b1243ba3cf))
* **lightmare:** update ([#107](https://github.com/fluencelabs/spectrum-ng/issues/107)) ([80302fb](https://github.com/fluencelabs/spectrum-ng/commit/80302fb808e8194fd073e6dc69d4edd3a8019c6a))
* **netbird:** add tcpPorts 443 to spectrum NBResources so access policy is created (operator v0.6.0) ([#147](https://github.com/fluencelabs/spectrum-ng/issues/147)) ([b445acf](https://github.com/fluencelabs/spectrum-ng/commit/b445acfcdec3b05a86f6fda10fd633d88de04040))
* **netbird:** dns flow ([#135](https://github.com/fluencelabs/spectrum-ng/issues/135)) ([725c753](https://github.com/fluencelabs/spectrum-ng/commit/725c753e549df61a5e8a973d24eb01c1579422bd))
* **netbird:** widen the PAT rotation window and stop misreporting a dead token ([#177](https://github.com/fluencelabs/spectrum-ng/issues/177)) ([ca3b24a](https://github.com/fluencelabs/spectrum-ng/commit/ca3b24a5e21bf2188e282671f771afc742a230ff))
* **observability:** bump node-exporter memory limit 64M → 256M (OOMKill on mainnet) ([#148](https://github.com/fluencelabs/spectrum-ng/issues/148)) ([9f9eedf](https://github.com/fluencelabs/spectrum-ng/commit/9f9eedfd2dd52bb525a47e350ebe13e9be4aeb19))
* **observability:** resolve kube-ovn dashboard datasource references ([#150](https://github.com/fluencelabs/spectrum-ng/issues/150)) ([9d50fbc](https://github.com/fluencelabs/spectrum-ng/commit/9d50fbc0cc801135734b03f29b29f4a5b00af662))
* **storage:** read spectrum-manual-vars in the linstor-cluster app ([#171](https://github.com/fluencelabs/spectrum-ng/issues/171)) ([bc3f35e](https://github.com/fluencelabs/spectrum-ng/commit/bc3f35e8c94e71312a85b88bb045ea567f60105d))
* switch crd-operator docker registry ([#156](https://github.com/fluencelabs/spectrum-ng/issues/156)) ([74931b0](https://github.com/fluencelabs/spectrum-ng/commit/74931b0b084a2f993b15b72a040cbf9a3b79d9fb))
* update crd on testnet ([#112](https://github.com/fluencelabs/spectrum-ng/issues/112)) ([259c41e](https://github.com/fluencelabs/spectrum-ng/commit/259c41eee8534f2132afc957d51de84bcb078ff9))
* update lightmare ([#127](https://github.com/fluencelabs/spectrum-ng/issues/127)) ([ca0329c](https://github.com/fluencelabs/spectrum-ng/commit/ca0329c7a9f0b5525645eacb706f52578dcbe6c6))
* update lightmare ([#130](https://github.com/fluencelabs/spectrum-ng/issues/130)) ([1a8d5ee](https://github.com/fluencelabs/spectrum-ng/commit/1a8d5ee827831b7f0d2256d5e152661e24de3161))
* update lightmare ([#132](https://github.com/fluencelabs/spectrum-ng/issues/132)) ([2a46bf2](https://github.com/fluencelabs/spectrum-ng/commit/2a46bf25da38d460784d264649c6ed74ab498dbf))

## [0.1.10](https://github.com/fluencelabs/spectrum-ng/compare/v0.1.9...v0.1.10) (2026-03-24)


### Features

* Deploy ~stable version of crd-operator on testnet ([#85](https://github.com/fluencelabs/spectrum-ng/issues/85)) ([467609d](https://github.com/fluencelabs/spectrum-ng/commit/467609da74a38013a97c0b611f0cb6f081df92e6))
* Deploy crd-controller on stage and testnet ([#83](https://github.com/fluencelabs/spectrum-ng/issues/83)) ([84a47e9](https://github.com/fluencelabs/spectrum-ng/commit/84a47e987eb8de645b29405f5386f400aa460504))
* Update crd-operator on testnet ([#102](https://github.com/fluencelabs/spectrum-ng/issues/102)) ([a8c4a68](https://github.com/fluencelabs/spectrum-ng/commit/a8c4a68ffc3480f88d3603fb44089b9a17970a32))
* Update kube-ovn to 1.15.x ([#90](https://github.com/fluencelabs/spectrum-ng/issues/90)) ([5809253](https://github.com/fluencelabs/spectrum-ng/commit/58092539f95afcf2f1085815ba93ad178e2323db))


### Bug Fixes

* Bump cdi operator 1.63.0 -&gt; 1.64.0 ([#101](https://github.com/fluencelabs/spectrum-ng/issues/101)) ([79c5319](https://github.com/fluencelabs/spectrum-ng/commit/79c53196b1672fdaa08f0c3f0e20bd44925f7ecd))
* **lightmare:** fix overlay ([#79](https://github.com/fluencelabs/spectrum-ng/issues/79)) ([f1f76ac](https://github.com/fluencelabs/spectrum-ng/commit/f1f76acc637ee2650d48eddd799c2b7b95cb3def))
* **lightmare:** remove version override for stage and testnet ([#78](https://github.com/fluencelabs/spectrum-ng/issues/78)) ([4948f33](https://github.com/fluencelabs/spectrum-ng/commit/4948f33f7a8cbc1d5f16e1dbbcd8cfca408bb5e5))
* update lightmare to 0.7.17 ([#76](https://github.com/fluencelabs/spectrum-ng/issues/76)) ([2b3a55f](https://github.com/fluencelabs/spectrum-ng/commit/2b3a55f503b87d036f96836a5da99199e403064c))

## [0.1.9](https://github.com/fluencelabs/spectrum-ng/compare/v0.1.8...v0.1.9) (2026-01-12)


### Features

* **lightmare:** test version ([#67](https://github.com/fluencelabs/spectrum-ng/issues/67)) ([f398387](https://github.com/fluencelabs/spectrum-ng/commit/f3983879bafa8a53a08af33575b754a23fac6233))


### Bug Fixes

* Disable ha controller and run satellites only on linstor ready nodes ([#72](https://github.com/fluencelabs/spectrum-ng/issues/72)) ([9453c86](https://github.com/fluencelabs/spectrum-ng/commit/9453c868e1b9024f676519b404903660df88f4fa))
* Dissallow remote access for single replica volumes ([#71](https://github.com/fluencelabs/spectrum-ng/issues/71)) ([c46f4e2](https://github.com/fluencelabs/spectrum-ng/commit/c46f4e281352a87a5552009ea16be46e06c83f7d))
* Dissallow remote volumes for replica 1 ([c46f4e2](https://github.com/fluencelabs/spectrum-ng/commit/c46f4e281352a87a5552009ea16be46e06c83f7d))
* **lightmare:** update ([#66](https://github.com/fluencelabs/spectrum-ng/issues/66)) ([275d079](https://github.com/fluencelabs/spectrum-ng/commit/275d0799cd8a44ce79ab2607753b245106ad130b))
* Linstor deployment as secondary storage class (not default) to mainnet ([#69](https://github.com/fluencelabs/spectrum-ng/issues/69)) ([a93b993](https://github.com/fluencelabs/spectrum-ng/commit/a93b9930f09c95f1a2875f7f7bfdd15d561596d0))

## [0.1.8](https://github.com/fluencelabs/spectrum-ng/compare/v0.1.7...v0.1.8) (2025-11-25)


### Bug Fixes

* Linstor on testnet ([#58](https://github.com/fluencelabs/spectrum-ng/issues/58)) ([5c7915a](https://github.com/fluencelabs/spectrum-ng/commit/5c7915adf0d4449d31c17e3712603e79df7214f3))

## [0.1.7](https://github.com/fluencelabs/spectrum-ng/compare/v0.1.6...v0.1.7) (2025-11-20)


### Bug Fixes

* update lightmare ([#56](https://github.com/fluencelabs/spectrum-ng/issues/56)) ([9e1946b](https://github.com/fluencelabs/spectrum-ng/commit/9e1946b30ef8a429c4e7f6529a84de214b58910a))

## [0.1.6](https://github.com/fluencelabs/spectrum-ng/compare/v0.1.5...v0.1.6) (2025-11-14)


### Bug Fixes

* Use same env as in beam ([#50](https://github.com/fluencelabs/spectrum-ng/issues/50)) ([6dc1302](https://github.com/fluencelabs/spectrum-ng/commit/6dc130294a63db882aa3ad0e1867c4793653b876))

## [0.1.5](https://github.com/fluencelabs/spectrum-ng/compare/v0.1.4...v0.1.5) (2025-10-29)


### Bug Fixes

* Run flux-operator only on control plane nodes ([#46](https://github.com/fluencelabs/spectrum-ng/issues/46)) ([605068d](https://github.com/fluencelabs/spectrum-ng/commit/605068df4296a165696e53af2c098ef00699f908))

## [0.1.4](https://github.com/fluencelabs/spectrum-ng/compare/v0.1.3...v0.1.4) (2025-10-29)


### Bug Fixes

* Bump flux-operator version and fix first start issues ([#45](https://github.com/fluencelabs/spectrum-ng/issues/45)) ([e06752f](https://github.com/fluencelabs/spectrum-ng/commit/e06752ff3dc7b912d95418614f202cf35c2140a7))
* fix flux-operator monitoring label ([#41](https://github.com/fluencelabs/spectrum-ng/issues/41)) ([8d330f9](https://github.com/fluencelabs/spectrum-ng/commit/8d330f939df3efb50bdfee857357a737297ef418))

## [0.1.3](https://github.com/fluencelabs/spectrum-ng/compare/v0.1.2...v0.1.3) (2025-10-21)


### Bug Fixes

* add kube-ovn alerts and labels cleanip ([#38](https://github.com/fluencelabs/spectrum-ng/issues/38)) ([210325e](https://github.com/fluencelabs/spectrum-ng/commit/210325e2783b3bd890944be7aab5a048f319a257))

## [0.1.2](https://github.com/fluencelabs/spectrum-ng/compare/v0.1.1...v0.1.2) (2025-10-20)


### Bug Fixes

* disable proofs on mainnet ([#36](https://github.com/fluencelabs/spectrum-ng/issues/36)) ([51ce9aa](https://github.com/fluencelabs/spectrum-ng/commit/51ce9aa4bf91ab388d62c067357946df542f043e))

## [0.1.1](https://github.com/fluencelabs/spectrum-ng/compare/v0.1.0...v0.1.1) (2025-10-10)


### Features

* force no proofs ([#27](https://github.com/fluencelabs/spectrum-ng/issues/27)) ([7a4399e](https://github.com/fluencelabs/spectrum-ng/commit/7a4399e37c826a5de93cb6855b960790e1d55cca))
