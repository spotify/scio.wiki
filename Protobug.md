## Read Protobuf files

Scio comes with custom and efficient support for reading Protobuf files via `protobufFile` method, for example:

```
# FooBarProto is a Protobuf generated class (must be a subclass of Protobuf's `Message`)
sc.protobufFile[FooBarProto]("gs://path-to-data/lake/part-*.protobuf.avro")
  .map( message => ... )
# `message` is of type FooBarProto
``` 

Important: in most cases the input files should have been previously written by Scio. The reason is that Scio assumes that serialized Protobuf message is stored inside `bytes` Avro record.

If you want to read serialized protobuf messages directly from a file, one solution is to use `textFile` followed by a `map` to parse your messages.

## Write Protobuf files

Scio comes with custom and efficient support for writing Protobuf files via `saveAsProtobufFile` method, for example:

```
# FooBarProto is a Protobuf generated class (must be a subclass of Protobuf's `Message`)
sc.map(<build a protobuf message>)
  .saveAsProtobufFile("gs://path-to-data/lake/protos-out")
``` 