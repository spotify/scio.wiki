Scio `0.7.0` introduces a new `ScioIO[T]` trait to simplify IO implementation and stubbing in `JobTest`.

## Dependencies

- Before `0.7.0`
  - `scio-core` depends on `scio-avro` and `scio-bigquery`
  - `ScioContext` and `SCollection[T]` have Avro, object file, Protobuf file and BigQuery methods out of the box
- After `0.7.0`
  - `scio-core` no longer depends on `scio-avro` and `scio-bigquery`
  - Import `com.spotify.scio.avro._` to get Avro, object file, Protobuf file methods on `ScioContext` and `SCollection[T]`
  - Import `com.spotify.scio.bigquery._` to get BigQuery methods on `ScioContext` and `SCollection[T]`
 
## `ScioIO[T]`

- `com.spotify.scio.bigquery`
  - `BigQueryIO[T]`
- `com.spotify.scio.io`
  - `TextIO`
  - `PubsubIO[T]`
  - `DatastoreIO`