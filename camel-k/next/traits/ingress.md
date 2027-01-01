# Ingress Trait

> For AI tools: https://camel.apache.org/llms.txt is the index of the Camel documentation, with the current versions.

The Ingress trait can be used to expose the service associated with the integration to the outside world with a Kubernetes Ingress.

It’s enabled by default whenever a Service is added to the integration (through the `service` trait).

This trait is available in the following profiles: **Kubernetes**.

## Configuration

Trait properties can be specified when running any integration with the CLI:

```console
$ kamel run --trait ingress.[key]=[value] --trait ingress.[key2]=[value2] integration.yaml
```

The following configuration options are available:

  
| Property | Type | Description |
| --- | --- | --- |
| `ingress.enabled` | `bool` | Can be used to enable or disable a trait. All traits share this common property. |
| `ingress.ingressClassName` | `string` | The Ingress class name as defined by the Ingress spec See [https://kubernetes.io/docs/concepts/services-networking/ingress/](https://kubernetes.io/docs/concepts/services-networking/ingress/) |
| `ingress.annotations` | `map[string]string` | The annotations added to the ingress. This can be used to set controller specific annotations, e.g., when using the NGINX Ingress controller: See [https://github.com/kubernetes/ingress-nginx/blob/main/docs/user-guide/nginx-configuration/annotations.md](https://github.com/kubernetes/ingress-nginx/blob/main/docs/user-guide/nginx-configuration/annotations.md) |
| `ingress.host` | `string` | To configure the host exposed by the ingress. |
| `ingress.path` | `string` | To configure the path exposed by the ingress (default `/`).
Deprecated: In favor of `paths` - left for backward compatibility.

 |
| `ingress.paths` | `[]string` | To configure the paths exposed by the ingress (default `['/']`). |
| `ingress.pathType` | `k8s.io/api/networking/v1.PathType` | To configure the path type exposed by the ingress. One of `Exact`, `Prefix`, `ImplementationSpecific` (default to `Prefix`). |
| `ingress.auto` | `bool` | To automatically add an ingress whenever the integration uses an HTTP endpoint consumer. |
| `ingress.tlsHosts` | `[]string` | To configure tls hosts |
| `ingress.tlsSecretName` | `string` | To configure tls secret name |
| `ingress.tlsCertManagerAuto` | `bool` | To automatically discover and configure a cert-manager Issuer or ClusterIssuer for TLS certificate issuance, in place of manually providing a secret. |
| `ingress.tlsIssuerName` | `string` | The name of the cert-manager Issuer or ClusterIssuer to use for automatic TLS certificate issuance. If set, cert-manager availability and the issuer’s existence are verified, bypassing auto-discovery. |
| `ingress.tlsIssuerKind` | `string` | The kind of the cert-manager issuer to use: `Issuer` (namespaced) or `ClusterIssuer` (cluster-scoped). Defaults to `ClusterIssuer` when tlsIssuerName is set without a kind. |
> **Note**
> the variable names are "snake case" if you’re using in `kamel` CLI, for example `trait.myParam` has to be translated as `-t trait.my-param`

## Cert-manager example

The Ingress trait can ask [cert-manager](https://cert-manager.io) to issue the TLS certificate for the exposed host. This requires cert-manager to be installed in the cluster, as described in the documentation.

The following example enables the automatic discovery of a cert-manager Issuer or ClusterIssuer for the host `cert-manager-it.example.com`:

```console
$ kamel run --trait ingress.enabled=true \
    --trait ingress.host=cert-manager-it.example.com \
    --trait ingress.tls-cert-manager-auto=true \
    integration.yaml
```

With `tls-cert-manager-auto` enabled, the trait discovers an available ClusterIssuer and annotates the generated Ingress with `cert-manager.io/cluster-issuer`. cert-manager then populates the TLS secret named `<integration-name>-tls` with `tls.crt` and `tls.key` for the configured host.

To select a specific issuer instead of relying on auto-discovery, set `tls-issuer-name` and, when it is a namespaced Issuer, `tls-issuer-kind`:

```console
$ kamel run --trait ingress.enabled=true \
    --trait ingress.host=cert-manager-it.example.com \
    --trait ingress.tls-issuer-name=selfsigned-cluster-issuer \
    --trait ingress.tls-issuer-kind=ClusterIssuer \
    integration.yaml
```