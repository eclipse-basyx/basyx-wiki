# Scaling and Failover

DataLink replicas are stateless and run the same configuration. Several replicas share the AIMC submodels through Kubernetes Leases. This works only on Kubernetes. Outside Kubernetes, run one replica.

```yaml
replicas:
  lease: kubernetes   # none (one replica) is the default
  group: datalink     # one group per installation in a namespace
```

The Helm chart sets both when `datalink.replicaCount` is above 1, and adds the Role the Leases need.

## How Replicas Share the Work

```mermaid
flowchart LR
  subgraph k8s[Kubernetes namespace]
    l1[Lease datalink.pod-a] --- a[DataLink pod a]
    l2[Lease datalink.pod-b] --- b[DataLink pod b]
  end
  a -- runs --> m1[AIMC of machine 1]
  a -- runs --> m3[AIMC of machine 3]
  b -- runs --> m2[AIMC of machine 2]
```


Each replica keeps a Lease in the pod's namespace, named `<group>.<pod>` and labeled `basyx.eclipse.org/datalink`. It renews the Lease every 5 s. The Lease duration is 15 s.

The unit of ownership is the AIMC submodel. All mappings of one AIMC run on the same replica. Each AIMC goes to one live replica by rendezvous hashing. When a replica leaves, only its AIMCs move. A replica that joins takes AIMCs only from the others.

Each replica lists all AIMCs and follows all events, but runs only the AIMCs it owns. Before it writes a value, it checks that it still owns the AIMC.

Each installation in a namespace needs its own `replicas.group`. With a shared group, replicas would leave some AIMCs to the other installation, which never runs them.

## Failover

When a replica is killed, the others notice that its Lease is no longer renewed and start its AIMCs. Its mappings move within about 30 s. A replica that stops cleanly deletes its Lease, so the others take over its AIMCs within 7.5 s.

A replica that can not reach the Kubernetes API server stops its mappings at most 12.5 s after its last renewal, before the others take them over. A new replica takes AIMCs only after 15 s. During a rolling update, each new pod's share of the AIMCs pauses for 15 to 20 s. A new pod is ready only once it counts itself as live.

## Requirements

The pod's service account needs the verbs `list`, `create`, `patch` and `delete` on `leases` of `coordination.k8s.io` in its namespace.

Every replica must get all events. Use `feed`, `kafka`, or `mqtt` without a `clientId`. DataLink refuses `amqp` with Leases, since the replicas would share the queue's messages, and `mqtt` with a fixed `clientId`, since the replicas would take over each other's session.

## Per Replica

Limits and requests apply per replica:

* `aas.writes.maxPerSecond` and `devices.writes.maxPerSecond` hold for each replica, so three replicas may write three times as fast.
* AIMCs on different replicas open their own connections to one device. A device that accepts only one connection refuses the others.
* `GET /mappings` and `POST /reload` act on the replica that answers. To reach all of them, call each pod, such as through a headless Service.

## Next

[Run on Kubernetes](./kubernetes.md#stage-3-access-control-and-failover) shows the Helm values.
