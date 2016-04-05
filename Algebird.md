Twitter's [Algebird](https://github.com/twitter/algebird) is abstract algebra for Scala - it's still mostly used to count words - but in an abstract way. Scio supports Algebird. To get started read:

 * [Algebird's wiki](https://github.com/twitter/algebird/wiki)
 * [Scio's tests](https://github.com/spotify/scio/blob/master/scio-examples/src/test/scala/com/spotify/scio/examples/extra/AlgebirdSpec.scala)

#### Algebird in REPL:

```
scio> import com.twitter.algebird._
scio> import com.twitter.algebird.CMSHasherImplicits._
scio> val words = sc.textFile("README.md").
     | flatMap(_.split("[^a-zA-Z0-9]+")).
     | filter(_.nonEmpty).
     | aggregate(CMS.aggregator[String](0.001, 1E-10, 1)).
     | materialize
scio> sc.close()
scio> val cms = words.waitForResult().value.next
scio> cms.frequency("scio").estimate
res2: Long = 19

scio> // let's validate:
scio> import sys.process._
scio> "grep -o scio README.md"  #| "wc -l"!
      19
```