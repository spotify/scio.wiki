The `OverrideTypeProvider` trait allows the user to provide custom mappings from BigQuery types to custom Scala types.

This can be used for a number of use cases:
* Using higher level types in Scio in order to be explicit about what your data is
* Custom code can be run when you create new objects to do things like data validation or simple transformation

The methods in the Scala trait allow you to inspect the incoming types from BigQuery and decide if you'd like to provide an alternative type mapping to your own custom type.  You also must tell Scio how to convert your types back into BigQuery data types.

Once you implement the `OverrideTypeProvider` with your own custom types you can supply it to the `OverrideTypeProviderFinder` by specifying a JVM System property as below.

`System.setProperty( "OVERRIDE_TYPE_PROVIDER", "com.spotify.scio.bigquery.validation.SampleOverrideTypeProvider" )`

Since this feature uses Scala macros you must do this at initialization time.  One easy way to do this is in the `build.sbt` file for your project.  This would look like below.

```
initialize in Test ~= { _ => System.setProperty( "OVERRIDE_TYPE_PROVIDER", "com.spotify.scio.bigquery.validation.SampleOverrideTypeProvider" )
}
```

Currently only one `OverrideTypeProvider` is allowed per sbt project.

This provider is loaded using Reflection at macro expansion time and at runtime as well.