# How do I use [Dataflow Java SDK](https://github.com/GoogleCloudPlatform/DataflowJavaSDK) API in Scio?

Scio exposes a few things to allow easy integration with native Dataflow Java SDK API, notably:

- `ScioContext#applyTransform` to apply a `PTransform[_ >: PBegin, PCollection[T]]` (source) and get a `SCollection[T]`.
- `SCollection#applyTransform` to apply a `PTransform[_ >: PCollection[T], PCollection[U]]` and get a `SCollection[U]`
- `SCollection#applyTransform` to apply a `PTransform[_ >: PCollection[T], PDone]` (sink) and get a `PDone`.

See [DataflowExample.scala](https://github.com/spotify/scio/blob/master/scio-examples/src/main/scala/com/spotify/scio/examples/extra/DataflowExample.scala) for more details.

# How do I use [Algebird](https://github.com/twitter/algebird) in Scio?

Algebird is Twitter's abstract algebra library for parallel aggregation and approximation. One can use Algebird `Aggregator`s and `Semigroup`s with:
- `aggregate` and `sum` on `SCollection[T]` ([ScalaDoc](http://spotify.github.io/scio/#com.spotify.scio.values.SCollection))
- `aggregateByKey` and `sumByKey` on `SCollection[(K, V)]` ([ScalaDoc](http://spotify.github.io/scio/#com.spotify.scio.values.PairSCollectionFunctions))

See [AlgebirdSpec.scala](https://github.com/spotify/scio/blob/master/scio-examples/src/test/scala/com/spotify/scio/examples/extra/AlgebirdSpec.scala) for more details.

Also see Algebird [wiki](https://github.com/twitter/algebird/wiki) and this [wiki page](https://github.com/spotify/scio/wiki/Algebird).