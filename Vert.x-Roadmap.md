This document present the Vert.x projects global roadmap for the next releases.

* [4.0](#vertx-40)
* [3.7](#vertx-37)

Disclaimer: this road-map is not written in stone and might evolve over time. It reflects the actual commitments that the community is able to sustain and does not exclude additional contributions.

## Vert.x 4

- Vert.x 4 modernizes a few important aspects of Vert.x 3 and breaking changes can be expected
- Breaking changes should be kept minimal and used when it is necessary
- 3.x users will have an easy and documented migration path

- dual asynchronous programming model `CompletionStage` / callback
- split package removal
- tracing
- focus on backend clients usability and offering

### CompletionStage support (4.0)

The asynchronous programming model will evolve to support `CompletionStage` in addition of the callback approach. It is a fundamental change for users and thus the callback model will remain (in addition a portion of our users are fine with callbacks according to a survey).

Asynchronous methods are overloaded with a `CompletionStage` variant:

```java
Future<T> asyncMethod(String s);
void asyncMethod(String s, Handler<AsyncResult<T>>);
```

Most Vert.x asynchronous methods can be migrated to this. There are a few edge cases to care about:

- `EventBus#send(String, Object)` and `EventBus#send(String, Object, Handler<AsyncResult<Message>>)` don't have the same semantic
- `HttpClient` methods are `Handler` based and not `Handler<AsyncResult>` based

Composing a resolved future should trampoline on the event loop instead of doing a direct execution, in order to provide a non-racy model that people can reason about.

Polyglot is affected since the new programming model needs to be translated into other languages.

- Java API languages shall be fine out of the box
- Ruby, JS should have their model upgraded to a promise or keep the original wrapping?
- Code translation needs to be adapted as well

### JSON improvements 4.0

#### Jackson

- Currently, Jackson exposed publicly
  - Jackson data-binding is the culprit
  - Many CVEs
  - Bloated JPMS modules (java.desktop module)
  - Works with native images? (YES and NO)
- 2 potential solutions
  - Solution 1: make only Jackson data-binding classpath optional
  - Solution 2: make Jackson optional
    - Need solution for data-binding (jsoniter)
    - Need solution for json streaming (actson?)

##### Proposal

- Encapsulate Jackson so the API is not exposed publicly
  - Need a replacement for TypeReference
- Make data-binding optional to avoid CVEs
  - Define SPI for POJO mapping
  - Handle data object out of the box?
  - Extra jar for data-binding?

##### Performance improvements

Drop unnecessary rewrapping  of map/list/byte[]/date on put/add that can consume resource when used on the hot path

#### JSON codec

- Currently, the event-bus service proxies are required to use the data object type for transferring custom types
- Extend the notion of Data Objects to map any possible type to JSON

### Tracing (4.0)

It is sometimes necessary for third-party libraries to follow the flow of an asynchronous program. Traditionally such libraries rely on thread local storage to achieve it. Libraries falling in this category are most notably:

- distributed tracing integration
- thread local storage
- [MDC logging](https://logback.qos.ch/manual/mdc.html)

Vert.x shall provide support for tracing of its asynchronous flows to enable these use cases.

See this [RFC](https://github.com/vert-x3/wiki/wiki/RFC:-context-tracing) for the details.

### Local version of shared data structures (4.0)

When Vert.x is clustered, AsyncMap, Lock and Counter are always distributed.

Sometimes you just need a local AsyncMap, Lock or Counter and you don’t want to pay the price (latency) of clustering.

### Clustering (4.0)

Revisit clustering to address some limitations.

The goals for this effort are as follows:

- enable smart routing of messages
- clearly separate concerns (delivery, routing, storage) to get a moderate level of complexity
- avoid code duplication across clustering SPI implementations
- lower the bar for clustering SPI implementation
- cohesive configuration

See [RFC: clustering SPI revisited](https://github.com/vert-x3/wiki/wiki/RFC:-clustering-SPI-revisited)

### Infinispan cluster manager improvements (4)

Provide an alternative cluster manager implementation as a client of a separate data grid:

- JGroups for discovery/membership
- Infinispan client for data storage

This should improve startup time (no rebalancing) and memory footprint (no data stored on the node) by a great margin.

### AMQP Client (4.0)

An AMQP client that replaces the 3.x AMQP bridge

- Allow configuring AMQP links options without diving too much in the protocol
- Can be used in non pure-Vert.x application

### Kafka  Client

#### Admin client (4.0)

The current admin client uses the Scala based admin client, there is a new admin client written in Java. We aim to drop the Scala version and use the Java version instead of using the asynchronous version. For the initial version, the same features should be supported, other features can be added later or contributed easily.

#### Producer (4.0)

The idiomatic way to send records is to use a `send` method. Currently, the producer uses the `write` method inherited from `WriteStream`. A simple new `send` method that delegates to write will be added and the documentation will use it instead of write.

### ES4X (4.0)

* NPM first
  * Modules hosted on npm instead of maven central
  * TypeScript definition files bundled (hinting + intellisense)
  * Just Works(™) with modern IDEs 
* Benefits
  * Normal workflow for JS developers
  * Less maintenance (just 1 maven artifact)

Todo: determine where it should live.

### Vert.x Web

### OSGi (4.0)

OSGi is quite difficult to maintain and it is preferable to not continue supporting it in v4.

#### Split package resolution (4.0)

The package `io.vertx.ext.web.templ` is split between `vertx-web` and every engine implementation.

- In 3.6 each engine is deprecated and the interface is copied to its own package. 
- in 4.0 the deprecated interface is removed

#### Redis backed session (4)

Port old yoke Redis store as a quick win.

#### Router performance improvement (4)

todo

#### Sub router improvements (4)

Sub-routers can be fixed using the same API. To achieve this the path evaluation is split into several steps

e.g for `/a/b/c/d`

- partial evaluation at the parent `/a/b/*`
- the child continues the evaluation `/c/*`

#### Handler merge (4.0)

Some handlers are fine-grained and are anyway always used together

- Session + UserSession
- OAuth2/OIDC + JWT

### gRPC (4.0)

Goals: simplify the integration of gRPC in Vert.x, we don't want to use the same version of Netty than `grpc-netty` uses.

Actions:
- Drop custom reactive-grpc compiler
- Use shaded grpc-netty version

### Removals (4.0)

List of project dropped after 3.x

- vertx-rx-js
- vertx-rx-groovy
- vertx-mysql-postgres-client
- vertx-jca
- vertx-embedded-mongo-db: provides a way to start / stop mongo embedded as a vertx service, it is not really needed and worth to support
- vertx-client-services: in practice client services (Mongo, Consul and Mail) are not much used and instead people use clients
- vertx-lang-ceylon
- vertx-amqp-bridge
- vertx-camel-bridge (TBD)
- vertx-maven-service-factory (TBD)
- vertx-service-factory (TBD)
- vertx-http-service-factory (TBD)

### Infinispan Client (4)

A new module in the vertx-infinispan project that provides a lightweight / simple client for Infinispan based on the HotRod Java client

- Polyglot client (including RxJava)
- Manages the HotRod thread / Vert.x context switch
- Compatibility with SharedData API
- Client listeners
- Continuous queries

## Vert.x 3.7

### Core

- deprecate `EventBus#send(..., Handler<AsyncResult<T>>)` for `EventBus#request(..., Handler<AsyncResult<T>>)`

### MQTT

MQTT over WebSocket community contribution for the server, try to get a client version as well.

### Cassandra Client

#### Redesign client lifecyle

As of 3.6, Cassandra clients can be shared or non shared.
Before querying, the user must invoke `connect`.
There is no method for the user to _close_ a client, it can only be _disconnected_.

This lifecycle design is not aligned with the rest of Vert.x stack and does not fit well the typical Vert.x application model (with different verticles, possibly multiple instances).

Most Vert.x data clients work as follows:

- client connects automatically on first request
- client disconnects automatically when calling `close` (immediately if non shared or later if other shared clients are still running)
- `close` method is idempotent (user may invoke it any time in verticle code and yet undeploying the verticle later will not eagerly disconnect another shared client still running)

#### Mapping manager

Provide a vertxy version of the Datastax driver mapping manager (row/object mapper).

#### Collector API

Provide a method on `ResultSet` which allows to consume with a Java collector (cf. the Reactive Pg driver).

### Vert.x Web

#### GraphQL support

Based on the [graphql-java](https://github.com/graphql-java/graphql-java) library, a GraphQL handler for:

- GET and POST requests
- request batching (POST-only)
- websocket transport (compatible with [apollo-link-ws](https://www.apollographql.com/docs/link/links/ws.html))

### Detyped Redis client 

The 3.x client provides a type-API modeled after Redis commands, this makes a strong coupling between the client API and the Redis version.

An _untyped_ version of the client will provide a more generic framework for interacting with Redis and the client version will be independent of the Redis server version.

```java
Redis redis = Redis.create(vertx);
redis.open(SocketAddress.inetSocketAddress(6379, "localhost"), open -> {
  if (open.succeeded()) {
    redis.send("set", Args.args().add("key").add("value"), ar -> {
      ...
    });
  }
});
```

The _untyped_ API will also provide better `Buffer` support to minimize conversions.

### Stream pipe API

The API in Vert.x v3 for transferring stream with back-pressure is the pump API. This API has several limitations (it does not handle stream termination or error, it requires extra bookkeeping when piping to an asynchronous stream) and remains low level.

See this [RFC](https://github.com/vert-x3/wiki/wiki/RFC:-Stream-pipe-API) for the details.