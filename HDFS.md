## Settings

To access HDFS from a Scio job, Hadoop configuration files (`core-site.xml`, `hdfs-site.xml`, etc.) must be present in `src/main/resources`.

The following example handles local, GCS and HDFS in the same job code.

```scala
import com.spotify.scio.hdfs._

val input = args("input")
val output = args("output")

val pipe = if (input.startsWith("hdfs://")) {
  sc.hdfsTextFile(input)  // HDFS
} else {
  sc.textFile(input)  // local or GCS
}

val result = pipe
  .map(/*...*/)
  .reduce(/*...*/)

if (output.startsWith("hdfs://")) {
  result.saveAsHdfsTextFile(output)  // HDFS
} else {
  result.saveAsTextFile(output)  // local or GCS
}
```

### Running locally
You local environment needs access to the name and data nodes in the Hadoop cluster when running a job locally.

### Running on Dataflow service
When running a job on the Dataflow managed service, worker VM instances need access to the Hadoop cluster. Set `--network` to one that has proper setup, e.g. VPN to your on-premise cluster or another cloud provider.

### Use HDFS from Scio REPL

By default Scio REPL doesn't ship with support for HDFS (more specifically it doesn't include `scio-hdfs` artifacts). To build Scio REPL with HDFS support - in `build.sbt` add `scioHdfs` as dependancy for `scioRepl`, like this:

```
lazy val scioRepl: Project = Project(
  "scio-repl",
  file("scio-repl"),
 ...
).dependsOn(
  scioCore,
  scioHdfs
)
```

next, add your `core-site.xml` and `hdfs-site.xml` in `scio-repl/src/main/resources` - so that it looks like this:

```
$ pwd
~/projects/scio
$ ls scio-repl/src/main/resources
core-site.xml hdfs-site.xml
```

and finally assembly new Scio REPL jar:

```
$ sbt 'project scio-repl' assembly
```

## Common issues

### java.io.IOException: No FileSystem for scheme: hdfs

This is a common issue with fat jars built with [sbt-assembly](https://github.com/sbt/sbt-assembly) plugin. It's related to Hadoop filesystem registration services file - there are multiple jars that provide the same file with configuration, in your case most probably only one is picked (and it's not the one holding configuration for HDFS filesystem).

##### Possible solutions

* 1st solution - if you are using [sbt-assembly](https://github.com/sbt/sbt-assembly) plugin - merge those service files, so in your sbt merge configuration add strategy:

```
mergeStrategy in assembly <<= (mergeStrategy in assembly) { (old) => {
    case PathList("META-INF", "services", "org.apache.hadoop.fs.FileSystem") => MergeStrategy.concat
    case s => old(s)
  }
}
```

 * 2nd solution - give [sbt-pack](https://github.com/xerial/sbt-pack) a try, it creates a directory/tarball of all dependency jars without explicit merging/fatjars.

More on this/related issues [here](http://stackoverflow.com/questions/17265002/hadoop-no-filesystem-for-scheme-file).