# Architecture

The Giant Swarm Gateway API offering gives a workload cluster a ready-to-use [Gateway API](https://gateway-api.sigs.k8s.io/) implementation based on [Envoy Gateway](https://gateway.envoyproxy.io/), plus a default public gateway with TLS and DNS.

It is delivered as a single bundle, `gateway-api-bundle`, which is installed on the management cluster and deploys its member apps into the workload cluster.

## Components

| App | Chart | Target namespace (WC) | Purpose |
| --- | --- | --- | --- |
| `gateway-api-crds` | [gateway-api-crds-app](https://github.com/giantswarm/gateway-api-crds-app) | `kube-system` | Upstream Gateway API CRDs (`Gateway`, `HTTPRoute`, `ListenerSet`, ...) |
| `envoy-gateway` | [envoy-gateway-app](https://github.com/giantswarm/envoy-gateway-app) | `envoy-gateway-system` | Envoy Gateway controller and its CRDs (`EnvoyProxy`, `ClientTrafficPolicy`, ...) |
| `gateway-api-config` | [gateway-api-config-app](https://github.com/giantswarm/gateway-api-config-app) | `envoy-gateway-system` | Default `GatewayClass` and `Gateway` (`giantswarm-default`), TLS, DNS, monitoring |
| `gateway-api-state-metrics` | [kube-state-metrics-app](https://github.com/giantswarm/kube-state-metrics-app) | `envoy-gateway-system` | kube-state-metrics for Gateway API custom resources only |
| `cloudwatch-exporter` (disabled by default) | [cloudwatch-exporter-app](https://github.com/giantswarm/cloudwatch-exporter-app) | `envoy-gateway-system` | Exports AWS NLB metrics from CloudWatch, using an IRSA role created by Crossplane |

Versions are pinned in [`values.yaml`](../helm/gateway-api-bundle/values.yaml) and kept up to date by Renovate. See the compatibility table in the [README](../README.md#compatibility).

## Installation method

The bundle chart runs on the management cluster, in the organization namespace of the workload cluster. It does not install anything itself: for each enabled app it renders a Flux `OCIRepository` pointing at `oci://gsoci.azurecr.io/charts/giantswarm/<chart>` and a `HelmRelease` that targets the workload cluster through the `<clusterID>-kubeconfig` Secret. Flux helm-controller on the management cluster then installs the charts remotely.

```mermaid
flowchart LR
  subgraph registry["gsoci.azurecr.io"]
    charts[("charts/giantswarm/*")]
  end

  subgraph mc["Management cluster: org-&lt;org&gt; namespace"]
    bundle["gateway-api-bundle<br/>(App / HelmRelease)"]
    kubeconfig[/"&lt;clusterID&gt;-kubeconfig<br/>Secret"/]
    clustervalues[/"&lt;clusterID&gt;-cluster-values<br/>ConfigMap"/]

    subgraph rendered["Rendered by the bundle, per app"]
      oci["OCIRepository<br/>&lt;clusterID&gt;-&lt;app&gt;"]
      hr["HelmRelease<br/>&lt;clusterID&gt;-&lt;app&gt;"]
      values[/"default / user values<br/>ConfigMaps + Secrets"/]
    end

    iam["Crossplane IAM Role<br/>(cloudwatch-exporter only)"]
    flux{{"Flux source + helm controllers"}}
  end

  subgraph wc["Workload cluster"]
    crds["gateway-api-crds<br/>kube-system"]
    eg["envoy-gateway<br/>envoy-gateway-system"]
    cfg["gateway-api-config<br/>envoy-gateway-system"]
    ksm["gateway-api-state-metrics<br/>envoy-gateway-system"]
  end

  bundle --> oci & hr & values
  bundle -.-> iam
  charts --> oci
  oci --> hr
  values --> hr
  clustervalues --> hr
  kubeconfig --> hr
  hr --> flux
  flux -- "helm install / upgrade<br/>via kubeconfig" --> crds & eg & cfg & ksm
```

### Install order

The `HelmRelease` objects carry `dependsOn`, so Flux installs the apps in this order. A dependency on a disabled app is dropped.

```mermaid
flowchart LR
  crds["gateway-api-crds"] --> eg["envoy-gateway"] --> cfg["gateway-api-config"]
  crds --> ksm["gateway-api-state-metrics"]
  cwe["cloudwatch-exporter<br/>(optional, no dependency)"]
```

Installs retry forever by default (`remediation.install.retries: -1`), because on a new cluster the apps render Kyverno, cert-manager and monitoring resources whose CRDs only appear once the cluster's default apps are running. Upgrades retry 3 times.

### Configuration layering

Each `HelmRelease` gets its values from a `valuesFrom` list that reproduces the App Platform merge order. Later entries win, and Secrets always win over ConfigMaps.

```mermaid
flowchart LR
  d["App defaults<br/>(valuesFile)"] --> e1["extraConfigs<br/>priority &lt; 50"] --> c["cluster values<br/>&lt;clusterID&gt;-cluster-values"] --> e2["extraConfigs<br/>50..100"] --> u["userConfig<br/>ConfigMap, then Secret"] --> e3["extraConfigs<br/>priority &gt; 100"]
```

Set `apps.<app>.userConfig` or `apps.<app>.extraConfigs` in the bundle values to configure a single member app.

### Lifecycle hooks

- `pre-delete`: deletes the `gateway-api-config` HelmRelease first and waits until Flux has uninstalled it, so Envoy Gateway is still running to remove the proxies and the GatewayClass finalizer. Flux ignores `dependsOn` on uninstall. See [`gateway-cleanup-hook.yaml`](../helm/gateway-api-bundle/templates/gateway-cleanup-hook.yaml).
- `pre-upgrade` / `post-upgrade`: migrate clusters from the old App CR based bundle to Flux HelmReleases without reinstalling workloads. See [`app-to-hr-migration-hook.yaml`](../helm/gateway-api-bundle/templates/app-to-hr-migration-hook.yaml).

## The `giantswarm-default` gateway

`gateway-api-config` creates one `GatewayClass` and one `Gateway`, both called `giantswarm-default`, in `envoy-gateway-system`. Envoy Gateway turns the Gateway into an Envoy proxy Deployment and a `LoadBalancer` Service. On CAPA that Service becomes an internet-facing AWS NLB.

```mermaid
flowchart TB
  client(("Client"))
  r53[("DNS zone<br/>&lt;baseDomain&gt;")]
  le["Let's Encrypt"]

  subgraph aws["AWS"]
    nlb["Network Load Balancer<br/>internet-facing, cross-zone<br/>PROXY protocol, health check /healthz"]
  end

  subgraph wc["Workload cluster"]
    subgraph egs["envoy-gateway-system"]
      egc["Envoy Gateway<br/>controller"]
      gc["GatewayClass<br/>giantswarm-default"]
      epc["EnvoyProxy<br/>gatewayclass-giantswarm-default"]
      gw["Gateway giantswarm-default<br/>http :80, https :443 *.&lt;baseDomain&gt;"]
      epg["EnvoyProxy<br/>gateway-giantswarm-default"]
      ctp["ClientTrafficPolicy<br/>PROXY protocol, /healthz"]
      svc["Service type LoadBalancer<br/>external-dns: gateway.&lt;baseDomain&gt;"]
      envoy["Envoy proxy pods<br/>spread across zones"]
      issuer["Issuer<br/>letsencrypt-giantswarm-gateway<br/>(HTTP-01 via the gateway)"]
      cert["Certificate + TLS Secret"]
      mon["PodMonitor + PodLogs<br/>(generated by Kyverno)"]
    end

    subgraph app["app namespace"]
      route["HTTPRoute<br/>parentRef: giantswarm-default"]
      backend["Service + Pods"]
    end

    extdns["external-dns"]
    kyverno["Kyverno ClusterPolicy"]
  end

  gc -- parametersRef --> epc
  gw -- gatewayClassName --> gc
  gw -- infrastructure.parametersRef --> epg
  epg -. "StrategicMerge on top of" .-> epc
  ctp -- targetRef --> gw
  egc -- watches --> gw
  egc -- creates --> svc & envoy
  issuer --> le
  issuer --> cert
  cert -- certificateRefs --> gw
  svc --> extdns --> r53
  kyverno -- "per Gateway of the class" --> mon
  route -- attaches --> gw

  client -- "gateway.&lt;baseDomain&gt;<br/>or app.&lt;baseDomain&gt;" --> r53
  client --> nlb --> svc --> envoy --> backend
```

### What gets created

| Resource | Name | Notes |
| --- | --- | --- |
| `GatewayClass` | `giantswarm-default` | Controller `gateway.envoyproxy.io/gatewayclass-controller` |
| `EnvoyProxy` | `gatewayclass-giantswarm-default` | Class-wide defaults (deployment, HPA, PDB, service) |
| `Gateway` | `giantswarm-default` | Listeners `http` (80) and `https` (443, `*.<baseDomain>`), routes allowed from all namespaces |
| `EnvoyProxy` | `gateway-giantswarm-default` | Per-gateway overrides, merged onto the class `EnvoyProxy`. Sets the NLB annotations, zone spread and readiness listener on CAPA |
| `ClientTrafficPolicy` | `gateway-giantswarm-default` | Only on CAPA with NLB: PROXY protocol and `/healthz` health check |
| `Issuer` | `letsencrypt-giantswarm-gateway` | ACME HTTP-01 solved through the gateway itself |
| `Certificate` | per HTTPS listener | Covers `gateway.<baseDomain>` and any `subdomains` of the listener |
| `DNSEndpoint` | per listener with `subdomains` | CNAMEs pointing at `gateway.<baseDomain>` |
| `ClusterPolicy` | `generate-gateway-monitoring-giantswarm-default` | Kyverno generates a `PodMonitor` and `PodLogs` for every Gateway of this class |

Optional resources: an HTTP to HTTPS redirect `HTTPRoute` (`listeners.http.httpsRedirectEnabled`), `BackendTrafficPolicy` and custom error pages, and chart-managed `ListenerSet`s for more than 64 listeners.

### Exposing an application

Apps attach an `HTTPRoute` to the default gateway. The hostname must match the HTTPS listener (`*.<baseDomain>`). Add its first label (`my-app`) to `gateways.default.listeners.https.subdomains` in the `gateway-api-config` values, so the chart adds it to the listener `Certificate` and creates a DNS record for it.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: my-app
  namespace: my-app
spec:
  parentRefs:
    - name: giantswarm-default
      namespace: envoy-gateway-system
      sectionName: https
  hostnames:
    - my-app.<baseDomain>
  rules:
    - backendRefs:
        - name: my-app
          port: 8080
```

### Request path on CAPA

```mermaid
sequenceDiagram
  participant C as Client
  participant D as DNS
  participant N as AWS NLB
  participant E as Envoy proxy
  participant B as Backend pod

  C->>D: resolve my-app.<baseDomain>
  D-->>C: CNAME gateway.<baseDomain> -> NLB
  C->>N: TCP :443
  N->>E: TCP + PROXY protocol header (client IP)
  E->>E: TLS termination (cert-manager Secret)<br/>match HTTPRoute by host and path
  E->>B: HTTP to backend Service endpoints
  B-->>C: response
```

## Observability

- Envoy proxy metrics: `PodMonitor` generated by Kyverno per Gateway (`/stats/prometheus`), labelled with `gateway_name` and `gateway_namespace`.
- Envoy proxy logs: `PodLogs` generated by Kyverno per Gateway.
- Gateway API resource state: `gateway-api-state-metrics` (for example `gatewayapi_httproute_rule_backend_info`).
- NLB metrics: `cloudwatch-exporter`, when enabled.
- Dashboards and KSM configs live in [gateway-api-monitoring](https://github.com/giantswarm/gateway-api-monitoring).
