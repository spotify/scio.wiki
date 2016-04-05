# How do I use [Dataflow Java SDK](https://github.com/GoogleCloudPlatform/DataflowJavaSDK) API in Scio?

Scio exposes a few things to allow easy integration with native Dataflow Java SDK API, notably:

- `ScioContext#applyTransform` to apply a `PTransform[_ >: PBegin, PCollection[T]]` (source) and get a `SCollection[T]`.
- `SCollection#applyTransform` to apply a `PTransform[_ >: PCollection[T], PCollection[U]]` and get a `SCollection[U]`
- `SCollection#applyTransform` to apply a `PTransform[_ >: PCollection[T], PDone]` (sink) and get a `PDone`.