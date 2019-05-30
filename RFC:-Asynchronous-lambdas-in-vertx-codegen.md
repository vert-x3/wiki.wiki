# Asynchronous lambdas in vertx-codegen

Allow vertx-codegen to manage methods with functional interfaces with asynchronous results as parameters.

## Expected result

The expected result is to improve the lambda support in RxJava (and possibly in Kotlin coroutines too) 

## Use cases

The primary use case is to add to vertx-web `Route` interface a handler that removes the necessary boilerplate to write the response. The not definitive ideas are:

* A json handler that maps `RoutingContext` to `Object`, where `Object` is a Json type. Then a real handler writes the response using the asynchronous result. If the async result fails, then the routing context fails with the provided exception 
* A more generic handler that maps a `RoutingContext` to `Response` or similar, that encapsulates status code, content-type and body. An example is: https://github.com/vert-x3/vertx-web/tree/rfc-async-lambda-handlers

An example usage of json handler with Rx could be:

```java
route
  .handler(BodyHandler.create()) // Normal vertx-web handler
  .jsonHandler(rc -> Single.just(new JsonObject()))
```

## Proposal

My proposal is to recognize in vertx-codegen a particular type as an asynchronous lambda. We could accept as an asynchronous lambda one (or both) of these:

* `Function<T, Future<R>>`
* `BiConsumer<T, Handler<AsyncResult<R>>>`

So the following method:

```java
void handler(Function<RoutingContext, Future<Object>> fn);
```

or

```java
void handler(BiConsumer<RoutingContext, Handler<AsyncResult<Object>>> consumer);
```

should be translated in RxJava like:

```java
void handler(Function<RoutingContext, Single<Object>> fn);
```

and in Kotlin (with coroutines) like:

```kotlin
fn handler(val fn: suspend RoutingContext -> Object);
```