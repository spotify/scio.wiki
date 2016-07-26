## API questions

### What's the status of Scio?

Scio is currently under heavy development so bear in mind that there might be breaking API changes and some features are experimental. However it's already being used by a few teams within Spotify for production data pipelines running on [Google Cloud Dataflow](https://cloud.google.com/dataflow/) service.

### How does Scio API compare to that of Scalding or Spark?

Check out [Big Data Rosetta Code](https://github.com/spotify/big-data-rosetta-code) for some snippets.

### What are GCE availability zone, GCS bucket location and BigQuery dataset location?

- GCE [availability zone](https://cloud.google.com/compute/docs/zones) is where the Google Cloud Dataflow service spins up VM instances for your job, e.g. `us-east1-a`.
- Each GCS bucket (`gs://bucket`) has a [storage class](https://cloud.google.com/storage/docs/storage-classes) and [bucket location](https://cloud.google.com/storage/docs/bucket-locations) that affects availability, latency and price. The location should be close to GCE availability zone. Dataflow uses `--stagingLocation` for job jars, temporary files and BigQuery I/O.
- Each BigQuery dataset has a location (e.g. `US`, `EU`) and every table inside are stored in the same location. Tables in a `JOIN` must be from the same region. Also one can only import/export tables to a GCS bucket in the same location. Scio will create a staging dataset for `ScioContext#bigQuerySelect` and `@BigQueryType.fromQuery` in `-Dbigquery.staging_dataset.location`. This location should be the same as that of your `--stagingLocation` GCS bucket.

Because of these limitations and performance reasons, make sure `--zone`, `--stagingLocation` and `-Dbigquery.staging_dataset.location` are consistent.

### How do I use [Dataflow Java SDK](https://github.com/GoogleCloudPlatform/DataflowJavaSDK) API in Scio?

Scio exposes a few things to allow easy integration with native Dataflow Java SDK API, notably:

- `ScioContext#applyTransform` to apply a `PTransform[_ >: PBegin, PCollection[T]]` (source) and get a `SCollection[T]`.
- `SCollection#applyTransform` to apply a `PTransform[_ >: PCollection[T], PCollection[U]]` and get a `SCollection[U]`
- `SCollection#applyTransform` to apply a `PTransform[_ >: PCollection[T], PDone]` (sink) and get a `PDone`.

See [DataflowExample.scala](https://github.com/spotify/scio/blob/master/scio-examples/src/main/scala/com/spotify/scio/examples/extra/DataflowExample.scala) for more details.

## Programming questions

### How do I use [Algebird](https://github.com/twitter/algebird) in Scio?

Algebird is Twitter's abstract algebra library for parallel aggregation and approximation. One can use Algebird `Aggregator`s and `Semigroup`s with `SCollection[T]` and `SCollection[(K, V)]`. See [this wiki](https://github.com/spotify/scio/wiki/Algebird) for more details.

### How do I work with nested `Option[T]`s in type safe BigQuery?

Any nullable field in BigQuery is translated to `Option[T]` by the type safe BigQuery API and it can be clunky to work with rows with multiple or nested fields. For example:

```scala
if (row.getUser.isDefined) {  // Option[User]
  val email = row.getUser.get.getEmail  // Option[String]
  if (email.isDefined) {
    doSomething(email.get)
  }
}
```

For comprehension is a nicer alternative in these cases:
```scala
val e = for (u <- row.getUser; e <- u.getUser) yield e  // Option[String]
e.foreach(doSomething)
```

Also see this [blog article](https://dzone.com/articles/scala-comprehensions-options).

### What does "Cannot prove that `T1` <:< `T2`" mean?

Some sink methods have an implicit argument like this which means element type `T` of `SCollection[T]` must be a sub-type of `TableRow` in order to save it to BigQuery. You have to map out elements to the required type before saving.

```scala
def saveAsBigQuery(tableSpec: String)(implicit ev: T <:< TableRow)
}
```

In the case of `saveAsTypedBigQuery` you might get an "Cannot prove that `T` <:< com.spotify.scio.bigquery.types.BigQueryType.HasAnnotation." error message. This API requires an `SCollection[T]` where `T` is a case class annotated with `@BigQueryType.toTable`. For example:

```scala
@BigQueryType.toTable
case class Result(user: String, score: Int)

p.map(kv => Result(kv._1, kv._2)).saveAsTypedBigQuery(args("output"))
```

Note that Scio uses [Macro Annotations](http://docs.scala-lang.org/overviews/macros/annotations.html) and [Macro Paradise](http://docs.scala-lang.org/overviews/macros/paradise.html) plugin to implement annotations. You need to add Macro Paradise plugin to your scala compiler as described here [http://docs.scala-lang.org/overviews/macros/paradise.html](http://docs.scala-lang.org/overviews/macros/paradise.html)

### How to make type-safe BigQuery case classes work in IntelliJ IDEA?

See [[BigQueryType and IntelliJ IDEA]]

## Common issues

### How do I fix `SocketTimeoutException` with BigQuery?

BigQuery requests may sometimes timeout, i.e. for complex queries over many tables.
```
exception during macro expansion: 
[error] java.net.SocketTimeoutException: Read timed out
```

It can be fixed by increasing the timeout settings (default 20s).
```bash
sbt -Dbigquery.connect_timeout=30000 -Dbigquery.read_timeout=30000
```

### Why are my transforms named `main@{NativeMethodAccessorImpl.java:-2}` in the UI?

Scio traverses JVM stack trace to figure out the proper name of each transform, i.e. `flatMap@{UserAnalysis.scala:30}` but may get confused if your jobs are under the `com.spotify.scio` package. Move them to a different package, e.g. `com.spotify.analytics` to fix the issue.

### Invalid default BigQuery credentials

If you don't specify a secret credential file for BigQuery `[1]`, Scio will use your default credentials (via [GoogleCredential.getApplicationDefault](https://github.com/google/google-auth-library-java/blob/master/oauth2_http/java/com/google/auth/oauth2/GoogleCredentials.java#L40)), which:

```
Returns the Application Default Credentials which are credentials that identify and
authorize the whole application. This is the built-in service account if running on Google
Compute Engine or the credentials file from the path in the environment variable
GOOGLE_APPLICATION_CREDENTIALS.
```

If you have issues with your default credentials, double check the `GOOGLE_APPLICATION_CREDENTIALS` environment variable. It's possible that you have some outdated credential file.

`[1]` Keep in mind that you can specify your credential file via `-Dbigquery.secret` or `GOOGLE_APPLICATION_CREDENTIALS` environment variable.

### SBT running out of memory

SBT might run out of memory sometimes and show an `OutOfMemoryError: Metaspace` error. Override default memory setting with `-mem <integer>`, e.g. `sbt -mem 1024`.

### RESOURCE_EXHAUSTED: IO error: No space left on disk

These errors usually indicate that you have allocated insufficient local disk space to process your job. If you are running your job with default settings, your job is running on 3 workers, each with 250 GB of local disk space. Consider modifying the default settings to increase the number of workers available to your job (via `--numWorkers`), to increase the default disk size per worker (via `--diskSizeGb`).

### Why are doesn't my typed BigQuery datatype update?

If you change a BigQuery table's schema, your `@BigQueryType.fromTable` or similar macro type definiton might not update. To solve this problem, remove the cache of BigQuery metadata in your project by deleting the folder `.bigquery`.