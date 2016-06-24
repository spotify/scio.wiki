Right now we have 1 main and 2 feature branches in Scio.
- `master` - this is the main development branch
- `apache-beam` - depends on [Apache Beam Java SDK](https://github.com/apache/incubator-beam/tree/master/sdks/java) instead of [Dataflow Java SDK](https://github.com/GoogleCloudPlatform/DataflowJavaSDK)
- `sql-2011` - uses [BigQuery SQL-2011](https://cloud.google.com/bigquery/sql-reference/) dialect by default

To keep the branches in sync:
- pull requests should be submitted to `master` branch
- `sql-2011` should be rebased regularly on top of `master`
- `master` should be merged into `apache-beam` regularly

We are also donating Scio to Apache Beam as a [Scala DSL](https://github.com/nevillelyh/incubator-beam/tree/neville/scala). Commits in `scio:apache-beam` should be regularly applied to `incubator-beam`.