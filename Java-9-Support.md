## Checks

* all our SPI are not necessary compatible with Java 9 (when the implementation is delivered in another jar file, in the same jar file no problem)
* Paul Bakker wrote this: https://github.com/vert-x3/issues/issues/116#issuecomment-227565026, we have split-packages, and not only there.
* HA with jigsaw is not going to work smoothly
* Some verticle factories are not going to work either. 
* How Nashorn and JRuby are going to work, as they can’t import everything (and they don’t know what need to be loaded). I guess it will be the same issue for Groovy.
* Netty usage of Unsafe (as well as HZ) may be an issue (even if I think Unsafe has been allowed)
* All accesses to Java internal classes (DNS, SSL…) are prohibited

