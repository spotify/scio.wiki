Scio
====

![Scio Logo](https://raw.github.com/spotify/scio/master/logo/logo.png)

> Ecclesiastical Latin IPA: /ˈʃi.o/, [ˈʃiː.o], [ˈʃi.i̯o]

> Verb: I can, know, understand, have knowledge.

Scio is a Scala API for [Apache Beam](https://beam.apache.org/) and [Google Cloud Dataflow](https://github.com/GoogleCloudPlatform/DataflowJavaSDK) inspired by [Apache Spark](http://spark.apache.org/) and [Scalding](https://github.com/twitter/scalding).

Scio `0.3.0` and future versions depend on Apache Beam (`org.apache.beam`) while earlier versions depend on Google Cloud Dataflow SDK (`com.google.cloud.dataflow`). See this [page](https://github.com/spotify/scio/wiki/Apache-Beam) for a list of breaking changes.

If you are new to Apache Beam and distributed data processing, check out the [Beam Programming Guide](https://beam.apache.org/documentation/programming-guide/) first for a detailed explanation of the Beam programming model and concepts. If you have experience with other Scala data processing libraries, check out this comparison between [[Scio, Scalding and Spark]]. Finally check out this document about the relationship between [[Scio, Beam and Dataflow]].

Example Scio pipelines and tests can be found under [scio-examples](https://github.com/spotify/scio/tree/master/scio-examples/src). A lot of them are direct ports from Beam's Java [examples](https://github.com/apache/beam/tree/master/examples). Also see [Big Data Rosetta Code](https://github.com/spotify/big-data-rosetta-code) for common data processing code snippets in Scio, Scalding and Spark.

## Getting help
- [![Join the chat at https://gitter.im/spotify/scio](https://badges.gitter.im/spotify/scio.svg)](https://gitter.im/spotify/scio)
- [![Google Group](https://img.shields.io/badge/Google%20Group-scio--users-blue.svg)](https://groups.google.com/forum/#!forum/scio-users)
- [![Stack Overflow](https://img.shields.io/badge/Stack%20Overflow-spotify--scio-yellow.svg)](http://stackoverflow.com/questions/tagged/spotify-scio)

## Documentation
- [ScalaDocs](http://spotify.github.com/scio) - current API documentation
- [[Scio REPL]] - tutorial for the interactive Scio REPL
- [[Scio, Beam and Dataflow]] - how Scio concepts map to Beam and Dataflow
- [[Scio, Scalding and Spark]] - comparison of these frameworks
- [[Scio data guideline]] - guideline for common problems
- [[FAQ]] - frequently asked questions
- [[Powered By]] - see who is using Scio in production
- IO:
  - [[Type safe BigQuery]] - tutorial for the type safe BigQuery API
  - [[HDFS]] - using Scio with HDFS files
  - [[Bigtable]] - using Scio with Bigtable
  - [[Avro]] - using Scio with Avro files
  - [[Protobuf]] - using Scio with Protobuf
- Extras:
  - [[Algebird]]
- Development:
  - [[Style Guide]]
  - [[How to Release]]
  - [[Design Philosophy]]
- Misc:
  - [[Apache Beam]]

- Projects using Scio
  - [Featran](https://github.com/spotify/featran) - A Scala feature transformation for data science and machine learning
  - [Big Data Rosetta Code](https://github.com/spotify/big-data-rosetta-code) - code snippets for solving common big data problems in various platforms. Inspired by [Rosetta Code](http://rosettacode.org/).
  - [Ratatool](https://github.com/spotify/ratatool) - A tool for random data sampling and generation, which includes [BigDiffy](https://github.com/spotify/ratatool/blob/master/src/main/scala/com/spotify/ratatool/diffy/BigDiffy.scala), a Scio library for pairwise field-level statistical diff of data sets. See [slides](http://www.lyh.me/slides/bigdiffy.html) for more.

- Further readings
  - [The world beyond batch: Streaming 101](https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-101)
  - [The world beyond batch: Streaming 102](https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-102)
  - [Dataflow/Beam & Spark: A Programming Model Comparison](https://cloud.google.com/dataflow/blog/dataflow-beam-and-spark-comparison)
  - [VLDB paper](http://www.vldb.org/pvldb/vol8/p1792-Akidau.pdf) on the Dataflow Model

- Presentations about Scio
  - [Sorry - How Bieber broke Google Cloud at Spotify](https://www.slideshare.net/sinisalyh/sorry-how-bieber-broke-google-cloud-at-spotify) - Scala Up North 2017 Talk
  - [Scio - Moving to Google Cloud A Spotify Story](https://www.slideshare.net/sinisalyh/scio-moving-to-google-cloud-a-spotify-story) - Philly ETE 2017 Talk
  - [Scio - A Scala API for Google Cloud Dataflow & Apache Beam](http://www.slideshare.net/sinisalyh/scio-a-scala-api-for-google-cloud-dataflow-apache-beam) - Scala by the Bay 2016 Talk
  - [From stream to recommendation with Cloud Pub/Sub and Cloud Dataflow](https://www.youtube.com/watch?v=xT6tQAIywFQ) - GCP NEXT 16 Talk
  - [Apache Beam Presentation Materials](http://beam.incubator.apache.org/presentation-materials/)

## Getting Started

First install the [Google Cloud SDK](https://cloud.google.com/sdk/) and create a [Google Cloud Storage](https://cloud.google.com/storage/) bucket for your project, e.g. `gs://my-bucket`. Make sure it's in the same region as the [BigQuery](https://cloud.google.com/bigquery/) datasets you want to access and where you want Dataflow to launch workers on GCE.

Scio may need Google Cloud's application default credentials when for features like BigQuery. Run the following command to set it up.

```bash
gcloud auth application-default login
```

### Building Scio

Scio is built using [SBT](http://www.scala-sbt.org/). To build Scio and publish artifacts locally, run:

```bash
git clone git@github.com:spotify/scio.git
cd scio
sbt publish-local
```

### Running the Examples

You can execute the examples locally from SBT. By default pipelines will be executed using the [`DirectRunner`](https://beam.apache.org/documentation/sdks/javadoc/0.6.0/org/apache/beam/runners/direct/DirectRunner.html) and local filesystem will be used for input and output. Have a [look through them](https://github.com/spotify/scio/tree/master/scio-examples/src/main/scala/com/spotify/scio/examples) once you're ready to figure out more, they're a great resource learning to write Scio pipelines!

```
neville@localhost scio $ sbt
[info] ...
> project scio-examples
[info] ...
> runMain com.spotify.scio.examples.WordCount --input=<FILE PATTERN> --output=<DIRECTORY>
```

Note that unlike Hadoop, Scio or Dataflow input should be file patterns and not directories, i.e. `gs://bucket/path/part-*.txt` and not `gs://bucket/path`. Output on the other hand should be directories just like Hadoop, so `gs://bucket/path` will produce files like `gs://bucket/path/part-00000-of-00005.txt`.

Use the [`DataflowRunner`](https://beam.apache.org/documentation/sdks/javadoc/0.6.0/org/apache/beam/runners/dataflow/DataflowRunner.html) to execute pipelines on Google Cloud Dataflow service using managed resources in the Google Cloud Platform.

```
neville@localhost scio $ sbt -Dbigquery.project=<BILLING_PROJECT>
[info] ...
> project scio-examples
[info] ...
> runMain com.spotify.scio.examples.WordCount
--project=<PROJECT ID>
--zone=<GCE AVAILABILITY ZONE> --runner=DataflowRunner
--input=<FILE PATTERN> --output=<DIRECTORY>
```

The Cloud Platform `project` refers to its name (not number). GCE availability `zone` should be in the same region as the BigQuery datasets and GCS bucket.

### SBT project setup

To create a new SBT project using Giter8 [scio-template](https://github.com/spotify/scio-template.g8), simply:

```
sbt new spotify/scio-template.g8
```

Or add the following to your `build.sbt` (the compiler plugin dependency is only needed for the type safe BigQuery API):

```scala
libraryDependencies ++= Seq(
  "com.spotify" %% "scio-core" % "0.3.4",
  "com.spotify" %% "scio-test" % "0.3.4" % "test"
)

addCompilerPlugin("org.scalamacros" % "paradise" % "2.1.0" cross CrossVersion.full)
```

### BigQuery Settings

You may need a few extra settings to use BigQuery queries as pipeline input.

```
sbt -Dbigquery.project=<PROJECT-NAME>
```

- `bigquery.project`: GCP project to make BigQuery requests with at compile time.
- `bigquery.secret`: By default the credential in Google Cloud SDK will be used. A JSON secret file can be used instead with `-Dbigquery.secret=secret.json`.

### Options

The following options should be specified when running a job on Google Cloud Dataflow service.

- `--project` - The project ID for your Google Cloud Project. This is required if you want to run your pipeline using the Cloud Dataflow managed service.
- `--zone` - The Compute Engine [availability zone](https://cloud.google.com/compute/docs/zones) for launching worker instances to run your pipeline.

For pipeline execution parameters and optimization, see the following documents.

- [Specifying Pipeline Execution Parameters](https://cloud.google.com/dataflow/pipelines/specifying-exec-params)
- [Service Optimization and Execution](https://cloud.google.com/dataflow/service/dataflow-service-desc)

The defaults should work well for most cases but we sometimes tune the following parameters manually.
- `--workerMachineType` - start with smaller types like `n1-standard-1` and go up if you run into memory problem. `n1-standard-4` works well for a lot of our memory hungry jobs.
- `--maxNumWorkers` - avoid setting it to too high, i.e. 1000 or close to quota, since that reduces available instances for other jobs and more workers means more expensive shuffle.
- `--diskSizeGb` - increase this if you run into disk space problem during shuffle, or alternatively optimize code by replacing `groupByKey` with `reduceByKey` or `sumByKey`.
- `--workerDiskType` - specify SSD for jobs with really expensive shuffles. See a list of disk types [here](https://cloud.google.com/compute/docs/reference/latest/diskTypes). Also see this [page](https://cloud.google.com/compute/docs/disks/performance) about persistent disk size and type.
- `--network` - specify this if you use VPN to communicate with external services, e.g. HDFS on an on-premise cluster.

More Dataflow pipeline specific options available can be found in [`DataflowPipelineOptions`](https://beam.apache.org/documentation/sdks/javadoc/0.6.0/org/apache/beam/runners/dataflow/options/DataflowPipelineOptions.html) and super interfaces. Some more useful ones are from [`DataflowPipelineWorkerPoolOptions`](https://beam.apache.org/documentation/sdks/javadoc/0.6.0/org/apache/beam/runners/dataflow/options/DataflowPipelineWorkerPoolOptions.html).

There are a few more experimental settings that might help specific scenarios:
- `--experiments=shuffle_mode=service` - use external shuffle service instead of local disk
- `--experiments=enable_custom_bigquery_sink` - new custom sink that works around certain limitations when writing to BigQuery
- `--experiments=worker_region-<REGION>` - use specified Google Cloud region instead of zone for more flexible capacity
