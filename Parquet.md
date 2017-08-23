Scio supports reading [Parquet](http://parquet.apache.org/) files as Avro specific records. It also includes [parquet-avro-extra](https://github.com/nevillelyh/parquet-avro-extra) macros for generating column projections and row predicates using idiomatic Scala syntax.

To read a Parquet file with column projections and row predicates:

```scala
import com.spotify.scio.parquet.avro._
import com.spotify.scio.avro.TestRecord

// Macros for generating column projections and row predicates
val projection = Projection[TestRecord](_.getIntField, _.getStringField, _.getBooleanField)
val predicate = Predicate[TestRecord](x => x.getIntField > 100 && x.getBooleanField)

sc.parquetAvroFile[TestRecord]("input.parquet", projection, predicate)
  // Map out projected fields right after reading
  .map(r => (r.getIntField, r.getStringField, r.getBooleanField))
```

Note that the result `TestRecord`s are not complete Avro objects. Only the projected columns (`intField`, `stringField`, `booleanField`) are present while the rest are null. These objects may fail serialization and it's recommended that you map them out to tuples or case classes right after reading.

Also note that `predicate` logic is only applied when reading actual Parquet files but not in `JobTest`. To retain the filter behavior while using mock input, it's recommend that you do the following.

```scala
val projection = Projection[TestRecord](_.getIntField, _.getStringField, _.getBooleanField)

// Build both native filter function and Parquet FilterPredicate
// case class Predicates[T](native: T => Boolean, parquet: FilterPredicate)
val predicate = Predicate.build[TestRecord](x => x.getIntField > 100 && x.getBooleanField)

sc.parquetAvroFile[TestRecord]("input.parquet", projection, predicate.parquet)
  // filter natively with the same logic in case of mock input in `JobTest`
  .filter(predicate.native)
```