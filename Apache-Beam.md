Starting from version 0.3.0, Scio will use [Apache Beam](https://beam.apache.org/) instead of Google Cloud [Dataflow Java SDK](https://github.com/GoogleCloudPlatform/DataflowJavaSDK) as its core dependencies and will introduce a few breaking changes.

- `DataflowPipelineRunner` is renamed to `DataflowRunner`
- Custom IO, i.e. `ScioContext#customInput` and `SCollection#saveAsCustomOutput` now require a `name: String` parameter
- `BlockingDataflowPipelineRunner` is removed and `ScioContext#close()` will not block execution; use `sc.close().waitUntilFinish()` to retain the blocking behavior
- `scio-bigtable` no longer depends on HBase and uses native Bigtable API