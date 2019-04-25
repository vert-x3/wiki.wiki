== Connect options

Vert.x network client expose arguments details for TCP connections such as `host`, `port` and `sni` name.

=== Goal

Group arguments defining how to connect to a server in a `io.vertx.core.net.ConnectOptions` data object:

- Improve reusability
- Encapsulation
- Handle unix domain sockets

=== Use cases

==== TCP client

`ConnectOptions` would primarily uses in `NetClient`:

```java
// Existing
void connect(int port, String host, Handler<AsyncResult<NetSocket>> connectHandler);
void connect(int port, String host, String serverName, Handler<AsyncResult<NetSocket>> connectHandler);
void connect(SocketAddress remoteAddress, Handler<AsyncResult<NetSocket>> connectHandler);
void connect(SocketAddress remoteAddress, String serverName, Handler<AsyncResult<NetSocket>> connectHandler)

// New one
void connect(ConnectOptions options, Handler<AsyncResult<NetSocket>> connectHandler);
```

==== HTTP client

The HTTP client has a `RequestOptions` that plays a similar role for HTTP. `RequestOptions` would now extend `ConnectOptions` and the server related fields be removed.

=== Unix domain sockets

The `ConnectOptions` would allow to specify the `host` and `port`. In addition it can expose the path for unix domain sockets. When the path is specified, this would take over host and port.

As consequence HTTP client will support unix domain socket connections when using connect options.

