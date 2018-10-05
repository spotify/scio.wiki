Starting from Scio 0.7.0, 

## `Coder` in Apache Beam

As per [Beam's documentation](https://beam.apache.org/documentation/programming-guide/#specifying-coders)

> When Beam runners execute your pipeline, they often need to materialize the intermediate data in your PCollections, which requires converting elements to and from byte strings. The Beam SDKs use objects called Coders to describe how the elements of a given PCollection may be encoded and decoded.

So anytime you create a `SCollection[T]`, Beam needs to know how to go from an instance of `T` to an array of bytes, and from that array of bytes to an intance of `T`.

The Beam SDK has a class called `Coder` that roughly looks like this:

```java
public abstract class Coder<T> implements Serializable {
  public abstract void encode(T value, OutputStream outStream);
  public abstract T decode(InputStream inStream);
}
```

Beam provides built-in Coders for various basic Java types (`Integer`, `Long`, `Double`, etc.). But anytime you create a new class, and that that class is used in a `SCollection`, a beam coder needs to be provided.

```scala
case class Foo(x: Int, s: String)

val sc: SCollection[Foo] = ??? // Beam will need an org.apache.beam.sdk.coders.Coder[Foo]
```

## Scio < `0.7.0`

In Scio `0.6.x` and below, Scio would delegate this serialization process to [Kryo](https://github.com/EsotericSoftware/kryo). Kryo's job is to automagically "generate" the serialization logic for any type. The benefit is you don't really have to care about serialization most of the time when writing pipelines with Scio. Using Beam, you would need to explicitly set the coder everytime you use a `PTtransform`.

While it saves a lot of work, it also has a few drawbacks:

- `Kryo` coders can be really inefficient. Especially if you forget to [register you classes using a custom `KryoRegistrar`](https://github.com/spotify/scio/wiki/FAQ#how-do-i-use-custom-kryo-serializers).
- The only way to be sure Kryo coders are correctly registered is to write tests and run them with a specific option: (see [kryoRegistrationRequired=true](https://github.com/spotify/scio/wiki/FAQ#what-kryo-tuning-options-are-there)).
- Kryo coders are very dynamic and it can be hard to know exactly which coder is used for a given class.
- Kryo coders do not always play well with Beam, and sometime can cause weird runtime exceptions. For example, Beam may sometimes throw an `IllegalMutationException` because of the default Kryo coder implementation.

## Scio >= `0.7.0`

In Scio `0.7.0` and above, the Scala compiler will try to find the correct instance of `Coder` at compile time.
In most cases, the compiler should be able to either directly find a proper `Coder` implementation, or derive one automatically. 

Please note that Scio wraps Beam coders in its own `Coder` definition: `com.spotify.scio.coders.Coder`

### Buit-in Coder instances

Here's an example REPL session that demonstrate it:

```scala
scala> import com.spotify.scio.coders._
import com.spotify.scio.coders._
scala> Coder[Int] // Try to find a Coder instance for Int
res0: com.spotify.scio.coders.Coder[Int] = <some implementation> // the compiler found a proper instance
```

Here the compiler just found a proper Coder for integers.

Scio also provides Coders for commons collections types:

```scala
scala> Coder[List[String]] // Try to find a Coder instance for List[String]
res1: com.spotify.scio.coders.Coder[List[String]] = <some other implementation>
```

### Automatically derived Coder instances

If you define a case class, the compiler can automatically derive a `Coder` for that class

```scala
scala> case class Demo(i: Int, s: String, xs: List[Double])
defined class Demo
scala> Coder[Demo]
res2: com.spotify.scio.coders.Coder[Demo] = <yet another instance>
```

sealed class hierarchy are also supported:


```scala
scala> :pas
// Entering paste mode (ctrl-D to finish)
sealed trait Top
final case class TA(anInt: Int, aString: String) extends Top
final case class TB(anDouble: Double) extends Top
// Exiting paste mode, now interpreting.

defined trait Top
defined class TA
defined class TB

scala> Coder[Top]
res3: com.spotify.scio.coders.Coder[Top] = <generated instance for Top>
```

### Coder fallbacks

Sometimes, no `Coder` instance can be found, and it's impossible to automatically derive one.
In that case, Scio will fallback to a Kryo coder for that specific type, and a warning message will be displayed __at compile time__. This message should help you fix the warning.

```scala
scala> Coder[java.util.Locale]
<console>:15:
 Warning: No implicit Coder found for type, using Kryo fallback:

   >> java.util.Locale


  Scio will use a fallback Kryo coder instead.

  If a type is not supported, consider implementing your own implicit Coder for this type.
  It is recommended to declare this Coder in your class companion object:

       object Locale {
         import com.spotify.scio.coders.Coder
         import org.apache.beam.sdk.coders.AtomicCoder

         implicit def coderLocale: Coder[Locale] =
           Coder.beam(new AtomicCoder[Locale] {
             def decode(in: InputStream): Locale = ???
             def encode(ts: Locale, out: OutputStream): Unit = ???
           })
       }

  If you do want to use a Kryo coder, be explicit about it:

       implicit def coderLocale: Coder[Locale] = Coder.kryo[Locale]

res4: com.spotify.scio.coders.Coder[java.util.Locale] = Fallback(java.util.Locale)
```

Here for example, the compiler could not find a proper instance of `Coder[Locale]`, and suggest you implement one yourself.

Note that this message is not limited to direct invocation of fallback. For example, if you declare a case class that uses `Locale` internally, the compiler will show the same warning:


```scala
scala> case class Demo2(i: Int, s: String, xs: List[java.util.Locale])

defined class Demo2

scala> Coder[Demo2]
<console>:17:
 Warning: No implicit Coder found for type, using Kryo fallback:

   >> java.util.Locale


  Scio will use a fallback Kryo coder instead.

  If a type is not supported, consider implementing your own implicit Coder for this type.
  It is recommended to declare this Coder in your class companion object:

       object Locale {
         import com.spotify.scio.coders.Coder
         import org.apache.beam.sdk.coders.AtomicCoder

         implicit def coderLocale: Coder[Locale] =
           Coder.beam(new AtomicCoder[Locale] {
             def decode(in: InputStream): Locale = ???
             def encode(ts: Locale, out: OutputStream): Unit = ???
           })
       }

  If you do want to use a Kryo coder, be explicit about it:

       implicit def coderLocale: Coder[Locale] = Coder.kryo[Locale]

res5: com.spotify.scio.coders.Coder[Demo2] = Transform(Record([Lscala.Tuple2;@60736dd9),<function1>)
```

Scio will still use a "proper" Coder for Int, String and List. Only the serialization of `Locale` instances is delegated to Kryo.

## Upgrating to `v0.7.0` or above: Migrating to static coder

Migrating to Scio `0.7.x` from an older version is likely to break a few things at compile time in your project. The following documentation will take you through a step by step migration guide. You'll see that the migration is actually fairly easy.

### Update dependencies to `build.sbt`

```
-> TODO: Link to nio migration
-> TODO: Check IDEA
```

### WartRemover compatibility.

Automatically derived coders are generated by a macro. Unfortunately, if you use [WartRemover](https://www.wartremover.org/) in your project, the macro will trigger warnings.
There's not much we can do in the macro to fix the issue right now, so you'll have to disable a few warts. Here are the warts you'll need to disable in your project:

```scala
- Any
- IsInstanceOf
- Throw
```

If you use `sbt-wartremover`, you can disable them in your build like this:

```scala
wartremoverErrors in (Compile, compile) := {
  val disableWarts = Set(
    Wart.Any,
    Wart.IsInstanceOf,
    Wart.Throw
  )
  Warts.unsafe.filterNot(disableWarts.contains)
},

wartremoverErrors in (Test, compile) := {
  val disableWarts = Set(
    Wart.Any,
    Wart.IsInstanceOf,
    Wart.Throw
  )
  Warts.unsafe.filterNot(disableWarts.contains)
}
```

### Fix xxxIO imports

If your tests where using `AvroIO` or other types of IO, you'll need to import them:

```scala
import com.spotify.scio.io._
```

You'll also need to remove the old imports.
Here's an example fix from a migrated pipeline:

```diff
--- a/<somepath>/SomeClassTest.scala
+++ b/<somepath>/SomeClassTest.scala
-import com.spotify.scio.testing.{AvroIO, PipelineSpec}
+import com.spotify.scio.testing.PipelineSpec
+import com.spotify.scio.io._
```

### Fix AvroIO type inference issues

If you use `AvroIO` you may see the compilation of your tests failing with an error looking like

```
[error] <path>/SomeTest.scala:42:20: diverging implicit expansion for type com.spotify.scio.coders.Coder[K]
[error] starting with macro method gen in trait LowPriorityCoderDerivation
[error]       .input(AvroIO(inputUri), inputs)
[error]
```

The problem is that line does not explicitly set the type of the IO:

```scala
.input(AvroIO(inputUri), inputs)
```

In Scio <= `0.6.x` this works, but in Scio `0.7.x`, you'll need to be explicit about the types. For example in that case:

```scala
.input(AvroIO[GenericRecord](inputUri), inputs)
```



### Add missing context bounds

If you've defined a generic function that uses a `SCollection`, this function is likely to need a `Coder[T]`. Scio will require you to provide an implicit `Coder[T]`. You can read about Scala implicit parameters [here](https://docs.scala-lang.org/tour/implicit-parameters.html)

Let's see a simple example. Let's say I created the following method `doSomething`:

```scala
def doSomething[T](coll: SCollection[T]): SCollection[T] = 
  coll.map { t =>
    // do smth that returns a T
  }
```

If I try to compile this method the compiler will return the following error:

```
Cannot find a Coder instance for type:

  >> T

  This can happen for a few reasons, but the most common case is that a data
  member somewhere within this type doesn't have a Coder instance in scope. Here are
  some debugging hints:
    - For Option types, ensure that a Coder instance is in scope for the non-Option version.
    - For List and Seq types, ensure that a Coder instance is in scope for a single element.
    - You can check that an instance exists for Coder in the REPL or in your code:
        scala> Coder[Foo]
    And find the missing instance and construct it as needed.

  coll.map { t =>
           ^ 
```

What this message says is that calling `.map { ... }` requires a `Coder[T]`.
You can fix this very easily by adding a new implicit parameter to your method:

```scala
import com.spotify.scio.coders.Coder

def doSomething[T](coll: SCollection[T])(implicit coder: Coder[T]): SCollection[T] = 
  coll.map { t =>
    // do smth that returns a T
  }
```

Alternatively, the same result can be achieved using Scala's context bound syntax:

```scala
import com.spotify.scio.coders.Coder

def doSomething[T: Coder](coll: SCollection[T]): SCollection[T] = 
  coll.map { t =>
    // do smth that returns a T
  }
```

### Fix compilation warnings by implementing your own coders.

Most of the time, the compiler will be able to find or derive an appropriate Coder automatically. Sometimes, it may not be able to find one automatically. This will typically happen for:

- Classes defined in Java
- Scala classes that are not case classes
- Classes with a private constructor

In those cases, Scio will fallback to using [Kryo](https://github.com/EsotericSoftware/kryo), but will display a message to inform you about it.

You can fix this warning in two ways:

- Implement a proper `Coder` for this type
- Make it explicit that the `Kryo` coder is in fact the one you want to use.

In both cases you want to define a Coder in your own code. The only difference is how you'll implement it. 

Let's say you are using a `SCollection[java.util.Locale]`:

```scala
def doSomething(coll: SCollection[String]): SCollection[java.util.Locale] = 
  coll.map { t =>
    // do smth that returns a Locale
  }
```

#### Using Kryo explicitly

If you want to explicitly use `Kryo` (which will probably be the case) you can do the following:

```scala
package myproject.coders

import java.util.Locale
import com.spotify.scio.coders.Coder

object Coders {
  implicit val coderLocale: Coder[Locale] = Coder.kryo[Locale]
}
```

Now all you have to do is make that available at call site:

```scala
import myproject.coders.Coders._

def doSomething(coll: SCollection[String]): SCollection[java.util.Locale] = 
  coll.map { t =>
    // do smth that returns a Locale
  }
```

#### Defining a custom `Coder`

If you want to implement custom coders, see Scio's source code for [examples](https://github.com/spotify/scio/blob/master/scio-coders/src/main/scala/com/spotify/scio/coders/ScalaCoders.scala).

**!!! If you implement custom Coder, you need to make sure they are  Serializable !!!**
