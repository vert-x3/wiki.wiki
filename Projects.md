= Overview over the various projects under `vert-x3`

There are a lot of different projects under the https://github.com/vert-x3[vert-x3] organization. The projects over here are needed to build the whole Vert.x platform with all its language support and extensions. The main project is still under https://github.com/eclipse/vert.x[eclipse/vert.x], which has Vert.x 3 as https://github.com/eclipse/vert.x/tree/master[master] branch and Vert.x 2 under https://github.com/eclipse/vert.x/tree/2.x[2.x].

Note on the https://github.com/vert-x3/vertx-stack[Stack] project: This is used to pull in all core projects and the whole set of extensions to build the various jars. 

== Core projects

Vert.x needs these projects for building the platform.

.https://github.com/eclipse/vert.x[vert.x]
Vert.x core (this is inside the eclipse organization) with everything essential for the Vert.x CLI and needed jars.

.https://github.com/vert-x3/codegen[codegen]

The `codegen` project is used to build language support from a basic interface. Inside a project that supports all languages, you use a couple of annotations to let codegen know what you want to "translate" into all languages. You write a small interface and codegen uses the provided language templates to generate an implementation in all languages which only delegate to a base implementation provided usually in Java.

.https://github.com/vert-x3/docgen[docgen]

Like https://github.com/vert-x3/codegen[codegen], this project generates files for languages. In this case, it will generate language specific documentation. In the current state, it will only generate documentation for Java, but support for all languages is coming (if they’ve added support).

.https://github.com/vert-x3/codetrans[codetrans]

The `codetrans` project is used to translate Java code source to a target language. The supported Java source is restricted to what can be translated to other languages, such as using only specific Java Apis (like `System.out.println()`, Vert.x Apis (Json, Options)).

=== Pluggable implementations

Vert.x itself can use various different components that are pluggable. If you need to use a different component than the default ones, you can implement the components.

==== Cluster-Manager

The default cluster manager component is https://github.com/vert-x3/vertx-hazelcast[vertx-hazelcast]. It is not used to share data between instances - it will only use it to find and connect to other Vert.x instances.

* https://github.com/vert-x3/vertx-hazelcast[vertx-hazelcast] - Uses Hazelcast as a cluster-manager to find and connect to other Vert.x instances.

==== Event-Bus wire protocol

* https://github.com/vert-x3/vertx-eb-wire-protocol[vertx-eb-wire-protocol] - ???

=== Language projects

All language projects provide an MVEL template that https://github.com/vert-x3/codegen[codegen] uses to generate a wrapper around the public interfaces in Vert.x that are annotated with `@VertxGen`. To add language support for your favorite language, see https://github.com/vert-x3/codegen[codegen] and the various language implementations listed below.

* https://github.com/vert-x3/vertx-ceylon[Ceylon] - A lot of templating features are used here. If your language can handle types and Futures, have a look over here.
* https://github.com/vert-x3/vertx-groovy[Groovy] - Should be ready to use
* https://github.com/vert-x3/vertx-js[JavaScript] - Should be ready to use.
* https://github.com/vert-x3/vertx-python[Python] - State unknown
* https://github.com/vert-x3/vertx-scala[Scala] - Under construction

== Modules related

Modules in Vert.x 3 are usually done as services. A service provides polyglot APIs and is available through the event bus. ???

* https://github.com/vert-x3/service-proxy[service-proxy] - Generates code for event bus and language support for any module. Module developers need to write a small interface and implement it. The generator will create language support and boilerplate code that users can communicate with the module via the event bus.
* https://github.com/vert-x3/vertx-service-factory[vertx-service-factory] - For packaging services and deploying them at runtime..
* https://github.com/vert-x3/maven-service-factory[maven-service-factory] - An extension of the `vertx-service-factory` for deploying services from a Maven repository.

=== The extension stack

These modules are endorsed by Vert.x and will provide all supported languages. Most of them are written in Java and will be maintained by Vert.x 3 team members.

The whole https://github.com/vert-x3/ext[extension stack] hosts a couple of modules:

* https://github.com/vert-x3/ext/tree/master/ext-metrics[ext-metrics] for Metrics support (JMX)
* https://github.com/vert-x3/ext/tree/master/ext-mongo-embedded-db[ext-mongo-embedded-db] - Uses Flapdoodle to create an in-memory MongoDB on the fly. Used in testing from https://github.com/vert-x3/ext/tree/master/ext-mongo[ext-mongo]
* https://github.com/vert-x3/ext/tree/master/ext-mongo[ext-mongo] - A MongoDB service that can be used to interact with a MongoDB server.
* https://github.com/vert-x3/ext/tree/master/ext-mysql-postgresql[ext-mysql-postgresql] - A MySQL and PostgreSQL connector that uses https://github.com/mauricio/postgresql-async[Mauricio Linhares MySQL/PostgreSQL driver] to communicate asynchronously with a MySQL and/or PostgreSQL server.
* https://github.com/vert-x3/ext/tree/master/ext-reactive-streams[ext-reactive-streams] - ???
* https://github.com/vert-x3/ext/tree/master/ext-routematcher[ext-routematcher] - ???
* https://github.com/vert-x3/ext/tree/master/ext-sockjs[ext-sockjs] - A SockJS service that is used to provide real-time communication between web browsers and a Vert.x server through the event bus.

=== Other modules

* https://github.com/vert-x3/apex[vertx-apex] - For your web related needs. It is the future version of Yoke, the express-like framework written for Vert.x 2.
* https://github.com/vert-x3/vertx-rx[vertx-rx] - Vert.x module adding support for Reactive Extensions (Rx) using the Rx libraries.
* https://github.com/vert-x3/vertx-jca[vertx-jca] - A JCA resource adapter for Vert.x.
* https://github.com/vert-x3/vertx-jdbc[vertx-jdbc] - JDBC support for Vert.x. This provides an asynchronous frontend to the blocking JDBC framework. When deploying / using this service, be aware to use a worker.

== Examples and other repositories

* https://github.com/vert-x3/example-proj[example-proj] - An example application with a web server that outputs random stock information.
* https://github.com/vert-x3/simplest-proj[simplest-proj] - A very simple template to create an application that uses Vert.x. It includes build scripts for both Maven and Gradle.
* https://github.com/vert-x3/vertx-examples[vertx-examples] - Smaller examples to show how to use specific features of the Vert.x platform.
* https://github.com/vert-x3/prez-demos[prez-demos] - Code that was used in Vert.x presentations by Tim Fox and Julien Viet. ???
* https://github.com/vert-x3/wiki[wiki] - This wiki, to give an overview over Vert.x 3.