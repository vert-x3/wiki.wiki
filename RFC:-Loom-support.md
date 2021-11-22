## Introduction

Using Loom with Vert.x

## Loom considerations

There are several ways to build on top of Loom and we should explore them.

This page is about experiments with Vert.x and Loom.

### Loom context

This approach integrates virtual thread as a Vert.x _context_.

A context implementation `io.vertx.core.Context` defines the execution of tasks, a context ensures that at most one task is executed at a time:

- the event-loop context runs task on top of Netty's event-loop and satisfies naturally this condition, scalability is achieved with multiplexing tasks on the event-loop
- a worker context uses a worker pool combined with a queue to ensure this condition, scalability is achieved with deploying several instances of a context (achieved with verticle deployment)









