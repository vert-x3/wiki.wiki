Vert.x web offers a very flexible application-composition framework with its `Router`, `Route` and `Handler`s. However, it requires some training for users to define the routes in the right order.

## The Problem

One of the issues that a misconfiguration can create is to open the door to a few of [OWASP Top 10](https://owasp.org/Top10/) issues:

* A04:2021 - Insecure Design
* A05:2021 - Security Misconfiguration

### Insecure Design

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

### Security Misconfiguration

The second issue relates to misconfiguration. This affects all security handlers that require callbacks (e.g.: OAuth2/Webauthn/OTP/...)

To illustrate the problem, consider the following application:

```java
    OAuth2Auth oauth2 = OAuth2Auth.create(vertx, new OAuth2Options()
      .setClientId("client-id")
      .setFlow(OAuth2FlowType.AUTH_CODE)
      .setClientSecret("client-secret")
      .setSite("http://localhost:10000"));

    OAuth2AuthHandler oauth2Handler = OAuth2AuthHandler.create(vertx, oauth2, "http://localhost:8080/callback");

    // setup the callback handler for receiving the callback
    oauth2Handler.setupCallback(router.route("/callback"));

    // protect everything under /protected
    router.route("/protected/*").handler(oauth2Handler);
```

From a developer point of view, there are 2 major concerns here. The creation of the handler requires a URL origin to inform about the callback location: `http://localhost:8080/callback`. This URL must refer to a route in this application, but in fact it is currently only used to validate the origin of the incoming requests.

Then, there is a `setupCallback` call that takes a route. The path should match the previously configured URL, but nothing can really be stated as the route can be mounted on a sub router, and we can only assume that the path matches the end of the configured URL.

This issue isn't problematic from a OWASP Top 10 perspective because if the configuration is incorrect, the application will still be secure and deny all incoming requests.

The second issue is the call `setupCallback()` itself. Given that the handler is created with a builder pattern, a developer may have forgotten to write it and to the human eye, the application looks correct. Given that the callback isn't required all the time, no errors are raised during compile or startup.

The change we should implement is change the internal behavior of the methods:

* `OAuth2AuthHandler#setupCallback(Route)`
* `OtpAuthHandler#setupRegisterCallback(Route)`
* `OtpAuthHandler#setupCallback(Route)`
* `WebAuthnHandler#setupCredentialsCreateCallback(Route)`
* `WebAuthnHandler#setupCredentialsGetCallback(Route)`
* `WebAuthnHandler#setupCallback(Route)`

This will also address a problem with routes shading each other. For example:

```java
    router.route("/protected/*")
      .handler(
        OAuth2AuthHandler
          .create(vertx, oauth2, "http://localhost:8080/callback")
          .setupCallback(router.route("/callback"));
```

This has a problem that due to the order this code is executed, the oauth2 handler is added to the router, and after it creates the callback route which is added **after** to the router. In other words, the callback is now behind the oauth2 handler which means that to reach it, the callback itself needs to be secure, which is not possible.

## The proposals

### A04:2021 - Insecure Design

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

#### Followup

* https://github.com/vert-x3/vertx-web/pull/2091

### A05:2021 - Security Misconfiguration

The proposal here is to introduce an internal interface:

```java
interface OrderListener {
  void onOrder(int order);
}
```

The handlers that require to know the current handler holder should implement this interface. When the handler is being added to the chain, the `order` of the caller is passed to down (as a configuration step) which will allow the callbacks to be set up with the right order.

The only problem here is that changing the order should not be allowed as once a callback is added to the route the order is locked. Also, one cannot assume that `enable/disable` of a parent handler will propagate the state down to the callback. Would this be desired?

#### Followup

* https://github.com/vert-x3/issues/issues/587
