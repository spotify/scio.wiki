#### Short version:

These are a common guidelines, they should fit most use cases. Think of it as a reasonable start point - but feel free to tweak these according to your use case and need.

* whenever possible leverage BigQuery - this includes both columnar storage and SQL engine
* use BigQuery as an intermediate storage, especially if downstream jobs require full scans (+ column projection), use supernova schema if needed
* use aggregation/combiner (instead of GroupBy followed by Reduction) whenever possible - keep in mind that your reduction has to be [associative](https://en.wikipedia.org/wiki/Associative_property) and [commutative](https://en.wikipedia.org/wiki/Commutative_property)
* use Scio REPL to get familiar with Scio or do a ad-hoc experiments, don't use it as a replacement for unit tests
* use Bigtable or Datastore (depending on the [requirements](https://github.com/spotify/scio/wiki/Bigtable#bigtable-vs-datastore)) to serve final datasets to your backend
* in case of a streaming job with periodically updated state - for example metadata log decoration - keep (and update) state in Bigtable and do lookups from the streaming job (read more about [Bigtable key structure](https://github.com/spotify/scio/wiki/Bigtable#key-structure))

#### Long version:

##### Coming soon ...
