# How do I use [Dataflow Java SDK](https://github.com/GoogleCloudPlatform/DataflowJavaSDK) API in Scio?

Scio exposes a few things to allow easy integration with native Dataflow Java SDK API, notably:

- `ScioContext#applyTransform` to apply a `PTransform[_ >: PBegin, PCollection[T]]` and get a `SCollection[T]`, i.e. a source.
- `SCollection#applyTransform` to apply a `PTransform[_ >: PCollection[T], PCollection[U]]` and get a `SCollection[U]`
- `SCollection#applyTransform` to apply a `PTransform[_ >: PCollection[T], PDone]` and get a `PDone`, i.e. a sink.