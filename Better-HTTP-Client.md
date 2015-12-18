This page lists the feature we would like to have in a "higher-level" HTTP client for vert.x


* be usable from the event loop but also from a worker thread or from a custom thread
* manage timeout
* manage retry and retry policy
* manage redirect (number of redirect, always follow, cycle detection...)
* cookie store (store cookies, allow add cookies, remove them...)
* interceptors to intercept requests and responses - interceptors can change headers, content, target...
* authenticator (interceptor that automatically add the authentication details in the request)
* streaming
* web sockets (allow interacting with a web socket)
* encoding of body (forms, file, multiparts, json, buffer...)
* decoding of response (`response.as(x)` where x is Json, Buffer, String, byte[], a Pojo (jackson), a data object)
* OAuth signing
* Proxy
* custom HTTP method (to support not specified verbs)
* Concept of "request" that can be reused (call(request))
* SSL
* Pipe ?
* Shell command "a la" HTTPIE