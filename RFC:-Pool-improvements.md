## Introduction

Vert.x requires to use a pool for clients.

Vert.x uses several pool implementations

- HTTP client pool: the most complete pool which was written a few years ago. This pool is also used by the Redis client.
- SQL client pool: a simple pool
- Mail client pool: a pool that was written a long time ago

The HTTP client pool has a few limitations that we need to circumvent:

- currently coupled to an event-loop, this is fine currently but it prevents the pool to use for a shared pool (e.g `createSharedHttpClient(...)`
- no timeout acquisition

## Goals

- The pool can use multiple event loops (the current pool uses a single event loop)
- The client can specify an event loop to use and the pool should do a best effort to use it but does not have to
- The pool can handle connections with a configurable concurrency, i.e the same connection can be borrowed multiple times from the pool
- Acquisition timeout
- SQL pool and Mail client pool reuse the pool

## Non goals

Not identified for now

## Implementation

WIP https://github.com/eclipse-vertx/vert.x/pull/3731

## Resources

A few useful resources to read that impact this effort:

- [Pool Javadoc](https://github.com/eclipse-vertx/vert.x/blob/master/src/main/java/io/vertx/core/net/impl/clientconnection/Pool.java#L25)
- [Connection racy delivery bug](https://github.com/eclipse-vertx/vert.x/issues/2773)
