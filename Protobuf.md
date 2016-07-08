## Read Protobuf files

Scio comes with custom and efficient support for reading Protobuf files via `protobufFile` method, for example:

```scala
// FooBarProto is a Protobuf generated class (must be a subclass of Protobuf's `Message`)
sc.protobufFile[FooBarProto]("gs://path-to-data/lake/part-*.protobuf.avro")
  .map( message => ... )
// `message` is of type FooBarProto
``` 

Important: in most cases the input files should have been previously written by Scio. The reason is that Scio assumes that serialized Protobuf message is stored inside `bytes` Avro record.

If you want to read serialized protobuf messages directly from a file, one solution is to use `textFile` followed by a `map` to parse your messages.

## Write Protobuf files

Scio comes with custom and efficient support for writing Protobuf files via `saveAsProtobufFile` method, for example:

```scala
// FooBarProto is a Protobuf generated class (must be a subclass of Protobuf's `Message`)
sc.map(<build a protobuf message>)
  .saveAsProtobufFile("gs://path-to-data/lake/protos-out")
```

## Common issues

### ScalaPB

If you end up using [ScalaPB](https://github.com/trueaccord/ScalaPB), make sure to use java based message class as input/output type, Scala based message class does not inherit from Protobuf's Message class. To generate both Scala and Java classes add (to your `build.sbt`):

```scala
import com.trueaccord.scalapb.{ScalaPbPlugin => PB}
PB.javaConversions in PB.protobufConfig := true,
```
