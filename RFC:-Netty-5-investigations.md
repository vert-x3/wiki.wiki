# Netty 5 investigation

## Goals

- have a minimal Vert.x based on Netty 5 alpha releases
  - TCP services
  - HTTP/1 services (no WebSocket)
  - PostgreSQL client (tentative)
- determine the major impacts on Vert.x per component
  - API
  - implementation
  - performance
- migration
  - estimate the time and cost to migrate to Netty 5
  - determine a migration strategy to Netty 5 of the Vert.x stack

## Non goals

- migrate Vert.x 4 to Netty 5
- provide a production ready Vert.x based on Netty 5

## Netty 5 knowledge

- Netty 5 release date: TBD
- Netty 5 release strategy: components can be decoupled, e.g MQTT belongs to a different GitHub repository and we don't know whether they will be released together

## Prototype

The vertx-core migration sounds fairly complicated since there are many impacting changes. A bottom-up approach, starting from scratch and copying incrementally features seems a better approach.

Minimal changes to Vert.x core to ease rebase, reuse non Netty related constructs such as futures, etc...

Scoped with the `io.vertx5` package name.

- decouple `Context`,`Future`,`Promise` from Netty 4
- Netty 5 buffer API backed new Vert.x `Buffer`
- Netty 5 event-loop `Context`
- basic TCP server/client

Implementation can be found [at](https://github.com/eclipse-vertx/vert.x/pull/4438)

## Buffers

Netty 5 has major and breaking change in the Buffer API and Buffer reference counting. This [document](https://github.com/netty/netty-incubator-buffer-api/blob/main/RATIONALE.adoc#capacity-and-max-capacity) gives an overview of the changes (some information are not accurate).

### Buffer reuse

The removal of buffer slices is the most impacting change on Vert.x Buffers, indeed it is not possible to have two Netty buffers pointing to the same memory region and thus a buffer has a unique pair of reader/writer offsets. Vert.x buffers are not referenced counted and can be reused multiple times for write operations relying on Netty buffer duplication (a slice) to achieve this.

There are at least two approaches to maintain this behavior with Netty 5

- a Netty buffer can be copied before write which can be expensive from both memory and CPU perspective. This pattern to achieve this in Netty 5 is the use of the new `makeReadOnly()` that should allow shallow copy operations (currently not implemented in Netty 5). It would be quite complicated to use this in Vert.x, since the Vert.x API does not distinguish mutable buffers.
- a Vert.x specific Netty 5 buffer can be implemented with this behavior, this seem possible and Vert.x would rely on this.

### Impacted API

Some operations of the Vert.x Buffer API are not available anymore on Netty buffers

- Endian accessors (e.g `getIntLE`): the document says to that order can be set of the buffer, but the API seem to be missing.
- Vert.s buffer slices: Netty buffer slice is removed

Adaptation will be done on a case by case basis.

