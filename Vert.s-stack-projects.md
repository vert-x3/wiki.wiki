We define here the Maven projects that are part of the Vert.x stack. Vert.x 3 stack is a set of projects that forms a stack. For the sake of flexibility, not all projects must have the same version, this apply mostly to languages or extensions.

## Current stack projects

- Parents
    - vertx-parent:1 : a parent that defines the default plugin management of the whole stack. This pom extends the sonatype parent pom and defines the most usual plugin version and configuration for the stack (compiler, source, etc...)
    - vertx-ext-parent:1 : a parent that extends the vertx-parent and define plugin execution for code generating extensions. This project does not depend on a particular Vert.x dependency, it only uses existing plugin. This is possible because we use annotation processing that is a kind of plugin but that is managed via maven dependencies, so this indirection is actually useful to ensure Vert.x projects don't depend on a parent snapshot.
- Tools
    - vertx-codegen : the code generation tool
    - vertx-docgen : the doc generation tool
    - vertx-codetrans : the code translation tool
- Vert.x core
- Languages
    - vertx-lang-js : JavaScript generation
    - vertx-lang-groovy : Groovy generation
- Services library
    - vertx-service-proxy : event bus service proxy generation
    - vertx-service-factory : hot service deployment
    - vertx-maven-service-factory : a service deployer based on Maven repositories
- Extensions
    - vertx-metrics : Codahale metrics for Vert.x
    - vertx-hazelcast : Vert.x clustering based on Hazelcast
    - vertx-reactive-streams : reactive stream implementation
    - vertx-mongo-embedded-db : easy bootstrap of mongo db for testing purpose and kickstarts
    - vertx-rx : Rx* integration with RxJava, RxGroovy and RxJS
    - vertx-sockjs : SockJS
    - vertx-auth-service : authentication service
    - vertx-mongo-service : MongoDB async service
    - vertx-jdbc-service : JDBC service
    - vertx-apex : a set of building blocks for building web applications with Vert.x
