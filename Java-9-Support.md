This page tracks down the Java 9 support for Vert.x.

## Vert.x 3.5.x

### Expectations

Major components of the Vert.x stack runs with a Java 9 JVM but without explicit Jigsaw support:

- users can build and run applications using Vert.x with Java 9 but without an explicit Jigsaw support
- users can use compile time code generation for service proxies with the Java 9
- major components of stack are supported with Java 9, i.e the testsuite is executed with Java 9
- major components of stack can have their projects built with Java 9 
- the polyglot support is not expected because the languages runtimes may or not work with Java 9
- the stack is released with Java 8
- HTTP/2 applications can run out of the box and benefit from Java 9 ALPN support without requiring OpenSSL or the Jetty ALPN fix

### Support matrix

todo.

### Issues found and solutions

#### vertx-grpc does not work with SSL

See https://github.com/grpc/grpc-java/issues/3532

NOTE: it *should* work for OpenSSL (not tested).

#### `slf4j-log4j12` NPE in `Log4jMDCAdapter`

Found in `vertx-mail-client` when running the tests with Java 9

```
Exception in thread "pool-1-thread-1" java.lang.NullPointerException
	at org.slf4j.impl.Log4jMDCAdapter.setContextMap(Log4jMDCAdapter.java:81)
	at org.slf4j.MDC.setContextMap(MDC.java:264)
	at org.subethamail.smtp.server.Session.run(Session.java:125)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1167)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:641)
	at java.base/java.lang.Thread.run(Thread.java:844)
```

Solution: updgrade slf4j version from `1.7.21` to `1.7.25`

### Open questions

- jlink support ?

todo.

## Checks

* all our SPI are not necessary compatible with Java 9 (when the implementation is delivered in another jar file, in the same jar file no problem)
* Paul Bakker wrote this: https://github.com/vert-x3/issues/issues/116#issuecomment-227565026, we have split-packages, and not only there.
* Some verticle factories are not going to work either. 
* How Nashorn and JRuby are going to work, as they can’t import everything (and they don’t know what need to be loaded). I guess it will be the same issue for Groovy.
* Netty usage of Unsafe (as well as HZ) may be an issue (even if I think Unsafe has been allowed)
* All accesses to Java internal classes (DNS, SSL…) are prohibited