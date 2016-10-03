Here are some common guidelines for building efficient, cost-effective, and maintainable pipelines. They apply to most use cases but feel free to tweak based on your needs.

* Leverage BigQuery, especially BigQuery SELECT query as input whenever possible. BigQuery has a very efficient columnar storage engine, can scale independently from Scio/Dataflow clusters and probably cheaper and easier to write than handcrafted Scala/Java pipeline code.
* Use BigQuery as an intermediate storage, especially if downstream jobs do a lot of slicing and dicing on rows and columns. Feel free to de-normalize data and use wide rows.
* Prefer combine/aggregate/reduce transforms over groupByKey. Keep in mind that a reduce operation must be [associative](https://en.wikipedia.org/wiki/Associative_property) and [commutative](https://en.wikipedia.org/wiki/Commutative_property).
* Prefer `sum`/`sumByKey` over `reduce`/`reduceByKey` for basic data types. They use Algebird `Semigroup`s and are often more optimized than hard coded reduce functions.
* Use Scio REPL to get familiar with Scio and perform ad-hoc experiments, but don't use it as a replacement for unit tests.
* Use Bigtable or Datastore depending on [requirements](https://github.com/spotify/scio/wiki/Bigtable#bigtable-vs-datastore) for serving pipeline output to production services.
* For streaming jobs with periodically updated state, i.e. log decoration with metadata, keep (and update) states in Bigtable, and do look ups from the streaming job (read more about [Bigtable key structure](https://github.com/spotify/scio/wiki/Bigtable#key-structure)).
* If doing expensive joins, and you see the job getting stuck, try changing the machine type to n1-standard-4 and reducing the number of max workers.