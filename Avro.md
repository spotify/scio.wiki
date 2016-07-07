## Read Avro file

Scio comes with support for reading Avro files. Avro supports Generic or Specific records, Scio supports both via the same method (`avroFile`), but depending on the type parameter.

#### Specific record:

```
# SpecificRecordClass is your Avro generated class
sc.avroFile[SpecificRecordClass]("gs://path-to-data/lake/part-*.avro")
```

#### Generic record:

```
import org.apache.avro.generic.GenericRecord
sc.avroFile[GenericRecord]("gs://path-to-data/lake/part-*.avro", yourAvroSchema)
```

## Write Avro file

Scio comes with support for writing Avro files. Avro supports Generic or Specific records, Scio supports both via the same method (`saveAsAvroFile`), but depending on the type of the content of `SCollection`.

#### Specific record:

```
# type of Specific Avro records will hold information about schema,
# therefor Scio will figure out the schema by itself
sc.map(<build specific Avro records>)
  .saveAsAvroFile("gs://path-to-data/lake/output")
```

#### Generic record:

```
# given that avro records are generic, Scio can't figure out the schema of records,
# thus requires additional argument `schema`
sc.map(<build generic Avro records>)
  .saveAsAvroFile("gs://path-to-data/lake/output", schema = yourAvroSchema)
```