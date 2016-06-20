#### Short version:

* whenever possible leverage BigQuery - this includes both columnar storage and SQL engine
* use BigQuery as an intermediate storage, especially if downstream jobs require full scans or column projection, use supernova schema if needed
* use aggregation/combiner (instead of GroupBy followed by Reduction) whenever possible
* use Scio REPL to get familiar with Scio or do a ad-hoc experiments, don't use it as a replacement for unit tests
* use Bigtable or Datastore (depending on the [requirements](https://github.com/spotify/scio/wiki/Bigtable#bigtable-vs-datastore)) to serve final datasets to your backend


