First, please read Google's official [doc](https://cloud.google.com/bigtable/docs/creating-cluster). Make sure you have hbase client setup (if you plan to use hbase adapter aka v1) and proper version of `alpn-boot`.

### Bigtable example v1 (Recommended)

This depends on APIs from `scio-bigtable` and imports from `com.spotify.scio.bigtable._`. It also depends on an early release of `com.google.cloud.bigtable:bigtable-hbase-dataflow` and may change in the future.

Look at example [here](https://github.com/spotify/scio/blob/master/scio-examples/src/main/scala/com/spotify/scio/examples/extra/BigtableV1Example.scala).

### Bigtable example v2 

This depends on native APIs in `scio-core` and `BigtableIO` from Dataflow Java SDK 1.5.0+. Do not depend on `scio-bigtable` or you might end up in dependancy hell.

Check out example [here](https://github.com/spotify/scio/blob/master/scio-examples/src/main/scala/com/spotify/scio/examples/extra/BigtableV2Example.scala).

### Bigtable in REPL:

Let's read some data from GCS, count words and put results in Bigtable. Make sure to edit your `alpn-boot` jar location. This example is using native Bigtable API available in Dataflow SDK. Example:

```
java -XX:+UseConcMarkSweepGC -Xms1024m -Xmx2048m -Xbootclasspath/p:/tmp/hbase-1.1.2/lib/bigtable/alpn-boot-8.1.4.v20150727.jar -jar scio-repl-0.1.4.jar
Welcome to
                 _____
    ________________(_)_____
    __  ___/  ___/_  /_  __ \
    _(__  )/ /__ _  / / /_/ /
    /____/ \___/ /_/  \____/   version 0.1.4

Using Scala version 2.11.8 (Java HotSpot(TM) 64-Bit Server VM, Java 1.8.0_51)

Type in expressions to have them evaluated.
Type :help for more information.

Using 'foobar' as your BigQuery project.
BigQuery client available as 'bq'
Scio context available as 'sc'

import com.google.bigtable.v1._
import com.google.cloud.bigtable.config.BigtableOptions
import com.google.bigtable.v1.Mutation.SetCell
import com.google.protobuf.ByteString

// Bigtable spec:
val btOpts = new BigtableOptions.Builder().
  setProjectId(<project-id>).
  setClusterId(<bigtable-cluster-id>).
  setZoneId(<zone-id>).build()

// Read data from GCS and count words:
val wc = sc.textFile("gs://dataflow-samples/shakespeare/hamlet.txt").
  flatMap(_.split("[^a-zA-Z]+")).
  filter(_.nonEmpty).
  countByValue

// Convert data to Bigtable cells:
val cells = wc.map({case (word, count) => {
  (ByteString.copyFrom(word.getBytes), Iterable(Mutation.newBuilder().
    setSetCell(SetCell.newBuilder().
      setFamilyNameBytes(ByteString.copyFromUtf8("count")).
      setColumnQualifier(ByteString.copyFromUtf8("long")).
      setValue(ByteString.copyFromUtf8(count.toString)).
      setTimestampMicros(-1)).
    build())
)}})

// Save to Bigtable table:
cells.saveAsBigtable(<table-name>, btOpts)

// Trigger pipeline:
sc.close()
```