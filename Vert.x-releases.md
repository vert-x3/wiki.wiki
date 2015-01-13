we define here the release _process_ and _coordination_. Unlike previous versions, Vert.x 3 now a _stack_ composed of several artifacts, that may have different life cycles (i.e versions can change independently) and we assemble this in a coherent stack.

This is a work in progress.

## Attempt 1

- a _vertx.version_ property in each project to define the Vert.x version that can change
- a gradle script to drive Maven and Git to automate the release
   - the _versions_ plugin is used to change the project version, the _vertx.version_ property and the parent version

Issues found during the process:

- the _vertx.version_ property allow a single version to be used and does not meet the mixed versions requirements
- the _version_ Maven plugin does not fail when the _vertx.version_ property is not change to the release version (for instance on un unreleased dependency the release version does not exist and the property remains to the current snapshot version)
- the _version_ Maven plugin cannot set a version to a snapshot value

## Attempt 2 (current)

- a _io.vertx:vertx-dependencies_ pom defines all the _io.vertx_ dependencies of the projects
    - when then dependencies pom version is a snapshot, it contains snapshots or not
    - when the dependencies pom is released, it cannot contain snapshots
    - it is fine for this pom to contain non existent version since we use the dependency management mechanism
- other projects import the _vertx-dependencies_ pom with the _import_ scope instead of defining snapshot dependencies
    - when a project is released, its _vertx-dependencies_ version is changed to the release version
    - if we use the _versions_ plugin we are sure this version exists and change should not fail
    - if any project consumed by the project is not released before, then release should fail because the projects depends on a non existing version
- continue to use the _gradle_ script

[See](https://github.com/vert-x3/issues-and-wiki/wiki/Vert.x-stack-projects) 