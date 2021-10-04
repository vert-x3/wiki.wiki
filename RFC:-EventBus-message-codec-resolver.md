## Introduction

Vert.x EventBus codec manager resolves a body codec based on the type of the body returned by `getClass()`. Registering a codec to multiple java types based on inheritance is not support and requires the user to register the same codec for each class or interface object with multiple instances of the same codec (since the code name needs to be unique).

## Proposal

Modify the body codec resolution based on the type returned by `getClass()` to lookup the codec with the class or interface defined by the class or its parent class (recursively).

## Non goals

- any kind of reification support (e.g `List<String>`)
- binding `java.lang.Object` is not accepted
- resolution based on implemented interfaces
