## Vert.x 3.0.0-milestone3

### Language support:

* Java
* JavaScript (Nashorn)
* Groovy

### Other

* Apex
* Auth service
* Metrics
* Vertx-Unit (testing)
* MongoDB service
* JDBC service
* MySQL/PostgreSQL service
* Common SQL
* RxJava generation 
* SMTP Mail
* JCA adaptor
* Service Factories
* Service Proxies
* Maven Service Factory
* Hazelcast Cluster Manager
* Codegen
* Docgen
* Codetrans
* Distro
* Web-site
* Examples

## Vert.x 3.0.0-milestone4 (release: 07 April 2015)

* Mail Service : service for sending emails to an mail server via SMTP
* Core : bug fix to allow worker verticles to send messages
* Core : Vertx.isClustered() property
* Apex : now uses /* to match full path
* Mongo Service : added missing JavaRx API
* JDBC : getConnection deadlock bug fix
* Auth Service : API simplifcation make AuthProvider generated class and improve usage of principal/credentials
* Service Proxy Factory : connection timetout feature
* Maven Service Factory : service name qualifier support to allow the packaging of multiples services in the same jar
* Reactive Streams : update to 1.0.0-RC4 reactive-streams
* RxJava : support for Handler<@DataObject> and Handler<AsyncResult<@DataObject>>
* RxJava : fix generation of wrong package file name for generated source code
* RxJava : ContextScheduler now can handle blocking actions
* Dropwizard Metrics : renamed from Metrics
* Dropwizard Metrics : HttpRequest URI monitoring is now configurable
* Dropwizard Metrics : WebSocket reporting support
* Dropwizard Metrics : Http status code response monitoring
* Dropwizard Metrics : EventBus monitoring improvements with bytes read/writen and handler metrics
* Lang Groovy : unwrap GString to String for object arguments - fixing but with EventBus GString usage
* Lang JS : Improve JS to Java dispatching with usage of method signature to remove dispatch ambiguities between interface and implementation

## Vert.x 3.0.0-milestone5 (release: 07 May 2015)


Services:

* Email - 1

Other:

* dynamic service factories from bintray (like maven-service-proxy) - 1
* maven service factory should support zip artifacts - 1

Languages:

* JRuby implementation (including codetrans) - 1
* Tweak Groovy API - 1
* Require NPM modules from Node path - 1

Documentation

* cluster configuration doc - 1
* finish off core docs - 1
* vert.x 2 migration doc  - 2

Examples:

* end to end examples - port old vtoons example - 1
* more database examples - raw jdbc? - 1
* make sure examples translate ok - 1
* tutorials

## Vert.x 3.0.0-milestone6 (release: 28 May 2015) **Feature complete**

Services:

* Work queue - 2
* Redis - 3
* AMQP 1.0 - 3
* RabbitMQ - 3

Other:

* JGroups cluster manager - 2
* OpenShift example / support - 1
* Docker support - 2
* Fabric8 integration/example

## Vert.x 3.0.0-final (release: 22 June 2015)

* Fix bugs
* Tweaks
* Feedback from community
* Performance tuning

## Vert.x 3.1 - 30/09/15

* vertx-sync - Tim
* redeploy - Clement
* vertx-mysql-postgresql client fixes
* STOMP support
* improvements to jsonobject/jsonarray date support - Paulo
* improvements/refactoring of Starter class - Clement
* vertx-shell - Julien (?)

## Vert.x 3.2 - 30/11/15

* OAuth support for vertx-web - Paulo
* Ceylon language support - Julien
* Vert.x Shell Http terminal + other improvements - Julien 
* Hawkular metrics support - Thomas Segismont
* Simple tcp socket support for eventbusbridge - Paulo
* Move out doc generation to separate project - Julien
* JGroups cluster manager - Fabio
* New Stack Manager
* New resolver for the maven service factory


## Vert.x 3.3

* Event bus interceptors - allows pluggability of Event bus - Tim
* Vert.x AMQP bridge
* HTTP 2
* Async DNS
* DNS based discovery (cloud/kubernetes) - James Strachan / Clement
* Camel integration - Claus Ibsen
* Zookeeper cluster manager - Jordan/Stream (?)
