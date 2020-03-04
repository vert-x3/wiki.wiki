# Service Proxy message encoding using protobuf

## Goals

* Support protobuf encoding

## Non-Goals

* Support other encodings as hard dependencies of vertx-service-proxy
* Allow the service interfaces with non valid Vert.x JSON types to be used in conjunction with `@VertxGen` and `vertx-lang-js` and `vertx-lang-ruby`
* Allow the same `*Handler` and/or the same `*EBProxy` to handle two different encodings at same time

## Requirements

* Don't do breaking changes the actual features of service proxy, nor the features shared with web-api-service module (which should be refactored accordingly with the changes in service-proxy module)
* protobuf encoding must be an opt-in feature

## Decouple the encoding/decoding code generation in order to support other encodings than JSON

Today the generated code that performs the encoding in `*EBProxy` and the decoding in `*Handler` of the message is tightly coupled to Vert.x JSON types.
In Vert.x 4 a new feature, called [Json mapper](https://github.com/vert-x3/vertx-codegen#json-mappers), will allow users to define for parameters and return types which are not valid Vert.x JSON types, a method to convert them back and forth to Vert.x JSON types. However, we would like to cover use cases where a user wants to encode the full message without using JSON at all, but using another encoding like using protobuf or avro

Given a service interface that defines the method `public void foo(UUID uuid, ZonedDateTime time)`, the code generated in the `*Handler` that performs the actual decoding is:

```java
String action = msg.headers().get("action");
JsonObject body = msg.body();
switch (action) {
  case "foo":
    service.foo(
      MyMapper.readUUID(body.get("uuid")),
      MyMapper.readZonedDateTime(body.get("time"))
    );
}
``` 

In particular this code performs two actions:

* Routing of the request based on the `action` header in the event bus message
* Decode the message

We want to decouple these two concepts in the generator and provide an abstraction that allows to plug other encodings, generating a code like:

```java
String action = msg.headers().get("action");
Buffer buffer = msg.body();
switch (action) {
  case "foo":
    service.foo(read(body, 0, UUID::parseFrom), read(body, 1, ZonedDateTime::parseFrom));
}
```

Where the code that generates the logic to read the `action` header and choose the method to invoke is always the same, but the actual decoding logic depends on encoding chosen. 

Same applies for `*EBProxy` code generation. 

## Implement protobuf encoding

After we have the abstraction, we can define and implement a protobuf encoding which can encode/decode messages directly using protobuf, without going through JSON. This should be an opt-in feature. 
