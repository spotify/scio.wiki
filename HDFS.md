## Settings

To access HDFS from a Scio job, Hadoop configuration files (`core-site.xml`, `hdfs-site.xml`, etc.) must be present in `src/main/resources`.

### Running locally
You local environment needs access to the name and data nodes in the Hadoop cluster when running a job locally.

### Running on Dataflow service
When running a job on the Dataflow managed service, worker VM instances need access to the Hadoop cluster. Set `--network` to one that has proper setup, e.g. VPN to your on-premise cluster or another cloud provider.

## Common issues

### java.io.IOException: No FileSystem for scheme: hdfs

This is a common issue when running fat jars built with [sbt-assembly](https://github.com/sbt/sbt-assembly) plugin. It's related to Hadoop filesystem registration services file - there are multiple jars that provide the same file with configuration, in your case most probably only one is picked (and it's not the one holding configuration for HDFS filesystem). The solution is to merge those files, so in your sbt merge configuration add strategy:

```
mergeStrategy in assembly <<= (mergeStrategy in assembly) { (old) => {
    case PathList("META-INF", "services", "org.apache.hadoop.fs.FileSystem") => MergeStrategy.concat
    case s => old(s)
  }
}
```

More on this/related issues [here](http://stackoverflow.com/questions/17265002/hadoop-no-filesystem-for-scheme-file).