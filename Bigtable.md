First please read Google's official [doc](https://cloud.google.com/bigtable/docs/how-to). Make sure you have hbase client setup and proper version of `alpn-boot`.

### Bigtable example

This depends on APIs from `scio-bigtable` and imports from `com.spotify.scio.bigtable._`. It also depends on an early release of `com.google.cloud.bigtable:bigtable-hbase-dataflow` and may change in the future.

Look at example [here](https://github.com/spotify/scio/blob/master/scio-examples/src/main/scala/com/spotify/scio/examples/extra/BigtableExample.scala).

## Common issues 

#### Size of the cluster vs Dataflow cluster

As a general note when writing to Bigtable from Dataflow you should at most use the # of Bigtable nodes you have * 3 cpus. Otherwise Bigtable will be overwhelmed and throttle the writes (and the reads)

#### Cell compression

Bigtable doesn't compress cell values > 256Kb

#### BigtableIO

The BigtableIO included in the Dataflow SDK is not recommended for use. It is not written by the Bigtable team and is significantly less performant than the HBase Bigtable Dataflow connector. Please see the example above for the recommended API.

#### Key structure

Your row keys should not contain common parts at the beginning of the key, doing so would overload specific Bigtable nodes. For example, if your row is identifiable by `user-id` and `date` key - do you use `date\user-id`, instead use `user-id/date` or even better in case of `date` use Bigtable `version/timestamp`.

#### Performance

Read Google [doc](https://cloud.google.com/bigtable/docs/performance).