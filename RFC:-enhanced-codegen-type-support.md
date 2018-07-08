## Enhanced codegen type support

The code generator categorizes types (`io.vertx.codegen.type.ClassKind`) in various kinds:

* `STRING`: `java.lang.String`
* `PRIMITIVE`
* `BOXED_PRIMITIVE`
* `JSON_OBJECT`
* `JSON_ARRAY`
* etc...

Any type of Java falls in these categories.

There is one special kind known as `OTHER` that is any other type that does not fit in the remaining kinds.

Currently codegen the `OTHER` type is not supported

* class model (`io.vertx.codegen.ClassModel`) in its method declarations (`io.vertx.codegen.MethodInfo`), i.e parameter types and return type
* data object model (`io.vertx.codegen.DataObjectModel`) is its property declaration (`io.vertx.codegen.PropertyInfo`) type

We want to handle such types in such declarations, so the method can be represented in the model and generators using the Java type system
can use them.

The `MethodInfo` and `PropertyInfo` needs to have a method that determines whether they use an `OTHER` class kind, e.g a boolean property `declaresOtherKind`.

The actual code generators needs to be updated such as

* they filter the new methods
* they use them for their own benefits
   * RxJava (1 and 2) support for enhanced methods proxying
   * Kotlin generator support for enhanced methods (coroutines) and support for enhanced properties (data object helper)
   * Codegen data object converter support for enhanced properties
