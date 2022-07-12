# Netty 5 investigation

## Goals

- have a minimal Vert.x based on Netty 5 alpha releases
  - TCP services
  - HTTP/1 services (no WebSocket)
  - PostgreSQL client (tentative)
- determine the major impacts on Vert.x per component
  - API
  - implementation
  - performance
- migration
  - estimate the time and cost to migrate to Netty 5
  - determine a migration strategy to Netty 5 of the Vert.x stack

## Non goals

- migrate Vert.x 4 to Netty 5
- provide a production ready Vert.x based on Netty 5

## Netty 5 knowledge

- Netty 5 release date: TBD
- Netty 5 release strategy: components can be decoupled, e.g MQTT belongs to a different GitHub repository and we don't know whether they will be released together

## Initial analysis

The vertx-core migration sounds fairly complicated since there are many impacting changes. A bottom-up approach, starting from scratch and copying incrementally features seems a better approach