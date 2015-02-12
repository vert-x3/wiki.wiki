## Description

This spec describes the evolution of the current metrics implementation: only Vert.x core is able to report metrics and we certainly want to extend metrics to more projects like Apex, Mongo, JDBC, etc...

The current metrics architecture requires a tight coupling between the measured system and the reporting system: the reporting system needs to know a set of typed interfaces and provide an implementation reporting to the system. It seems necessary to remove this limitation in order to provide metrics reporting for all Vert.x components but also for user applications.

## Event bus reporting

The event bus can be used for reporting metrics with a specialised protocol for publishing different kind of metrics (meter, gauges), allowing to:

- provide a degree of freedom in the reporting configuration, for instance all reporting could be routed to a node handling metrics globally, or each deployment could handle metrics locally and send them to a central collector.
- remove the dependency of the vertx-metrics project on the monitored system that would increase the complexity of the stack and its version management.
- provide a polyglot api for reporting metrics.

## Configuration

The base configuration (i.e the minimum required to have metrics reporting) shall be the configuration of a one or several event bus addressed used by the metrics messages.

## Todo

- define the based metrics supported : gauges, meter, etc...
- define the messages for reporting metrics
- provide a polyglot client api for pushing metrics to the event bus
- provide some way to activate reporting only for some subsection, for instance if we do have an untyped api wrapping the event bus, the reporter could be obtained from the metrics component with an identifier, that would return a NOOP reporter or a real reporter configured for talking to the event bus.

## Proof of concept

Implement a couple of metrics for Apex for reporting various metrics like Apex sessions, routing, template rendering time, etc...