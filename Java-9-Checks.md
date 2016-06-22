_This page list all the checks we would need to do to ensure that Vert.x runs on Java 9 with the module layer enabled. Notice that the first goal is to get Vert.x application running on Java 9 without modules (regular classpath), and then focus on module support_

* all our SPI are not necessary compatible with Java 9 (when the implementation is delivered in another jar file, in the same jar file no problem)
* Paul Bakker wrote this: https://github.com/vert-x3/issues/issues/116#issuecomment-227565026, we have split-packages, and not only there. This is going to be crazy complicated to fix as it will necessary introduced breaking changes. 
* HA with jigsaw is not going to work smoothly
* Some verticle factories are not going to work either. 
* How Nashorn and JRuby are going to work, as they can’t import everything (and they don’t know what need to be loaded). I guess it will be the same issue for Groovy.
* Netty usage of Unsafe (as well as HZ) may be an issue (even if I think Unsafe has been allowed)
* All accesses to Java internal classes (DNS, SSL…) are prohibited

