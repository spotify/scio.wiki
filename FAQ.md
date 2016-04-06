### What's the status of Scio?

Scio is currently under heavy development so bear in mind that there might be breaking API changes and some features are experimental. However it's already being used by a few teams within Spotify for production data pipelines running on [Google Cloud Dataflow](https://cloud.google.com/dataflow/) service.

### How does Scio API compare to that of Scalding or Spark?

Check out [Big Data Rosetta Code](https://github.com/spotify/big-data-rosetta-code) for some snippets.

### How do I use [Dataflow Java SDK](https://github.com/GoogleCloudPlatform/DataflowJavaSDK) API in Scio?

Scio exposes a few things to allow easy integration with native Dataflow Java SDK API, notably:

- `ScioContext#applyTransform` to apply a `PTransform[_ >: PBegin, PCollection[T]]` (source) and get a `SCollection[T]`.
- `SCollection#applyTransform` to apply a `PTransform[_ >: PCollection[T], PCollection[U]]` and get a `SCollection[U]`
- `SCollection#applyTransform` to apply a `PTransform[_ >: PCollection[T], PDone]` (sink) and get a `PDone`.

See [DataflowExample.scala](https://github.com/spotify/scio/blob/master/scio-examples/src/main/scala/com/spotify/scio/examples/extra/DataflowExample.scala) for more details.

### How do I use [Algebird](https://github.com/twitter/algebird) in Scio?

Algebird is Twitter's abstract algebra library for parallel aggregation and approximation. One can use Algebird `Aggregator`s and `Semigroup`s with `SCollection[T]` and `SCollection[(K, V)]`. See [this wiki](https://github.com/spotify/scio/wiki/Algebird) for more details.