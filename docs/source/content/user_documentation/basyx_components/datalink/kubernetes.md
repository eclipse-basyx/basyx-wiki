# Run on Kubernetes

The `basyx` Helm chart in [eclipse-basyx/charts](https://github.com/eclipse-basyx/charts) deploys DataLink next to BaSyx Go. This page builds a setup in three stages. Stop at the stage you need:

1. DataLink with the AAS Environment of the release, without login.
2. With Keycloak: the admin API checks tokens, and BaSyx Studio calls DataLink as the user who is signed in.
3. With access control on the AAS and two DataLink replicas for failover.

DataLink is in the chart from version 3.20.0 on. The [Helm deployment guide](../../helm/index.md) explains how to install the chart. Set `BASYX_CHART_VERSION` to 3.20.0 or later there.

```mermaid
flowchart TB
  kc[Keycloak] -. user tokens .-> studio[BaSyx Studio]
  kc -. client credentials .-> dl
  studio -- admin API --> dl[DataLink]
  dl -- AIMC, AID, values, event feed --> env[AAS Environment]
  dl -- through the allowlist --> dev[Devices]
```

For CAN assets, see the [socketcand values example](./protocols.md#kubernetes-with-the-basyx-helm-chart).

## Stage 1: DataLink and the AAS Environment

DataLink is off by default. Chart 3.25.0 defaults to DataLink 0.4.1. The example selects 0.5.0 explicitly. Put [queue](./configuration.md#opc-ua-queues) and [freshness settings](./configuration.md#freshness-and-quality) under `datalink.config`. If you pin images by digest, update `datalink.image.digest` too. A digest takes precedence over the tag.

Allow the network of your devices in `datalink.config.allowlist`.

```yaml
aasEnvironment:
  enabled: true

eventing:
  feed:
    enabled: true

datalink:
  enabled: true
  image:
    tag: "0.5.0"
  config:
    allowlist:
      - 10.20.0.0/16
```

From the release, the chart sets:

* `aas.submodelRepository` to the AAS Environment, or to the submodel repository if only that is enabled,
* `events.source: feed`, since the event feed of that service is enabled,
* the admin API on the Service port `datalink.service.port`, 8081 by default.

Everything in `datalink.config` is merged over this and has the same format as DataLink's [configuration file](./configuration.md). Settings are merged key by key, but a list such as `allowlist` replaces the list from an earlier values file. Repeat the whole allowlist when you add a stage in a values file of its own. The chart's DataLink has no admin token or OIDC in this stage, so its admin API serves only the probes and its OpenAPI description.

Check the pod and its mappings:

```bash
kubectl get pods -l app.kubernetes.io/component=datalink
kubectl logs -l app.kubernetes.io/component=datalink
```

### Memory

The chart sets no memory limit for DataLink. If you set one, start with these values for up to 1,000 mappings:

* `512Mi` without Lua transformations,
* `1536Mi` with Lua transformations. This leaves room for [the Lua workers](./transformations.md#memory) at their default limit.

Queues for ordered delivery (`aas.writes.queues`), large values and higher `lua.workers` or `lua.memoryLimitMiB` need more.

```yaml
datalink:
  resources:
    limits:
      memory: 1536Mi # 512Mi without Lua transformations
```

In a [test over eight hours](https://github.com/eclipse-basyx/basyx-datalink/blob/main/benchmarks/reliability/results/memory/README.md) with 1,000 MQTT mappings and 1,000 updates per second, DataLink took about 120 MiB, and up to 240 MiB for a short time when it read all mappings again. With a small Lua transformation in each mapping it took about 295 MiB and up to 470 MiB. The test ran in Docker, not on Kubernetes.

DataLink up to 0.4.0 can take more memory over hours on nodes that have transparent huge pages set to `always`. If you can not upgrade to 0.4.1, set the variable that the newer image has:

```yaml
datalink:
  environment:
    GODEBUG: disablethp=1
```

## Stage 2: Keycloak and BaSyx Studio

With an identity provider (`keycloak.enabled` or `keycloak.issuer`), the chart configures `admin.oidc`. The admin API then accepts the issuer's tokens for the audience `datalink.audience`, `datalink-admin` by default. With the chart's Keycloak, the chart adds the realm roles `datalink-viewer`, `datalink-operator` and `datalink-device`. Give them to users in Keycloak.

```yaml
keycloak:
  enabled: true

basyxStudio:
  enabled: true

datalink:
  enabled: true
  audience: datalink-admin
  studio:
    bind: true
  config:
    allowlist:
      - 10.20.0.0/16
```

DataLink fetches the issuer's keys only over https. Use an https issuer, or set `datalink.config.admin.oidc.jwksUrl` to an https URL.

Studio runs its apps, such as the asset interfaces app, only with `basyxStudio.apps.url` set. That is a separate origin with its own DNS name and certificate, such as `https://{installation}.apps.example.org`. The values file of the chart describes the options.

With an external identity provider, add an audience mapper for `datalink.audience` to Studio's client yourself. The chart adds it only to the client of its own Keycloak.

With `datalink.studio.bind: true`, the default, Studio's derived infrastructure gets DataLink as the connection `datalink` of the asset interfaces app. Studio forwards the token of the user who is signed in, so DataLink checks the user's roles. Only users with `datalink-device` can browse devices, read properties once and run mappings with live data. Give that role only to users who may write AIMC submodels.

A static admin token is possible too, such as from a Secret through `datalink.environment` and `DATALINK_ADMIN_TOKEN_FILE`. Then the chart leaves out OIDC and does not bind Studio to DataLink.

## Stage 3: Access Control and Failover

With ABAC on the AAS services (`abac.enabled: true`), DataLink needs a client of its own at the identity provider. Its rules must let it list the AIMC submodels, read the AIMC, AID, source and sink submodels, and write the sink elements. Create the client in Keycloak, put its secret in a Kubernetes Secret and mount it:

```bash
kubectl create secret generic datalink-client --from-literal=client-secret='<secret>'
```

```yaml
abac:
  enabled: true

datalink:
  enabled: true
  replicaCount: 2
  config:
    allowlist:
      - 10.20.0.0/16
    aas:
      auth:
        oidc:
          tokenUrl: https://basyx.example.com/identity-management/realms/basyx/protocol/openid-connect/token
          clientId: datalink
          clientSecret: { file: /run/secrets/datalink/client-secret }
  volumes:
    - name: client
      secret:
        secretName: datalink-client
  volumeMounts:
    - name: client
      mountPath: /run/secrets/datalink
      readOnly: true
```

A Kubernetes Secret mounted without `subPath` is updated by the kubelet when the Secret changes, and DataLink reads the new value for the next token. Write ABAC rules that let this client write only the sink elements. The [BaSyx Go security page](../go/common/security.md) and [ABAC policy management](../go/common/abac_policy_management.md) describe the rules. If a rule is missing, `GET /mappings` shows the refused reads or writes with 401 or 403.

With `replicaCount` above 1, the chart sets `replicas.lease: kubernetes`, adds a Role for the Leases and mounts the service account token. The replicas share the AIMCs, and a killed replica's mappings move to the others within about 30 s. [Scaling and Failover](./scaling.md) explains how.

### Secrets from Vault

To read device credentials from HashiCorp Vault or OpenBao with the Kubernetes auth method, mount the pod's service account token also with one replica:

```yaml
datalink:
  serviceAccount:
    automount: true
  config:
    vault:
      address: https://vault.example.com:8200
      kubernetes:
        role: datalink
    credentials:
      - aid: urn:example:sm:machine-1:aid
        interface: InterfaceHTTP
        scheme: basic_sc
        origin: http://10.20.1.15:8080
        username: { vault: { path: datalink/machine-1, key: username } }
        password: { vault: { path: datalink/machine-1, key: password } }
```

The Vault role must allow DataLink's service account, with a policy that has `read` on `secret/data/datalink/*`, the data path of the KV version 2 engine `secret`.

## Next

* [Scenarios](./scenarios.md) for event brokers, registries and device protocols.
* [Admin API and Observability](./observability.md) for metrics, traces and the mapping status.
* [Limits](./limits.md) before you rely on DataLink in production.
