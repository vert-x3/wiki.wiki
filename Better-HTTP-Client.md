This page lists the feature we would like to have in a "higher-level" HTTP client for vert.x


* be usable from the event loop but also from a worker thread or from a custom thread
* manage timeout
* manage retry and retry policy
* manage redirect (number of redirect, always follow, cycle detection...)
* cookie store
* interceptors to intercept requests and responses - interceptors can change headers, content, target...
* authenticator 
* streaming
* web sockets
* encoding of body (forms, file, multiparts, json, buffer...)
* decoding of response
* OAuth signing
* Proxy
* custom HTTP method
* Concept of "request" that can be reused (call(request))
* SSL
* Pipe ?
* Shell command "a la" HTTPIE