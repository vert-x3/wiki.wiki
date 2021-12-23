Vert.x web offers a very flexible application-composition framework with its `Router`, `Route` and `Handler`s. However, it requires some training for users to define the routes in the right order.

## The Problem

One of the issues that a misconfiguration can create is to open the door to a few of [OWASP Top 10](https://owasp.org/Top10/) issues:

* A04:2021 - Insecure Design
* A05:2021 - Security Misconfiguration

Let's start with a few examples to clarify the problems. Imagine you have the following router:

```java
Router router = Router.router(vertx);

router.route("/eventbus/*")
  .subRouter(SockJSHandler.create(vertx).bridge(new SockJSBridgeOptions()))
  .handler(CorsHandler.create());
```

For the untrained eye, this may look correct. A wildcard route that will handle `SockJS` traffic and will enforce `CORS` headers to secure the communication channel between the application and the `User-Agent`.

In fact, the example above **is wrong**. `SockJS` will generate default `CORS` headers when the `CORS` handler is not present and will terminate the route execution before even it reaches the `CORS` handler.

Another example would be:

```java
Router router = Router.router(vertx);

router.post("/echo")
  .handler(ctx -> ctx.end(ctx.body().asJsonObject()))
  .handler(BodyHandler.create());
```

Again, the application will start, but the user handler will **always** return `null`. Regardless of the body data sent with the request.

`BodyHandler` should be registered `ASAP` in the route as described in the docs, yet, one of the very popular questions on the forums for new users.

A final example:

```java
Router router = Router.router(vertx);

router.route()
  .handler(SessionHandler.create(SessionStore.create(vertx)))
  .handler(AuthorizationHandler.create(RoleBasedAuthorization.create("my-role")))
  .handler(OAuth2AuthHandler.create(vertx, OAuth2Auth.create(vertx, new OAuth2Options().setClientId("test-id"))));
```

The mistake here is that `Authz` will always fail. Even though there is a `SessionHandler` that should keep the state, `Authz` requires a already present `User`. A user is populated by a `Authn` handler and persisted by the `SessionHandler`, however, we're trying to assert the `Authz` before a `Authn` set a user.

## The proposals

### Definitions

The proposal is a fully backwards compatible (source code level) to the current APIs. Currently, we have a large collection of handlers. We will classify these handlers in 7 groups:

1. PLATFORM
2. SECURITY_POLICY
3. SESSION
4. REQUEST
5. AUTHENTICATION
6. AUTHORIZATION
7. USER

#### Platform

Platform handlers are handlers that enhance the platform, to perform analytics or metrics, for example:

* LoggingHandler
* TimeoutHandler
* ...

All these interfaces will extend a marker interface `PlatformHandler` which should look like:

```java
@VertxGen(concrete = false)
public interface PlatformHandler extends Handler<RoutingContext> {
}
```

Which means that code will remain source compatible.


#### Security Policy

A Security Policy is mostly handlers that define HTTP security headers, while they could be mounted earlier, some may depend on a `Session` or `Body` so for safety they should be mounted after `Platform` ones. Examples:

* CORSHandler
* CSPHandler
* HTSTHandler
* ...

All these interfaces will extend a marker interface `SecurityPolicyHandler` which should look like:

```java
@VertxGen(concrete = false)
public interface SecurityPolicyHandler extends Handler<RoutingContext> {
}
```

#### Session

This is the regular `SessionHandler`. This is a high-priority handler, so it enforces to be mounted at a high order.

> NOTE: Should we rely on the builtin interface? This will block custom session handlers unless they also implement the `SessionHandler` interface

#### Request

These are handlers that further enhance or validate the request. These are high-priority handlers, so we must enforce them to be mounted at a high order. It also covers other handlers that have dependencies on the ones above:

* BodyHandler
* CSRFHandler (depends on a session, but it's irrelevant if mounted before or after BodyHandler)

All these interfaces will extend a marker interface `SecurityPolicyHandler` which should look like:

```java
@VertxGen(concrete = false)
public interface RequestHandler extends Handler<RoutingContext> {
}
```

#### Authentication

Any handler that extends the already existing `AuthenticationHandler`.

#### AuthorizationHandler

Any handler that extends the already existing `AuthorizationHandler`.

#### User

Any user-defined handler is automatically of type `USER`. No marker interfaces needed.

### Details

In the `RouteState` we shall have the following extra code:

```java
  enum Priority {
    PLATFORM,
    SECURITY_POLICY,
    SESSION,
    REQUEST,
    AUTHENTICATION,
    AUTHORIZATION,
    USER
  }

  private static Priority weight(Handler<RoutingContext> handler) {
    if (handler instanceof PlatformHandler) {
      return Priority.PLATFORM;
    }
    if (handler instanceof SecurityPolicyHandler) {
      return Priority.SECURITY_POLICY;
    }

    // the next 2 entries (session, request) should match explicit handlers
    // Not sure if this is a good idea as users may have their own implementation
    if (handler instanceof SessionHandler) {
      return Priority.SESSION;
    }
    if (handler instanceof RequestHandler) {
      return Priority.REQUEST;
    }

    if (handler instanceof AuthenticationHandler) {
      return Priority.AUTHENTICATION;
    }
    if (handler instanceof AuthorizationHandler) {
      return Priority.AUTHORIZATION;
    }

    return Priority.USER;
  }
```

The choice of using instance of for these marker interfaces allows native image compilers to not miss any code due to reflection, plus the decision of using marker interfaces will reduce the area of reachable code during the static code analysis.

During the addition of the handler to the route, we should do:

```java
int len = newState.contextHandlers.size();

if (len > 0) {
  final Priority weight = weight(contextHandler);
  Priority iterWeith = weight(newState.contextHandlers.get(len - 1));
  if (iterWeith.ordinal() > weight.ordinal()) {
    String message = "Cannot add [" + weight.name() + "] handler to route with [" + iterWeith.name() + "] handler at index " + (len - 1);
    // when assertions are enabled, throw AssertionError to signal that the implementation is not correct
    assert false : message;
    LOG.warn(message);
  }
}
```

While it could be understandable to throw a `IllegalStateException` when the kind of handler being added isn't valid, it would introduce a major behavior breaking change. To avoid this, I'm proposing to use `assert` which will allow developers to triage bugs at development / test time and will just `LOG` warnings at runtime.

### Followup

* https://github.com/vert-x3/vertx-web/pull/2091


