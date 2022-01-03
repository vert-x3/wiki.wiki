## Introduction

Using Loom with Vert.x

## Loom considerations

There are several ways to build on top of Loom and we should explore them.

This page is about experiments with Vert.x and Loom.

### Loom context experiment

This approach integrates virtual thread as a Vert.x _context_.

Running as a context allows to coordinate the execution of the IO event-loop and the virtual thread, otherwise we can have races, e.g a virtual thread and an IO event executing concurrently.

#### Design

A context implementation `io.vertx.core.Context` defines the execution of tasks, a context ensures that at most one task is executed at a time:

- the event-loop context runs task on top of Netty's event-loop and satisfies naturally this condition, scalability is achieved with multiplexing tasks on the event-loop
- a worker context uses a worker pool combined with a queue to ensure this condition, scalability is achieved with deploying several instances of a context (achieved with verticle deployment)

Context can be duplicated sometimes when to model continuations (introduced in Vert.x 4 for implementing tracing), e.g when a new HTTP server request is created, the server context is duplicated in a lightweight clone of the original context. The current implementations do not change the task execution semantics which is fine for event-loop but could be a bonus for worker however this introduces races in the model.

Loom context is a combination between the event-loop context and the worker context:

- a context a single carrier thread
- a context defines a single virtual thread (similar to a worker context)
- context duplication creates a new virtual thread

Benefits of this design:

- use a synchronous model powered by virtual threads without the need to scale the server due like worker need to
- provide a synchronous model that can suspend and resume
- preserving the context concurrency semantic thanks to the single carrier thread

NOTE: the context carrier thread might be the event-loop thread

#### Suspending and resuming from Vert.x APIs

Consuming Vert.x APIs from a virtual thread requires to coordinate work with the asynchronous operation. As a context executes at most one task a time, resuming the virtual thread cannot be achieved from the virtual thread itself.

#### Resources

- https://github.com/eclipse-vertx/vert.x/tree/await-proto
- https://github.com/vietj/vertx-loom/tree/loom-context-julien

