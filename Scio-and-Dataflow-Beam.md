Scio aims to be a thin wrapper on top of Dataflow/Beam while offering idiomatic Scala style API.

## Basics

- [`ScioContext`](http://spotify.github.io/scio/#com.spotify.scio.ScioContext) wraps [`Pipeline`](https://cloud.google.com/dataflow/java-sdk/JavaDoc/com/google/cloud/dataflow/sdk/Pipeline)
- [`SCollection`](http://spotify.github.io/scio/#com.spotify.scio.values.SCollection) wraps [`PCollection`](https://cloud.google.com/dataflow/java-sdk/JavaDoc/com/google/cloud/dataflow/sdk/values/PCollection)
- Most [`PTransform`](https://cloud.google.com/dataflow/java-sdk/JavaDoc/com/google/cloud/dataflow/sdk/transforms/PTransform) are implemented as idiomatic Scala methods on `SCollection` e.g. `map`, `flatMap`, `filter`, `reduce`.
- [`PairSCollectionFunctions`](http://spotify.github.io/scio/#com.spotify.scio.values.PairSCollectionFunctions) and [`DoubleSCollectionFunctions`](http://spotify.github.io/scio/#com.spotify.scio.values.DoubleSCollectionFunctions) are specialized version of `SCollection` implemented via the Scala "[pimp my library](https://coderwall.com/p/k_1jzw/scala-s-pimp-my-library-pattern-example)" pattern.
- An `SCollection[(K, V)]` is automatically converted to a `PairSCollectionFunctions` which provides key-value operations, e.g. `groupByKey`, `reduceByKey`, `cogroup`, `join`.
- An `SCollection[Double]` is automatically converted to a `DoubleSCollectionFunctions` which provides statistical operations, e.g. `stddev`, `variance`.

## IO

- Most [`IO`](https://cloud.google.com/dataflow/java-sdk/JavaDoc/com/google/cloud/dataflow/sdk/io/package-summary.html) Read transforms are implemented as methods on `ScioContext`, e.g. `avroFile`, `textFile`, `bigQueryTable`.
- Most `IO` Write transforms are implemented as methods on `SCollection`, e.g. `saveAsAvroFile`, `saveAsTextFile`, `saveAsBigQueryTable`.
- These IO operations also detects when the `ScioContext` is running in a [`JobTest`](http://spotify.github.io/scio/#com.spotify.scio.testing.JobTest$) and manages test IO in memory.
- Write options also return a `Future[Tap[T]]` where [`Tap`](http://spotify.github.io/scio/#com.spotify.scio.io.Tap) abstract away the logic of reading the dataset directly as an `Iterator[T]` or re-opening it in another `ScioContext`. The `Future` is complete once the job finishes. This can be used to do light weight pipeline orchestration e.g. [WordCountOrchestration.scala](../tree/master/scio-examples/src/main/scala/com/spotify/scio/examples/extra/WordCountOrchestration.scala).
