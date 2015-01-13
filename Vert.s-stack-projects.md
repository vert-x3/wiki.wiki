We define here the Maven projects that are part of the Vert.x stack. Vert.x 3 stack is a set of projects that forms a stack. For the sake of flexibility, not all projects must have the same version, this apply mostly to languages or extensions.

## Current stack projects

The projects of the current stack (more projects will be part of this stack later).

- Parent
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

## Dependency management

There is one extra project that is not mentioned above whose goal is to centralise the version of the projects. This project is called _vertx-dependencies_ it defines the current versions of the stack via _dependency-management_ sections.

Any project consuming an external stack component (i.e not in the same project but via the maven repository) should depends on this component using the maven _dependency_ section. However it must not declare its version, instead the version must be defined by the _vertx-dependencies_ pom. This pom should be consumed by the project using the following declaration:

~~~
<dependencyManagement> 
  <dependencies> 
    <dependency> 
      <groupId>io.vertx</groupId> 
      <artifactId>vertx-dependencies</artifactId> 
      <version>3.0.0-SNAPSHOT</version> 
      <type>pom</type> 
      <scope>import</scope> 
    </dependency> 
  </dependencies> 
</dependencyManagement> 
~~~

The benefits of this dependency management are:

- we keep the stack versions in a single central place of the project, instead of distributing the versions in each projects
- each project depends *at most* of a single SNAPSHOT declaration, the SNAPSHOT version of the _vertx-dependencies_ pom. This ease much the release process, since when a release happens, the _vertx-dependencies_ pom is first deployed with all the correct versions, then each project updates its version of the _vertx-dependencies_pom and then can be deployed