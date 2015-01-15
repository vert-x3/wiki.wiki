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

![](http://yuml.me/fe2f5dc4)
[Update this diagram](http://yuml.me/edit/13f5ca7c)

## Stack versioning and dependency management

There is one extra project that is not mentioned above whose goal is to centralise the version of the projects. This project is called _vertx-dependencies_ it defines the current versions of the stack via _dependency-management_ sections.

Any project consuming an external stack component (i.e not in the same project but via the maven repository) should depends on this component using the maven _dependency_ section. However it must not declare its version, instead the version must be defined by the _vertx-dependencies_ pom. This pom should be consumed by the project using the following declarations:

~~~
<dependencyManagement> 
  <dependencies> 
    <dependency> 
      <groupId>io.vertx</groupId> 
      <artifactId>vertx-dependencies</artifactId> 
      <version>${stack.version}</version> 
      <type>pom</type> 
      <scope>import</scope> 
    </dependency> 
  </dependencies> 
</dependencyManagement> 
~~~

The _stack.version_ property holds the version of the current stack, this property is managed by the release process that changes when the stack is released.

~~~
<properties>
  <stack.version>3.0.0-SNAPSHOT</stack.version>
</properties>
~~~

The benefits of this dependency management are:

- we keep the stack versions in a single central place of the project, instead of distributing the versions in each projects
- each project depends *at most* of a single SNAPSHOT declaration, the SNAPSHOT version of the _vertx-dependencies_ pom. This ease much the release process, since when a release happens, the _vertx-dependencies_ pom is first deployed with all the correct versions, then each project updates its version of the _vertx-dependencies_pom and then can be deployed

## Managing Maven project

In the previous section we explained how we want to maintain dependencies, let's now give the simple rules that stack project need to follow

*a project declare at most a single external snapshot : the _vertx-dependencies_*

- Dependency versions come from this _vertx-dependencies_ definition
- It is not mandatory, for instance _vertx-codegen_ does not depend on it
- It include parent pom, the parent pom should be either _vertx-parent_ or _vertx-ext-parent_, such projects are released independently of the stack
- This includes plugins dependency section: they must not declare dependencies on snapshots
- On the contrary in a multi module project, the version snapshot needs to be declared, but this is not considered as an *external* dependency (because it is same project)

Keep in mind also that when you do a multi module project, not all your modules should go in the _vertx-dependencies_ defintion. For instance your project can have module for testing purpose (like the _vertx-maven-service-factory_ project)

### Stack version property

The _stack.version_ property is used for controlling the _vertx-dependencies_ version by the release process, it can be used for other things such as resource filtering, documentation version, etc...