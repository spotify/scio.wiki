First please read Google's official [doc](https://cloud.google.com/bigtable/docs/how-to). Make sure you have hbase client setup and proper version of `alpn-boot`.

### Bigtable example

This depends on APIs from `scio-bigtable` and imports from `com.spotify.scio.bigtable._`. It also depends on an early release of `com.google.cloud.bigtable:bigtable-hbase-dataflow` and may change in the future.

Look at example [here](https://github.com/spotify/scio/blob/master/scio-examples/src/main/scala/com/spotify/scio/examples/extra/BigtableExample.scala).

### Common pitfalls 

#### Size of the cluster vs Dataflow cluster

As a general note when writing to Bigtable from Dataflow you should at most use the # of Bigtable nodes you have * 3 cpus. Otherwise Bigtable will be overwhelmed and throttle the writes (and the reads)