# Clustering implementation for Kubernetes

As of Vert.x 4.0, clustering on Kubernetes is possible with some of the existing cluster manager implementations.
For example:

- Infinispan: https://vertx.io/docs/vertx-infinispan/java/#_configuring_for_kubernetes
- Hazelcast: https://vertx.io/docs/vertx-hazelcast/java/#_configuring_for_kubernetes

How does it work?
These cluster managers have a pluggable discovery mechanism.
Users have to configure the cluster manager so that it relies on the appropriate discovery plugin.

## Limitations

When users deploy applications to Kubernetes, they usually have a few expectations which, currently, are not fulfilled.

### Application startup time

When a new pod is created, it must join the cluster.
The process is the following:

- discover other members
- establish the node as new member
- re-balance or replicate cluster data

It takes usually a few seconds before the cluster manager is ready and Vert.x does not do anything until then.

### Memory footprint

The cluster manager runs in the same process as the user application.

Consequently, the container has in memory:

- the code of the cluster manager
- the data that is either distributed or replicated in the cluster manager.

### Traffic control with readiness probes

On Kubernetes, [readiness probes](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#when-should-you-use-a-readiness-probe) are used to determine when a pod is able to receive traffic.

Then cluster manager discovery plugins for Kubernetes rely on [headless DNS services](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services), but it must not account for pods that are not ready.
Otherwise, the cluster view would not be consistent.

Therefore, we cannot control which node can receive EventBus traffic by configuration of readiness probes.

### Scaling up and down quickly

With an embedded cluster manager, the Vert.x application becomes effectively stateful.

An important implication is that cluster nodes cannot be added/removed _en masse_.
Otherwise the cluster manager may think a network partition occurred.

## Proposal

The goal of this proposal is to address the limitations listed above.

POC: TODO

### Discovery / Membership

Headless service as single source of truth.

TODO: expand

### Storage

Remote with Infinispan Client.
Infinispan Server can be created with the Infinispan operator.

TODO: expand
