The `OverrideTypeProvider` trait allows the user to provide custom mappings from BigQuery types to custom Scala types.

This can be used for a number of use cases:
* Using higher level types in Scio in order to be explicit about what your data is
* Custom code can be run when you create new objects to do things like data validation or simple transformation

The methods in the Scala trait allow you to inspect the incoming types from BigQuery and decide if you'd like to provide an alternative type mapping to your own custom type.  You also must tell Scio how to convert your types back into BigQuery data types.