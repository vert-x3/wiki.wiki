Vert.x Web has a new experimental api `RoutingContext#respond()`. This Method is a helper for chaining vert.x Future or future like results to a web handler. Unlike other methods, this specific method is very opinionated as it attempts to address common use patterns and reduce boilerplate code.

### Current rules (4.0.x)

1. When the result of the `Future` is `null` the status code is `204` and no content is returned.
2. When the result of the `Future` is an instanceof `Buffer` then the header `Content-Type` is set to `application/octet-stream` and status code is 200.
3. When the result of the `Future` is an instanceof `String` then the header `Content-Type` is set to `text/html` and status code is 200.
4. Otherwise, the result of the `Future` is passes to `RoutingContext#json()` which will add the content type `application/json` with status code 200.

### RFC

#### 201 Status code

It is a common best practice to return `201` as status code for successful `POST/PUT/PATCH` responses. This means that the HTTP verb should be taken into consideration when dealing with successful responses.

The question we need to still address is the case of `null`.  Should we override the default value of `204` no content (for these HTTP verbs too?)

#### Codec support

Any non `String/Buffer` result will be assumed to be `JSON`, we should try to reuse the codec functionality used in `vertx-web-client` to perform custom content encoding. 

The current implementation assumes that all non `Buffer` or `String` data is a `JSON`. A hypothetical API would be:

```java
ctx.respond(Codec.XML, ctx -> db.findProductById(ctx.get("productId")))
```

In this case, the codec would be responsible to provide the header `Content-Type` value as well as perform the encoding from `Object` to `Buffer`. In this case, the previous rules would still apply however the default content type header values would always be replaced by the codec one.

#### Streaming support

`ReadStream` is not supported ATM, we could easily allow it thanks to a `Pipe`. The main problem to address would be how to handle content encoding.

1. We either assume that `stream`s are opaque and just pipe without setting any specific content-type
2. We need to build on top of the previous item (`CODEC`s)
