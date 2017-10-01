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

### Open questions

- jlink support ?

todo.

## Checks

* all our SPI are not necessary compatible with Java 9 (when the implementation is delivered in another jar file, in the same jar file no problem)
* Paul Bakker wrote this: https://github.com/vert-x3/issues/issues/116#issuecomment-227565026, we have split-packages, and not only there.
* HA with jigsaw is not going to work smoothly
* Some verticle factories are not going to work either. 
* How Nashorn and JRuby are going to work, as they can’t import everything (and they don’t know what need to be loaded). I guess it will be the same issue for Groovy.
* Netty usage of Unsafe (as well as HZ) may be an issue (even if I think Unsafe has been allowed)
* All accesses to Java internal classes (DNS, SSL…) are prohibited

