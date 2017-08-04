## Read Avro files

Scio comes with support for reading Avro files. Avro supports Generic or Specific records, Scio supports both via the same method (`avroFile`), but depending on the type parameter.

#### Specific record:

```
# SpecificRecordClass is your Avro generated class
sc.avroFile[SpecificRecordClass]("gs://path-to-data/lake/part-*.avro").map(record => ???)
# `record` is of your SpecificRecordClass type
```

#### Generic record:

```
import org.apache.avro.generic.GenericRecord
sc.avroFile[GenericRecord]("gs://path-to-data/lake/part-*.avro", yourAvroSchema).map(record => ???)
# `record` is of GenericRecord type
```

## Write Avro files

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

## Rules for schema evolution

* Unless impossible, provide default values for your fields.
* New field must have a default value.
* You can only delete field which has default value.
* Do not change data type of an existing fields - if needed add new field to the schema.
* Do not rename existing fields - if needed use aliases.

## Common issues/guidelines

* Follow Avro [guidelines](http://avro.apache.org/docs/current/spec.html) (specifically schema evolution [one](https://github.com/spotify/scio/wiki/Avro#rules-for-schema-evolution))
* Wherever possible use Specific records
* Use `Builder` pattern to construct Avro records