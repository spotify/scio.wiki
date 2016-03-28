Twitter's [Algebird](https://github.com/twitter/algebird) is abstract algebra for Scala - it's still mostly used to count words - but in an abstract way. Scio supports Algebird. To get started read:

 * [Algebird's wiki](https://github.com/twitter/algebird/wiki)
 * [Scio's tests](https://github.com/spotify/scio/blob/master/scio-examples/src/test/scala/com/spotify/scio/examples/extra/AlgebirdSpec.scala)

#### Algebird in REPL:

```
scio> import com.twitter.algebird._
scio> import com.twitter.algebird.CMSHasherImplicits._
scio> TopPctCMS.monoid[String](0.001, 1E-10, 1, 0.01)
scio> val words = sc.textFile("README.md").
     | flatMap(_.split("[^a-zA-Z0-9]+")).
     | filter(_.nonEmpty).
     | aggregate(m.zero)((v: TopCMS[String], s: String) => m.plus(v, m.create(s)), (v1: TopCMS[String], v2: TopCMS[String]) => m.plus(v1, v2)).
     | materialize
scio> val cms = words.waitForResult().value.next
scio> cms.frequency("scio").estimate
res5: Long = 23

scio> // let's validate:
scio> import sys.process._
scio> "grep -o scio README.md"  #| "wc -l"!
      23
```