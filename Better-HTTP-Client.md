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
* Proxy - + support of the system variables
* custom HTTP method (to support not specified verbs)
* Concept of "request" that can be reused (call(request))
* SSL
* Pipe ?
* Shell command "a la" HTTPIE
* Request should be _replayable_, i.e one can create a specific request and run it several times. The use case is to be able to create Observable<Response> that will run the request upon subscription of the Observable. The current RxJava programming model with the HttpClient does not provide that. 