## Stream pipe API

The API in Vert.x v3 for transferring stream with back-pressure is the pump API. This API has several limitations (it does not handle stream termination or error, it requires extra book keeping when piping to an asynchronous stream) and remains quite low level.

POC branch: https://github.com/vietj/vert.x/tree/pipe-over-pump

This proposal introduces a new API for achieving the same effect.

### Simple pipe

```
readStream.pipeTo(writeStream);
```

### Simple pipe with completion

```
readStream.pipeTo(writeStream, ar -> {
  // Operation completed
});
```

### Asynchronous pipe

```
// pause readStream
Pipe<Buffer> pipe = readStream.pipe();

fileSystem.openFile(path, ar1 -> {
  if (ar1.succeeded()) {
    // Resume and pipe readStream
    pipe.to(ar1.result, ar2 -> {
      // Done
    });
  } else { ... }
});
```

### Control write stream end

```
Pipe<Buffer> pipe = readStream.pipe().end(false).to(writeStream);
```

## Roll out

Introduce this in 3.x and in v4, deprecate pump ?