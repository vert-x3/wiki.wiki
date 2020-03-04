# Service Proxy refactoring & support other encoding/decoding mechanisms

This project is composed by two phases:

* Refactor the code generation logic inside [vertx-service-proxy](https://github.com/vert-x3/vertx-service-proxy) module
* Implement the [Service Proxy Protobuf support](https://github.com/vert-x3/wiki/wiki/RFC%3A-Service-Proxy-Protobuf-support)

## Code generation refactoring

Service Proxy module now generates two Java files:

* The `*Handler`, to handle service requests from the event bus
* The `*EBProxy`, which sends the service requests through the event bus

To generate this code, we use the string concatenation approach. This, over the years, made the code harder and harder to maintain and to extend with new functionalities.

We would like to explore alternatives to this approach which allows us to both write templates of the code and have type checks at compile time of our logic to generate code.
A library that can allow us to perform these goals is [JavaParser](https://github.com/javaparser/javaparser).

## Implement the Service Proxy Protobuf support RFC

More info: [Service Proxy Protobuf support](https://github.com/vert-x3/wiki/wiki/RFC%3A-Service-Proxy-Protobuf-support)

## Resources

* [JavaParser](https://github.com/javaparser/javaparser)
* [JavaPoet](https://github.com/square/javapoet)
* [Metaprogramming with JavaParser by Luca Molteni](https://www.youtube.com/watch?v=1pSj6OQsq9k)
* Example of how Kogito uses JavaParser: [Template](https://github.com/kiegroup/kogito-runtimes/blob/master/kogito-codegen/src/main/resources/class-templates/MessageDataEventTemplate.java) & [Generator](https://github.com/kiegroup/kogito-runtimes/blob/master/kogito-codegen/src/main/java/org/kie/kogito/codegen/process/MessageDataEventGenerator.java)
