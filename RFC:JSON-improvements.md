## Jackson jr

This study the Jackson jr replacement of Jackson data-bind.

See https://github.com/eclipse-vertx/vert.x/tree/jackson-jr

### Integration

The parsing/writing requires to create extension of Jackson jr classes `in order to intercept some calls to map custom types not understood by Jackson jr out of the box:

- `JsonObject`
- `Instant`

See `VertxTypeDetector`, `VertxJsonWriter`, etc...

### Asynchronous parsing

The asynchronous parser is mostly provided by Jackson core, however an utility class was used from data-bind to buffer Jackson JSON tokens and parse them when the Vert.x asynchronous parser is set in a specific mode (which allow the developer to perform event driven parsing but still parse graphs for some parts of the document). Currently this part has been rewritten to serialise the JSON tokens to text which is then fully reparsed. This is not ideal performance wise and this will need to be rewritten.

### POJO mapping

POJO mapping is less powerful and out of the box break integration with data-bind (like using specific annotations).