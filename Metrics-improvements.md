# Create a new common module

Different Metrics SPI implementations ended up in creating similar code for:
- scheduling metric collection
- build metrics from SPI events
- gathering collected data
- sending data to a remote system (Hawkular, OpenTSDB, ... etc)
- uri matchers (used to filter HTTP "useful" endpoints)

It would be useful to create a new common module (vertx-metrics?) to share the maintenance effort. And of course it would greatly reduce the effort needed to create a new SPI implementation.

This module would also provide common configuration classes (scheduler, sender config, uri matchers for filtering) to make it easier for users to switch the Metrics SPI provider.

# Business Metrics support

_vertx-hawkular-metrics_ has the so-called "Metrics event bus bridge" which allows users to send gauge or counter data over the event bus.

This mechanism could be standardized across Metrics SPI implementations. A service proxy can be added for ease of use.

Vert.x stack components could leverage the event bus bridge to publish their own metrics.