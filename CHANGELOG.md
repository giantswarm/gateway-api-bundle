# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.3.0] - 2026-12-07

### Added

- Add the `bundle.giantswarm.io/member-chart` label with the chart name to each member `OCIRepository`, so a member can be found by label.
- Add architecture documentation with diagrams of the installation method and the default gateway.

### Changed

- This release aggregates all changes from release candidates 2.3.0-rc.1 through 2.3.0-rc.2.
- chore(deps): update dependency giantswarm/envoy-gateway-app to [v1.11.0](https://github.com/giantswarm/envoy-gateway-app/releases/tag/v1.11.0) (#309)
  - Changed: Envoy Gateway [v1.10.0](https://gateway.envoyproxy.io/news/releases/notes/v1.10.0) and Envoy Proxy `distroless-v1.40.2`. See the upstream release notes for breaking changes.
  - Fixed: The API server can reach the topology injector webhook, which delayed scheduling of every proxy pod by 10s.
- chore(deps): update dependency giantswarm/gateway-api-config-app to [v1.13.2](https://github.com/giantswarm/gateway-api-config-app/releases/tag/v1.13.2) (#305)
  - Changed: **Behaviour change:** the values schema is strict, unknown keys are rejected.
  - Changed: **Behaviour change:** graceful shutdown timers are set on Azure. Upgrading restarts all proxy pods on Azure.
  - Fixed: **Behaviour change:** terminating AWS NLB proxy pods keep serving during the drain. Upgrading restarts proxy pods on CAPA.
  - Fixed: Gateways whose GatewayClass sets its own `envoyDeployment.patch` reconcile again.
  - Fixed: Chart-managed ListenerSets get the `giantswarm.io/external-dns: managed` annotation, so their routes get DNS records.

## [2.3.0-rc.2] - 2026-12-02

### Added

- Add architecture documentation with diagrams of the installation method and the default gateway.

### Changed

- chore(deps): update dependency giantswarm/envoy-gateway-app to [v1.11.0](https://github.com/giantswarm/envoy-gateway-app/releases/tag/v1.11.0) (#309)
  - Changed: Envoy Gateway [v1.10.0](https://gateway.envoyproxy.io/news/releases/notes/v1.10.0) and Envoy Proxy `distroless-v1.40.2`. See the upstream release notes for breaking changes.
  - Fixed: The API server can reach the topology injector webhook, which delayed scheduling of every proxy pod by 10s.
- chore(deps): update dependency giantswarm/gateway-api-config-app to [v1.13.2](https://github.com/giantswarm/gateway-api-config-app/releases/tag/v1.13.2) (#305)
  - Changed: **Behaviour change:** the values schema is strict, unknown keys are rejected.
  - Changed: **Behaviour change:** graceful shutdown timers are set on Azure. Upgrading restarts all proxy pods on Azure.
  - Fixed: **Behaviour change:** terminating AWS NLB proxy pods keep serving during the drain. Upgrading restarts proxy pods on CAPA.
  - Fixed: Gateways whose GatewayClass sets its own `envoyDeployment.patch` reconcile again.
  - Fixed: Chart-managed ListenerSets get the `giantswarm.io/external-dns: managed` annotation, so their routes get DNS records.

## [2.3.0-rc.1] - 2026-11-30

### Added

- Add the `bundle.giantswarm.io/member-chart` label with the chart name to each member `OCIRepository`, so a member can be found by label.

## [2.2.0] - 2026-11-24

### Added

- Make install and upgrade remediation of the apps' HelmReleases configurable. `remediation.install` and `remediation.upgrade` set the default for all apps, `apps.<app>.remediation` overrides single fields for one app. They take `retries`, `remediateLastFailure` and `ignoreTestFailures`, upgrades also `strategy` (`rollback` or `uninstall`).

### Changed

- Installs now retry forever (`remediation.install.retries: -1`) instead of giving up after 3 retries. A bundle installed together with a new cluster renders Kyverno, cert-manager and monitoring resources whose CRDs only exist once the cluster's default apps are installed, and an app that ran out of retries stayed Stalled until someone reset it. An install that keeps failing for another reason now shows as `Ready=False` instead of `Stalled`. Upgrades still give up after 3 retries without remediating the last failure.

## [2.1.1] - 2026-11-23

### Fixed

- Deleting the bundle no longer hangs on the `gateway-exists-finalizer` of the GatewayClass. Flux only honours `dependsOn` on install and upgrade, so `envoy-gateway` could be uninstalled before `gateway-api-config`. A `pre-delete` hook now deletes the `gateway-api-config` HelmRelease and waits for Flux to uninstall it while Envoy Gateway still runs. It waits as long as that HelmRelease's timeout (`apps.gatewayApiConfig.timeout`, 10m by default) and fails the bundle uninstall when it is reached, so `envoy-gateway` is not removed before `gateway-api-config`. The bundle HelmRelease needs an uninstall timeout of at least that plus 2m (12m by default; Flux defaults to 5m). Disable the hook with `cleanup.gatewayApiConfig.enabled: false` and let Flux upgrade the bundle before deleting it. The comment in `helm/gateway-api-bundle/templates/gateway-cleanup-hook.yaml` lists what to do when the uninstall is stuck.

## [2.1.0] - 2026-11-17

### Changed

- Tighten the values schema to reject unknown keys and prepare the repository for generated CI.

### Added

- Add a kube-state-metrics instance for the Gateway API resources as the `gateway-api-state-metrics` app, using the `kube-state-metrics` chart of kube-state-metrics-app. It only exports custom resources, so far the backends of each HTTPRoute rule as `gatewayapi_httproute_rule_backend_info`, with the first three `backendRefs` of the rule, the rule name and the type and value of its first path match as labels. Disable it with `apps.gatewayApiStateMetrics.enabled: false`.
- Add `valuesFile` to the apps: a values file in the chart that the bundle renders into a `<cluster>-<app>-default-values` ConfigMap and passes to the HelmRelease first, so cluster and user values override it. `gateway-api-state-metrics` keeps its kube-state-metrics config there.

## [2.0.2] - 2026-11-04

### Changed

- chore(deps): update dependency giantswarm/envoy-gateway-app to [v1.10.5](https://github.com/giantswarm/envoy-gateway-app/releases/tag/v1.10.5) (#273)
  - Changed: Envoy Gateway v1.9.3 and Envoy Proxy `distroless-v1.39.6` with CVE fixes and updated ca-certificates.

### Fixed

- App to HelmRelease migration no longer reinstalls the workloads: the hooks pause the workload cluster's Chart CRs and drop their finalizers once deleted, instead of cordoning the App CRs.

## [2.0.1] - 2026-10-29

### Changed

- chore(deps): update dependency giantswarm/gateway-api-config-app to [v1.13.1](https://github.com/giantswarm/gateway-api-config-app/releases/tag/v1.13.1) (#265)
  - Fixed: Gateway monitoring ClusterRoles render once instead of once per enabled GatewayClass, which broke installs through Flux HelmReleases.
  - Added: `provider.aws.additionalResourceTags` adds AWS tags to a gateway NLB without replacing the owning-gateway tags.
- chore(deps): update dependency giantswarm/cloudwatch-exporter-app to [v0.0.11](https://github.com/giantswarm/cloudwatch-exporter-app/releases/tag/v0.0.11) (#259)
  - Fixed: `helm.sh/chart` label is valid for long chart versions.

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.

## [2.0.0] - 2026-10-14

### Added

- `pre-upgrade` migration hook that cordons the existing sub-`App` CRs before the `App` to `HelmRelease` switch, so chart-operator does not uninstall the running workloads and Flux can adopt the existing Helm releases. Gated by `migration.appToHelmRelease.enabled`; can be removed once all clusters have migrated.

### Changed

- This release aggregates all changes from release candidate 2.0.0-rc.1.
- Update architect to v10.12.0 (giantswarm/gateway-api-bundle#228)
- Migrate bundle's chart from `Apps` to `HelmReleases`. `extraConfigs` must now live in the bundle's namespace.
- Limit `HelmRelease` install and upgrade remediation to 3 retries, so a broken release fails instead of retrying forever.
- Create the cloudwatch-exporter IAM role whenever the cloudwatch-exporter app is enabled. It can still be disabled separately.
- chore(deps): update dependency giantswarm/gateway-api-config-app to [v1.13.0](https://github.com/giantswarm/gateway-api-config-app/releases/tag/v1.13.0) (#235)
  - Changed: Upgrading restarts all Envoy proxy pods on CAPA, which now spread across zones by default (`ScheduleAnyway`). Turn off with `apps.gatewayApiConfig.userConfig.configMap.values.gateways.<name>.provider.aws.zoneSpread: false`.
  - Changed: **Behaviour change:** the render fails if `service.beta.kubernetes.io/aws-load-balancer-subnets` has an empty entry or an empty value; fix the values before upgrading.
  - Added: With NLB IP targets, `envoy-gateway-system` gets the AWS Load Balancer Controller pod readiness gate label.

## [2.0.0-rc.1] - 2026-10-12

### Added

- `pre-upgrade` migration hook that cordons the existing sub-`App` CRs before the `App` to `HelmRelease` switch, so chart-operator does not uninstall the running workloads and Flux can adopt the existing Helm releases. Gated by `migration.appToHelmRelease.enabled`; can be removed once all clusters have migrated.

### Changed

- Update architect to v10.12.0 (giantswarm/gateway-api-bundle#228)
- Migrate bundle's chart from `Apps` to `HelmReleases`. `extraConfigs` must now live in the bundle's namespace.
- Limit `HelmRelease` install and upgrade remediation to 3 retries, so a broken release fails instead of retrying forever.
- Create the cloudwatch-exporter IAM role whenever the cloudwatch-exporter app is enabled. It can still be disabled separately.
- chore(deps): update dependency giantswarm/gateway-api-config-app to [v1.13.0](https://github.com/giantswarm/gateway-api-config-app/releases/tag/v1.13.0) (#235)
  - Changed: Upgrading restarts all Envoy proxy pods on CAPA, which now spread across zones by default (`ScheduleAnyway`). Turn off with `apps.gatewayApiConfig.userConfig.configMap.values.gateways.<name>.provider.aws.zoneSpread: false`.
  - Changed: **Behaviour change:** the render fails if `service.beta.kubernetes.io/aws-load-balancer-subnets` has an empty entry or an empty value; fix the values before upgrading.
  - Added: With NLB IP targets, `envoy-gateway-system` gets the AWS Load Balancer Controller pod readiness gate label.

## [1.20.2] - 2026-09-30
- chore(deps): update dependency giantswarm/cloudwatch-exporter-app to v0.0.8

## [1.20.1] - 2026-09-30

### Changed

- chore(deps): update dependency giantswarm/cloudwatch-exporter-app to v0.0.7

## [1.20.0] - 2026-09-30

### Added

- Chart metadata: add `io.giantswarm.application.managed` annotation (`"true"`).
- Chart metadata: add `keywords`.

### Changed

- This release aggregates all changes from release candidate 1.20.0-rc.1.
- Resolve the cluster's AWS account, OIDC domain and region from the crossplane config ConfigMap when not set in values.
- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.10.4 (#220)
  - Changed: Update Envoy Gateway to [v1.9.2](https://gateway.envoyproxy.io/news/releases/notes/v1.9.2).
- chore(deps): update dependency giantswarm/gateway-api-config-app to v1.12.0 (#221)
  - Added: Opt-in `clientTrafficPolicy.untrustedClientHeaders` to drop client-supplied identity headers such as `X-Forwarded-For` on CAPA gateways behind an AWS NLB.
  - Added: Support chart-managed `ListenerSets` per gateway, each with its own certificate, DNS records and traffic policies.
  - Changed: Gateway EnvoyProxy defaults no longer override settings made on the GatewayClass EnvoyProxy.
  - Fixed: Fail rendering with a clear error when a listener certificate has no derivable DNS name.
- chore(deps): update dependency giantswarm/cloudwatch-exporter-app to v0.0.6 (#211, #214)
  - Changed: Update upstream chart to v0.47.0 (YACE v0.67.0).

### Removed

- Remove the `envoyAIGateway` app from the bundle. Upstream Envoy AI Gateway has been renamed to [Agent Router](https://theagentrouter.ai/blog/envoy-ai-gateway-is-now-agent-router/) and moved to the AAIF; `giantswarm/envoy-ai-gateway-app` is being deprecated in favour of [agentgateway](https://github.com/giantswarm/agentgateway). The app was shipped with `enabled: false` and is not enabled on any cluster.

## [1.20.0-rc.1] - 2026-09-29

### Removed

- Remove the `envoyAIGateway` app from the bundle. Upstream Envoy AI Gateway has been renamed to [Agent Router](https://theagentrouter.ai/blog/envoy-ai-gateway-is-now-agent-router/) and moved to the AAIF; `giantswarm/envoy-ai-gateway-app` is being deprecated in favour of [agentgateway](https://github.com/giantswarm/agentgateway). The app was shipped with `enabled: false` and is not enabled on any cluster.

### Added

- Chart metadata: add `io.giantswarm.application.managed` annotation (`"true"`).
- Chart metadata: add `keywords`.

### Changed

- Resolve the cluster's AWS account, OIDC domain and region from the crossplane config ConfigMap when not set in values.
- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.10.4 (#220)
  - Changed: Update Envoy Gateway to [v1.9.2](https://gateway.envoyproxy.io/news/releases/notes/v1.9.2).
- chore(deps): update dependency giantswarm/gateway-api-config-app to v1.12.0 (#221)
  - Added: Opt-in `clientTrafficPolicy.untrustedClientHeaders` to drop client-supplied identity headers such as `X-Forwarded-For` on CAPA gateways behind an AWS NLB.
  - Added: Support chart-managed `ListenerSets` per gateway, each with its own certificate, DNS records and traffic policies.
  - Changed: Gateway EnvoyProxy defaults no longer override settings made on the GatewayClass EnvoyProxy.
  - Fixed: Fail rendering with a clear error when a listener certificate has no derivable DNS name.
- chore(deps): update dependency giantswarm/cloudwatch-exporter-app to v0.0.6 (#211, #214)
  - Changed: Update upstream chart to v0.47.0 (YACE v0.67.0).

## [1.19.2] - 2026-09-03

### Changed

- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.10.3 (#207)
  - Changed: Update Envoy Gateway to [v1.9.1](https://gateway.envoyproxy.io/news/releases/notes/v1.9.1).

## [1.19.1] - 2026-08-31

### Changed

- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.10.2 (#202)
  - Removed: `karpenter.sh/do-not-disrupt` annotation on the Envoy Gateway control-plane pods.
- chore(deps): update dependency giantswarm/cloudwatch-exporter-app to v0.0.4 (#204)
  - Fixed: Do not override the chart `appVersion`.
- chore(deps): update dependency giantswarm/gateway-api-config-app to v1.11.3 (#205)
  - Removed: `karpenter.sh/do-not-disrupt` annotation on the envoy proxy pods.
  - Added: E2E coverage on a cluster with mixed ASG and Karpenter node pools.

## [1.19.0] - 2026-08-24

### Changed

- This release aggregates all changes from release candidate 1.19.0-rc.1.
- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.10.1 (#189, #195, #199)
  - Changed: Update Envoy Gateway to [v1.9.0](https://gateway.envoyproxy.io/news/releases/notes/v1.9.0). Requires Gateway API v1.6 CRDs. Lua `EnvoyExtensionPolicy` is now opt-in via `config.envoyGateway.extensionApis.enableLua`, and `EndpointSliceIndex` is enabled by default, which can raise control plane memory usage.
  - **Breaking:** Image registry overrides now use upstream's `global.imageRegistry` value instead of `global.image.registry`.
  - Added: Set `karpenter.sh/do-not-disrupt: "true"` on the Envoy Gateway control-plane pods, so Karpenter does not voluntarily consolidate them. A control-plane reschedule forces the Envoy proxies to reconnect and can leave them wedged with stale/absent TLS secrets over delta xDS until restarted (see [envoyproxy/gateway#9519](https://github.com/envoyproxy/gateway/issues/9519)).
  - Added: Configurable control plane startup, liveness and readiness probes.
  - Fixed: Point the `eg.image` fallback at the `gsoci.azurecr.io` mirror, so the control plane, certgen and `shutdownManager` images no longer resolve to a non-existent `docker.io/envoyproxy/gateway:<chart version>` tag when no image override is set.
  - Fixed: Honour `global.imageRegistry` and `global.imagePullSecrets` in the CRD installer Job, so the `envoy-gateway-crds` image can be pulled from a private mirror.
- chore(deps): update dependency giantswarm/cloudwatch-exporter-app to v0.0.3 (#192)
  - No functional changes.
- chore(deps): update dependency giantswarm/gateway-api-crds-app to v1.9.1 (#193)
  - Changed: Upgrade Gateway API CRDs to [v1.6.1](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.6.1) and Gateway API Inference Extension CRDs to [v1.5.0](https://github.com/kubernetes-sigs/gateway-api-inference-extension/releases/tag/v1.5.0). `tcproutes` and `udproutes` move to the `standard` channel, as required by Envoy Gateway 1.9.
  - Changed: CRDs are applied by a `pre-install`/`pre-upgrade` hook Job using server-side apply instead of Helm templates. They are no longer Helm-managed, so `helm uninstall` leaves them in place and the rendered release fits in Helm's release Secret.
  - Added: `safe-upgrades` `ValidatingAdmissionPolicy`, a `crds.image` override for the installer image, and a `CiliumNetworkPolicy` letting the installer Job reach the API server.
  - Removed: alpha `InferencePool` CRD (`inference.networking.x-k8s.io/v1alpha2`), dropped upstream.
- chore(deps): update dependency giantswarm/gateway-api-config-app to v1.11.2 (#197)
  - Added: Tag AWS NLBs with the owning gateway name and namespace, and set `priorityClassName: giantswarm-critical` on the envoy proxy pods via the GatewayClass-level `EnvoyProxy`.
  - Added: For CAPA gateways using an AWS NLB, hold `/healthz` up for `shutdown.healthCheckFailureDelay: 30s` after drain starts, so the proxy stays ready until the NLB stops forwarding new flows to the node. Requires Envoy Gateway 1.9.
  - Changed: Shift the AWS NLB drain timers by the new health check failure delay: `shutdown.minDrainDuration` `150s` to `180s` and `shutdown.drainTimeout` `170s` to `200s`.
  - Fixed: Render partial `gateways` and `gatewayClasses` entries without nil-pointer errors, and drop the pruned `namespace` field from the `Gateway` `spec.infrastructure.parametersRef`.

## [1.19.0-rc.1] - 2026-08-20

### Changed

- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.9.0 (#189)
  - Changed: Update Envoy Gateway to [v1.8.3](https://gateway.envoyproxy.io/news/releases/notes/v1.8.3).
  - Added: Set `karpenter.sh/do-not-disrupt: "true"` on the Envoy Gateway control-plane pods, so Karpenter does not voluntarily consolidate them. A control-plane reschedule forces the Envoy proxies to reconnect and can leave them wedged with stale/absent TLS secrets over delta xDS until restarted (see [envoyproxy/gateway#9519](https://github.com/envoyproxy/gateway/issues/9519)).
- chore(deps): update dependency giantswarm/cloudwatch-exporter-app to v0.0.3 (#192)
  - No functional changes.
- chore(deps): update dependency giantswarm/gateway-api-crds-app to v1.9.1 (#193)
  - Changed: Upgrade Gateway API CRDs to [v1.6.1](https://github.com/kubernetes-sigs/gateway-api/releases/tag/v1.6.1) and Gateway API Inference Extension CRDs to [v1.5.0](https://github.com/kubernetes-sigs/gateway-api-inference-extension/releases/tag/v1.5.0). `tcproutes` and `udproutes` move to the `standard` channel, as required by Envoy Gateway 1.9.
  - Changed: CRDs are applied by a `pre-install`/`pre-upgrade` hook Job using server-side apply instead of Helm templates. They are no longer Helm-managed, so `helm uninstall` leaves them in place and the rendered release fits in Helm's release Secret.
  - Added: `safe-upgrades` `ValidatingAdmissionPolicy`, a `crds.image` override for the installer image, and a `CiliumNetworkPolicy` letting the installer Job reach the API server.
  - Removed: alpha `InferencePool` CRD (`inference.networking.x-k8s.io/v1alpha2`), dropped upstream.
- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.10.0 (#195)
  - Changed: Update Envoy Gateway to [v1.9.0](https://gateway.envoyproxy.io/news/releases/notes/v1.9.0). Requires Gateway API v1.6 CRDs. Lua `EnvoyExtensionPolicy` is now opt-in via `config.envoyGateway.extensionApis.enableLua`, and `EndpointSliceIndex` is enabled by default, which can raise control plane memory usage.
  - **Breaking:** Image registry overrides now use upstream's `global.imageRegistry` value instead of `global.image.registry`.
  - Added: Configurable control plane startup, liveness and readiness probes.
- chore(deps): update dependency giantswarm/gateway-api-config-app to v1.11.2 (#197)
  - Added: Tag AWS NLBs with the owning gateway name and namespace, and set `priorityClassName: giantswarm-critical` on the envoy proxy pods via the GatewayClass-level `EnvoyProxy`.
  - Added: For CAPA gateways using an AWS NLB, hold `/healthz` up for `shutdown.healthCheckFailureDelay: 30s` after drain starts, so the proxy stays ready until the NLB stops forwarding new flows to the node. Requires Envoy Gateway 1.9.
  - Changed: Shift the AWS NLB drain timers by the new health check failure delay: `shutdown.minDrainDuration` `150s` to `180s` and `shutdown.drainTimeout` `170s` to `200s`.
  - Fixed: Render partial `gateways` and `gatewayClasses` entries without nil-pointer errors, and drop the pruned `namespace` field from the `Gateway` `spec.infrastructure.parametersRef`.

## [1.18.0] - 2026-07-15

### Added

- Optional cloudwatch-exporter (yace) App, deployed to `envoy-gateway-system` on the workload cluster, gated by `apps.cloudwatchExporter.enabled`.
- Optional Crossplane IAM role (`iamRoles.cloudwatchExporter`) with an IRSA trust policy for the exporter's service account, provisioned on the management cluster.

### Changed

- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.8.0 (#182)
  - Changed: Update Envoy Gateway to [v1.8.2](https://gateway.envoyproxy.io/news/releases/notes/v1.8.2) (data plane Envoy bumped to v1.38.3).

## [1.17.1] - 2026-06-19

### Changed

- chore(deps): update dependency giantswarm/gateway-api-config-app to v1.11.1 (#175)
  - Changed: Align the AWS NLB drain timers with the envoy graceful shutdown so the node always outlives the NLB connection drain, fixing Cloudflare 520 errors on node disruption (e.g. Karpenter). The gateway-level `EnvoyProxy` now sets `shutdown.minDrainDuration: 150s` and `shutdown.drainTimeout: 170s` (was 60s/180s), lowers the service `target_health_state.unhealthy.draining_interval_seconds` to `120` (was 200), and speeds up unhealthy-node detection via `aws-load-balancer-healthcheck-interval: 10` and `aws-load-balancer-healthcheck-unhealthy-threshold: 2`.
  - Added: For CAPA gateways using an AWS NLB, set `karpenter.sh/do-not-disrupt: "true"` on the envoy proxy pod template to reduce voluntary Karpenter churn, and patch `terminationGracePeriodSeconds: 240` on the proxy Deployment so it stays above the drain timeout.
  - Added: For CAPA gateways using an AWS NLB, add a preferred pod anti-affinity (`topologyKey: kubernetes.io/hostname`) on the proxy pod template so the proxy pods spread one-per-node, ensuring each NLB instance target maps to a single envoy.

## [1.17.0] - 2026-06-18

### Changed

- chore(deps): update dependency giantswarm/gateway-api-config-app to v1.11.0 (#172)
  - Added: per-gateway `backendTrafficPolicy` value whose keys pass through to the `BackendTrafficPolicy` spec (e.g. `circuitBreaker`, `rateLimit`, `retry`). It is merged into the same policy as the error-pages `responseOverride`, since Envoy Gateway allows only one `BackendTrafficPolicy` per Gateway.
  - Renamed the per-gateway `BackendTrafficPolicy` from `gateway-{name}-error-pages` to `gateway-{name}`, as it now carries more than error pages. The error-pages `ConfigMap` keeps its `gateway-{name}-error-pages` name. On upgrade the old policy is replaced.
  - Set `mergeType: StrategicMerge` on the gateway-level `EnvoyProxy` so it inherits the GatewayClass-level base defaults (HPA, PDB, image) instead of replacing them. Base defaults are no longer duplicated on the gateway-level `EnvoyProxy`; it now carries only gateway-specific config (`envoyService`, `shutdown`) plus user overrides. `mergeType` is configurable per gateway and per GatewayClass via `envoyProxy.mergeType`.

## [1.16.2] - 2026-06-11

### Changed

- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.7.3 (#167)
  - Fixed: Correct the ports path and format in the Envoy Gateway ingress CiliumNetworkPolicy. The previous empty toPorts entry put the endpoint into default-deny mode, silently dropping all xDS connections from new proxy pods.

## [1.16.1] - 2026-06-08

### Changed

- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.7.2 (#163)
  - Update Envoy Gateway to [v1.8.1](https://gateway.envoyproxy.io/news/releases/notes/v1.8.1) (data plane Envoy bumped to v1.38.1).
- chore(deps): update dependency giantswarm/envoy-ai-gateway-app to v0.1.1 (#162)
  - Update chart icon to use Giant Swarm-hosted Envoy AI Gateway icon.

## [1.16.0] - 2026-05-28

### Changed

- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.7.1 (#158)
- chore(deps): update dependency giantswarm/gateway-api-crds-app to v1.8.1 (#159)

## [1.15.2] - 2026-05-26

### Changed

- chore(deps): update dependency giantswarm/envoy-gateway-app to v1.6.2 (#146)

## [1.15.1] - 2026-05-05

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.10.1 (#142)

## [1.15.0] - 2026-04-08

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.10.0 (#137)

## [1.14.0] - 2026-04-02

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.9.0 (#134)

## [1.13.0] - 2026-04-01

### Changed

- Update dependency giantswarm/envoy-gateway-app to v1.6.1 (#121)
  - Update envoy-gateway to [v1.7.1](https://github.com/envoyproxy/gateway/releases/tag/v1.7.1)
- Update dependency giantswarm/gateway-api-config-app to v1.8.0 (#132)

## [1.12.11] - 2026-03-17

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.7.11 (#131)

## [1.12.10] - 2026-03-11

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.7.10 (#127)

## [1.12.9] - 2026-03-05

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.7.9 (#125)

## [1.12.8] - 2026-03-05

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.7.8 (#118)

## [1.12.7] - 2026-02-24

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.7.7 (#118)

## [1.12.6] - 2026-02-24

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.7.5 (#115)

## [1.12.5] - 2026-02-23

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.7.4 (#113)

## [1.12.4] - 2026-02-19

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.7.1 (#110)

## [1.12.3] - 2026-02-17

### Changed

- Allow setting objects in userConfig configmap and secret values

## [1.12.2] - 2026-02-17

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.7.1 (#106)

## [1.12.1] - 2026-02-13

### Changed

- Update dependency giantswarm/gateway-api-crds-app to v1.7.0 (#104)

## [1.12.0] - 2026-02-12

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.7.0 (#101)

## [1.11.0] - 2026-02-11

### Changed

- Update dependency giantswarm/envoy-gateway-app to v1.5.0 (#99)

## [1.10.2] - 2026-01-29

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.6.2 (#96)

## [1.10.1] - 2026-01-28

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.6.1 (#94)

## [1.10.0] - 2026-01-21

### Changed
- Update dependency giantswarm/gateway-api-config-app to v1.6.0 (#91)

## [1.9.0] - 2026-01-19

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.5.0 (#88)
- Update dependency giantswarm/envoy-gateway-app to v1.4.0 (#87)

### Added

- Add Envoy AI Gateway app.

## [1.8.0] - 2026-01-12

- Update dependency giantswarm/envoy-gateway-app to v1.4.0 (#82)
- Update dependency giantswarm/gateway-api-crds-app to v1.6.1 (#84)

## [1.7.0] - 2026-01-12

### Changed

- Update dependency giantswarm/envoy-gateway-app to v1.3.0 (#80)

## [1.6.1] - 2026-01-08

### Changed

- Update Chart.yaml to use updated `io.giantswarm.application.team` annotation
- Update dependency giantswarm/gateway-api-config-app to v1.4.1

## [1.6.0] - 2026-01-08

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.4.0 (#74)

## [1.5.0] - 2025-12-12

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.3.0 (#71)

## [1.4.0] - 2025-12-02

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.2.0 (#66)

## [1.3.0] - 2025-11-18

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.1.0 (#63)

## [1.2.0] - 2025-11-11

- Update dependency giantswarm/envoy-gateway-app to v1.2.0 (#60)

## [1.1.0] - 2025-11-06

### Changed

- Update dependency giantswarm/gateway-api-config-app to v1.0.0 (#59)
- Update dependency giantswarm/envoy-gateway-app to v1.1.0 (#58)

## [1.0.0] - 2025-10-29

### Changed

- Update dependency giantswarm/gateway-api-crds-app to v1.4.0 (#54)
- Update dependency giantswarm/envoy-gateway-app to v1.0.0 (#54)

## [0.5.1] - 2025-10-16

### Changed

- Update dependency giantswarm/gateway-api-crds-app to v1.3.0 (#51)

## [0.5.0] - 2025-06-25

- Update dependency giantswarm/gateway-api-config-app to v0.5.1 (#32)

## [0.4.0] - 2025-06-13

### Changed

- Update dependency giantswarm/gateway-api-crds-app to v1.2.1 (#27)
- Update dependency giantswarm/gateway-api-config-app to v0.5.0 (#30)

## [0.3.0] - 2025-03-05

### Changed

- Update dependency giantswarm/gateway-api-config-app to v0.4.0 (#18)
- Update dependency giantswarm/envoy-gateway-app to v0.3.0 (#17)

## [0.2.0] - 2025-02-26

### Changed

- Add dependencies between apps

## [0.1.0] - 2025-02-05

### Added

- Add gateway-api-crds v1.2.0
- Add envoy-gateway v0.2.0
- Add gateway-api-config v0.1.0

[Unreleased]: https://github.com/giantswarm/gateway-api-bundle/compare/v2.3.0...HEAD
[2.3.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v2.3.0-rc.2...v2.3.0
[2.3.0-rc.2]: https://github.com/giantswarm/gateway-api-bundle/compare/v2.3.0-rc.1...v2.3.0-rc.2
[2.3.0-rc.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v2.2.0...v2.3.0-rc.1
[2.2.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v2.1.1...v2.2.0
[2.1.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v2.0.2...v2.1.0
[2.0.2]: https://github.com/giantswarm/gateway-api-bundle/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v2.0.0-rc.1...v2.0.0
[2.0.0-rc.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.20.2...v2.0.0-rc.1
[1.20.2]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.20.1...v1.20.2
[1.20.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.20.0...v1.20.1
[1.20.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.20.0-rc.1...v1.20.0
[1.20.0-rc.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.19.2...v1.20.0-rc.1
[1.19.2]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.19.1...v1.19.2
[1.19.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.19.0...v1.19.1
[1.19.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.19.0-rc.1...v1.19.0
[1.19.0-rc.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.18.0...v1.19.0-rc.1
[1.18.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.17.1...v1.18.0
[1.17.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.17.0...v1.17.1
[1.17.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.16.2...v1.17.0
[1.16.2]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.16.1...v1.16.2
[1.16.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.16.0...v1.16.1
[1.16.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.15.2...v1.16.0
[1.15.2]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.15.1...v1.15.2
[1.15.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.15.0...v1.15.1
[1.15.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.14.0...v1.15.0
[1.14.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.13.0...v1.14.0
[1.13.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.11...v1.13.0
[1.12.11]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.10...v1.12.11
[1.12.10]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.9...v1.12.10
[1.12.9]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.8...v1.12.9
[1.12.8]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.7...v1.12.8
[1.12.7]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.6...v1.12.7
[1.12.6]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.5...v1.12.6
[1.12.5]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.4...v1.12.5
[1.12.4]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.3...v1.12.4
[1.12.3]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.2...v1.12.3
[1.12.2]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.1...v1.12.2
[1.12.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.12.0...v1.12.1
[1.12.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.10.2...v1.11.0
[1.10.2]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.10.1...v1.10.2
[1.10.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.10.0...v1.10.1
[1.10.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.6.1...v1.7.0
[1.6.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v0.5.1...v1.0.0
[0.5.1]: https://github.com/giantswarm/gateway-api-bundle/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v0.4.0...v0.5.0
[0.4.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/giantswarm/gateway-api-bundle/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/giantswarm/gateway-api-bundle/releases/tag/v0.1.0
