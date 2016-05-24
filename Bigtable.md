First, please read Google's official [doc](https://cloud.google.com/bigtable/docs/creating-cluster). Make sure you have hbase client setup and proper version of `alpn-boot`.

### Bigtable example

This depends on APIs from `scio-bigtable` and imports from `com.spotify.scio.bigtable._`. It also depends on an early release of `com.google.cloud.bigtable:bigtable-hbase-dataflow` and may change in the future.

Look at example [here](https://github.com/spotify/scio/blob/master/scio-examples/src/main/scala/com/spotify/scio/examples/extra/BigtableExample.scala).