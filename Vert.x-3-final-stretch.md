Vert.x 3.0 outstanding
=====================

Vert.x core
-----------

* A Few gaps in the docs
* Metrics tests and clarification on SPI, threading
* Add writestream#end method

Web site
--------

* Blog
* Front page tweak contents
* Community page needs tweaking
* Who's using Vert.x page needs completing
* Contributors page - write script to scrape contribs from github api

Apex
----

* Session/Auth refactoring - chase Stephane
* A few other bugs/issues
* Implement eventbusbridge events - DONE

Codegen
-------

* PR about supporting List<DataObject>
* Paraminfo.description

Docgen
------

No issues

Vertx-stack
-----------

* Create multiple distros
* Analyse dependencies tro make sure not pulling in unnecessary stuff

Service-proxy
-------------

No major issues

vertx-hazelcast
---------------

 https://github.com/hazelcast/hazelcast/issues/5220

They need to fix this or we would have to refactor Vert.x code to not use
multimap

http-service-factory - JULIEN
--------------------

support redirection
support proxies

maven-service-factory
---------------------

All good

vertx-reactive-streams
----------------------

maybe writestream#end stuff?

vertx-mail-client
-----------------

Needs docs
waiting for alex changes

vertx-jdbc-client
-----------------

all good

vertx-mysql-postgresql
----------------------

all good

vertx-mongo
-----------

all good

vertx-redis
-----------

needs docs

vertx-rabbitmq
--------------

needs to be looked at

vertx-amqp
----------

needs to be looked at

vertx-lang-ruby
---------------

needs documentation

vertx-lang-js
-------------

vertx-lang-groovy
-----------------

vertx-examples
--------------

Need more examples:

* end to end examples
* examples of worker verticles
* examples of database access
* examples of using 3rd party APIs

vertx-metrics - JULIEN
-------------









