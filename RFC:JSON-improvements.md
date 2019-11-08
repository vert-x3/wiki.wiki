
## Data binding

Several options

### Make Jackson databind optional

Currently jackson-databind is used by vertx-core to achieve mapping (POJO and `JsonObject`/`JsonArray`)

Making Jackson databind optional implies:

* rewrite `JsonObject`/`JsonArray` mapping
* refactor `Json` class (see below)
* introduce a mapping SPI implemented by default with Jackson databind
* rewrite some parts of the asynchronous JSON parser (see below)

### Use Jackson jr

This study the Jackson jr replacement of Jackson data-bind.

See https://github.com/eclipse-vertx/vert.x/tree/jackson-jr

The parsing/writing requires to create extension of Jackson jr classes `in order to intercept some calls to map custom types not understood by Jackson jr out of the box:

- `JsonObject`
- `Instant`

See `VertxTypeDetector`, `VertxJsonWriter`, etc...

## Asynchronous parsing

The asynchronous parser is mostly provided by Jackson core, however an utility class was used from data-bind to buffer Jackson JSON tokens and parse them when the Vert.x asynchronous parser is set in a specific mode (which allow the developer to perform event driven parsing but still parse graphs for some parts of the document). 

Currently this part has been rewritten to serialise the JSON tokens to text which is then fully reparsed. This is not ideal performance wise and this will need to be rewritten.

## `io.vertx.core.Json`

This class is tightly coupled to jackson-databind and require some changes:

First of all, we should deprecate the public static fields `mapper` and `prettyMapper` in 3.x and remove in 4.

`encode`, `encodeToBuffer` and `encodePrettily` are used both for json data structures and pojos, we should split it and integrate both with `JsonCodec` and mapper SPI, e.g.:
* Have an `encode` for vert.x json data structures. The encoding logic is manually written without using jackson
* `encodeValue(Object value)` for pojos:
  1. Checks if it's a json data structure and, in this case, use `encode`
  2. If it's a plain pojo, it tries to encode to the json data structure using `JsonCodec` and then it encodes to string with `encode`
  3. If no `JsonCodec` is found, it fallbacks to mapper SPI to encode to the json data structure and then it encodes to string with `encode`

We can eventually decide to drop or keep the `encodePrettily`, since we must manually write the logic to handle it

For decoding we have these methods (and `Buffer` equivalent):
* `decodeValue(String str)` for decoding to a json data structure
* `decodeValue(String str, Class<T> clazz)` for decoding to a class
* `decodeValue(String str, TypeReference<T> type)` for decoding to POJO (`TypeReference<T>` is from jackson-core) 

I would like to propose to:
* rename `decodeValue(String str)` to `decode(String json)`, to keep consistency with encode method. This method decodes using only jackson core APIs and returns a valid vert.x json data structure
* remove `decodeValue(String str, TypeReference<T> type)` as it's tightly coupled to a jackson type
* refactor `decodeValue(String str, Class<T> clazz)` as follows:
  1. Checks if `clazz` is a vert.x json data structure and, in this case, use `decode`
  2. Try to find a codec for `clazz` in `JsonCodecMapper`. If there is any, use it to decode to vert.x json data structure
  3. If no `JsonCodec` is found, it fallbacks to mapper SPI

## POJO / JsonObject mapping

We can achieve `JsonObject` / POJO mapping using Jackson databind or data object converters (Json codecs in Vert.x 4 which is an evolution of data object).

We want to leverage this to provide simple POJO mapping when possible

- Web Client json payload mapping
- SQL Client database tuple mapping

To achieve this, we need that the underlying map in `JsonObject` stores objects not restricted to JSON types (i.e String, Integer, etc...).

Currently `Instant` are serialized as a string when they are stored in the map. We should remove this and perform the actual serialisation to string when the object is actually encoded to a string.

## Json types as Map/List

This is a question that comes now and then on the mailing list. At first it feels like a good idea, however after a deeper research it should not be implemented for the following reasons:

1. `Json{Array|Object}.clear()` have a different return type that `{List|Map}.clear()` which means a breaking change. As clear isn't used all the time, this could be acceptable but...
2. `JsonArray.add()` is fluent while `List.add()` returns `void`. This is a huge breaking change that will affect virtually all users, as users are expected to use the fluent API and `add` is one of the most common APIs...
3. `JsonObject.put()` is fluent while `Map.put()` contract says that is should return the existing value if present or null. Although this would not break the API it would break the contract, if we follow the `Map` (we break the fluency) if we follow the `Json` we break the `Map` contract...
4. `Json{Array|Object}.remove()` suffers from the same issue as 3...
5. As the contract we defined for the JSON types always wrap `{List|Map}` to `{JsonArray|JsonObject}` it means we will need to wrap all internal methods where data can be read/write, such as `Iterator`, `ListIterator`, `Collection`, `Set<Map.Entry<String, Object>>`, `Spliterator` (which means for any kinds of iteration we will be producing more short lived object (GC preassure)...
6. As this new objects would be in fact `{Map|List}` it would mean that polyglot bindings would need a total refactor as they are already handling the transformations on some other way and the types `{JsonObject <-> Map}|{JsonArray <-> List}` would shade each other  

So in order to keep the goal of 4.0 (trivial upgrade from 3.x) we shall not implement this.