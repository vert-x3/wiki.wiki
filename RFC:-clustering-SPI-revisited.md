# Clustering SPI revisited

As of v3, the clustering SPI provides 3 different features:
- cluster-wide shared data (maps, counters, locks)
- storing clustered event bus data (multimap) and round-robin selection for sending (`ChoosableIterable`)
- storing HA data (sync map)

## Limitations

In v4, we would like to revisit clustering to address some limitations.

### Delivery strategy

The multimap storage and `ChoosableIterable` retrieval does not allow to pick a recipient in a smart fashion.

For example, it cannot take into account:

- the number of consumers registered on a node or different node capacities
- the state of other nodes (health checks)
- the deployment site (rack affinity)

Also, it uses only the event bus address to select a recipient, thus making partitioning inconvenient (many addresses registered).

Eventually, having `ChoosableIterable` implemented in the cluster manager leads to:

- duplication of `ChoosableSet` or
- an extra effort for the SPI implementor

### Configuration

The clustering SPI does not define anything related to configuration.
The `EventBusOptions` let you set host/port and security for message transport, but cluster manager configuration is either loaded from the classpath or specified via system properties.

Also, many users have complained about address/interface selection. Vert.x and the cluster manager operate independently in this area, and very often choose different addresses by default.

## Goals

The goals for this effort are as follows:

- enable smart routing of messages
- clearly separate concerns (delivery, routing, storage) to get a moderate level of complexity
- avoid code duplication
- lower the bar for clustering SPI implementation
- cohesive configuration

## Proposal

POC branch: https://github.com/tsegismont/vert.x/tree/clustering-spi-v4

