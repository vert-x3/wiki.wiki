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

Another use case could be `CircuitBreaker#execute` method. The method should be translated from `CircuitBreaker.execute(Handler<Future<T>> h)` to RxJava 2 `CircuitBreaker.execute(Supplier<Single<T>> s)`.
An example usage could be:

```java
cb.execute(() -> Single.just("completed"));
```

## Proposal

My proposal is to recognize in vertx-codegen a particular type as an asynchronous lambda. We define two different asynchrous lambdas:

* Asynchronous function
* Asynchronous supplier

### Asynchronous function

The following parameter signature must be recognized as an _asynchronous function_:

```java
void method(Function<T, Future<R>> fn);
```

should be translated in RxJava like:

```java
void method(Function<T, Single<R>> fn);
```

and in Kotlin (with coroutines) like:

```kotlin
fn method(val fn: suspend T -> R);
```

### Asynchronous supplier

The following parameter signature must be recognized as an _asynchronous supplier_:

```java
void method(Handler<Future<T>> fn);
```

should be translated in RxJava like:

```java
void method(Supplier<Single<T>> fn);
```

and in Kotlin (with coroutines) like:

```kotlin
fn method(val fn: suspend () -> T);
```

