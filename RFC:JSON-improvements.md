
## Data binding

Several options

### Make Jackson databind optional

Currently jackson-databind is used by vertx-core to achieve mapping (POJO and `JsonObject`/`JsonArray`)

Making Jackson databind implies:

* rewrite `JsonObject`/`JsonArray` mapping
* address the public static fields of the `Json` class
** deprecate these fields in 3.x
** remove these fields in 4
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

## POJO / JsonObject mapping

We can achieve `JsonObject` / POJO mapping using Jackson databind or data object converters (Json codecs in Vert.x 4 which is an evolution of data object).

We want to leverage this to provide simple POJO mapping when possible

- Web Client json payload mapping
- SQL Client database tuple mapping

To achieve this, we need that the underlying map in `JsonObject` stores objects not restricted to JSON types (i.e String, Integer, etc...).

Currently `Instant` are serialised as a string when they are stored in the map. We should remove this and perform the actual serialisation to string when the object is actually encoded to a string.