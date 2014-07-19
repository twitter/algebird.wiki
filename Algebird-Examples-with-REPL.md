# Overview

The goal of this page is to show you how easy it is to experiment with Algebird data structures with a REPL. Most of the examples are taken from Algebird tests which, incidentally, is a great way to learn how to use Algebird until the documentation is fleshed out.

# Preliminaries
[tw-mbp13-pwagle algebird (develop)]$ ./sbt "project algebird-core" console

import com.twitter.algebird._

# Hyperloglog
```scala
import HyperLogLog._
val hll = new HyperLogLogMonoid(4)
val data = List(1, 1, 2, 2, 3, 3, 4, 4, 5, 5)
val seqHll = data.map { hll(_) }
val sumHll = hll.sum(seqHll)
val approxSizeOf = hll.sizeOf(sumHll)
val actualSize = data.toSet.size
val estimate = approxSizeOf.estimate

scala> val hll = new HyperLogLogMonoid(4)
hll: com.twitter.algebird.HyperLogLogMonoid = com.twitter.algebird.HyperLogLogMonoid@3ac80fd9

scala> val data = List(1, 1, 2, 2, 3, 3, 4, 4, 5, 5)
data: List[Int] = List(1, 1, 2, 2, 3, 3, 4, 4, 5, 5)

scala> val seqHll = data.map { hll(_) }
seqHll: List[com.twitter.algebird.HLL] = List(SparseHLL(4,Map(2 -> Max(1))), SparseHLL(4,Map(2 -> Max(1))), SparseHLL(4,Map(2 -> Max(2))), SparseHLL(4,Map(2 -> Max(2))), SparseHLL(4,Map(13 -> Max(1))), SparseHLL(4,Map(13 -> Max(1))), SparseHLL(4,Map(4 -> Max(1))), SparseHLL(4,Map(4 -> Max(1))), SparseHLL(4,Map(12 -> Max(1))), SparseHLL(4,Map(12 -> Max(1))))

scala> val sumHll = hll.sum(seqHll)
sumHll: com.twitter.algebird.HLL = DenseHLL(4,Vector(0, 0, 2, 0, 1, 0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 0))

scala> val approxSizeOf = hll.sizeOf(sumHll)
approxSizeOf: com.twitter.algebird.Approximate[Long] = Approximate(1,4,9,0.9972)

scala> val actualSize = data.toSet.size
actualSize: Int = 5

scala> val estimate = approxSizeOf.estimate
estimate: Long = 4
```

# Bloom Filter
```scala
import com.twitter.algebird._
val NUM_HASHES = 6
val WIDTH = 32
val SEED = 1
val bfMonoid = new BloomFilterMonoid(NUM_HASHES, WIDTH, SEED)
val bf = bfMonoid.create("1", "2", "3", "4", "100")
val approxBool = bf.contains("1")
val res = approxBool.isTrue

scala> val bfMonoid = new BloomFilterMonoid(NUM_HASHES, WIDTH, SEED)
bfMonoid: com.twitter.algebird.BloomFilterMonoid = BloomFilterMonoid(6,32,1)

scala> val bf = bfMonoid.create("1", "2", "3", "4", "100")
bf: com.twitter.algebird.BF =
BFSparse(<function1>, EWAHCompressedBitmap, size in bits = 32 size in words = 2
0 0x00
1 dirties
,32)

scala> val approxBool = bf.contains("1")
approxBool: com.twitter.algebird.ApproximateBoolean = ApproximateBoolean(true,0.9290349745708529)

scala> val res = approxBool.isTrue
res: Boolean = true
```

# Count Min Sketch
```scala
import com.twitter.algebird._
val DELTA = 1E-10
val EPS = 0.001
val SEED = 1
val CMS_MONOID = new CountMinSketchMonoid(EPS, DELTA, SEED)
val data = List(1L, 1L, 3L, 4L, 5L)
val cms = CMS_MONOID.create(data)
cms.totalCount
cms.frequency(1L).estimate
cms.frequency(2L).estimate
cms.frequency(3L).estimate
val data = List("1", "2", "3", "4", "5")
val cms = CMS_MONOID.create(data)

scala> val DELTA = 1E-10
scala> val EPS = 0.001
scala> val SEED = 1

scala> val CMS_MONOID = new CountMinSketchMonoid(EPS, DELTA, SEED)
CMS_MONOID: com.twitter.algebird.CountMinSketchMonoid = com.twitter.algebird.CountMinSketchMonoid@2972781c

scala> val data = List(1L, 1L, 3L, 4L, 5L)
data: List[Long] = List(1, 1, 3, 4, 5)

scala> val cms = CMS_MONOID.create(data)
cms: com.twitter.algebird.CMS = CMSInstance(CMSCountsTable(Vector(Vector(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0...

scala> cms.totalCount
res5: Long = 5

scala> cms.frequency(1L).estimate
res6: Long = 2

scala> cms.frequency(2L).estimate
res7: Long = 0

scala> cms.frequency(3L).estimate
res8: Long = 1


scala> val data = List("1", "2", "3", "4", "5")
data: List[java.lang.String] = List(1, 2, 3, 4, 5)

scala>

scala> val cms = CMS_MONOID.create(data)
<console>:18: error: overloaded method value create with alternatives:
  (data: Seq[Long])com.twitter.algebird.CMS <and>
  (item: Long)com.twitter.algebird.CMS
 cannot be applied to (List[java.lang.String])
       val cms = CMS_MONOID.create(data)
                            ^
```
# Decayed Value (aka. moving average)
```scala
import com.twitter.algebird.Monoid
import com.twitter.algebird.DecayedValue

val data = {
  val rnd = new scala.util.Random
  (1 to 100).map { _ => rnd.nextInt(1000).toDouble }.toSeq
}

val HalfLife = 10.0
val normalization = HalfLife / math.log(2)

implicit val monoid = DecayedValue.monoidWithEpsilon(1e-3)

data.zipWithIndex.scanLeft(Monoid.zero[DecayedValue]) { (previous, data) =>
  val (value, time) = data
  val decayed = Monoid.plus(previous, DecayedValue.build(value, time, HalfLife))
  println("At %d: decayed=%f".format(time, (decayed.value / normalization)))
  decayed
}
```

# Sketch Map
```scala
import com.twitter.algebird._
val DELTA = 1E-8
val EPS = 0.001
val SEED = 1
val HEAVY_HITTERS_COUNT = 10

implicit def string2Bytes(i : String) = i.toCharArray.map(_.toByte)


val PARAMS = SketchMapParams[String](SEED, EPS, DELTA, HEAVY_HITTERS_COUNT)
val MONOID = SketchMap.monoid[String, Long](PARAMS)
val data = List( ("1", 1L), ("3", 2L), ("4", 1L), ("5", 1L) )
val sm = MONOID.create(data) 
sm.totalValue
MONOID.frequency(sm, "1")
MONOID.frequency(sm, "2")
MONOID.frequency(sm, "3") 


scala> import com.twitter.algebird._
scala> val DELTA = 1E-8
scala> val EPS = 0.001
scala> val SEED = 1
scala> val HEAVY_HITTERS_COUNT = 10

scala> implicit def string2Bytes(i : String) = i.toCharArray.map(_.toByte)
string2Bytes: (i: String)Array[Byte]

scala> val PARAMS = SketchMapParams[String](SEED, EPS, DELTA, HEAVY_HITTERS_COUNT)
PARAMS: com.twitter.algebird.SketchMapParams[String] = SketchMapParams(1,0.0010,1.0E-8,10)

scala> val MONOID = SketchMap.monoid[String, Long](PARAMS)
MONOID: com.twitter.algebird.SketchMapMonoid[String,Long] = com.twitter.algebird.SketchMapMonoid@72ab3e61

scala> val data = List( ("1", 1L), ("3", 2L), ("4", 1L), ("5", 1L) )
data: List[(java.lang.String, Long)] = List((1,1), (3,2), (4,1), (5,1))

scala> val sm = MONOID.create(data)
sm: com.twitter.algebird.SketchMap[String,Long] = SketchMap(AdaptiveMatrix(DenseVector(SparseVector(0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0...

scala> sm.totalValue
res18: Long = 5

scala> MONOID.frequency(sm, "1")
res19: Long = 1

scala> MONOID.frequency(sm, "2")
res20: Long = 0

scala> MONOID.frequency(sm, "3")
res21: Long = 2
```

# Max

```scala

scala> import com.twitter.algebird.Operators._
import com.twitter.algebird.Operators._

scala> Max(10) + Max(30) + Max(20)
res22: com.twitter.algebird.Max[Int] = Max(30)

scala> case class TwitterUser(val name: String, val numFollowers: Int) extends Ordered[TwitterUser] {
         def compare(that: TwitterUser): Int = {
           val c = this.numFollowers - that.numFollowers
           if (c == 0) this.name.compareTo(that.name) else c
           }
       }
res23: defined class TwitterUser

scala> // Let's have a popularity contest on Twitter.  The user with the most followers wins!

scala> val barackobama = TwitterUser("BarackObama", 40267391)
res24: barackobama: TwitterUser = TwitterUser(BarackObama,40267391)

scala> val katyperry = TwitterUser("katyperry", 48013573)
res25: katyperry: TwitterUser = TwitterUser(katyperry,48013573)

scala> val ladygaga = TwitterUser("ladygaga", 40756470)
res26: ladygaga: TwitterUser = TwitterUser(ladygaga,40756470)

scala> val miguno = TwitterUser("miguno", 731) // I participate, too.  Olympic spirit!
res27: miguno: TwitterUser = TwitterUser(miguno,731)

scala> val taylorswift = TwitterUser("taylorswift13", 37125055)
res28: taylorswift: TwitterUser = TwitterUser(taylorswift13,37125055)

scala> val winner: Max[TwitterUser] = Max(barackobama) + Max(katyperry) + Max(ladygaga) + Max(miguno) + Max(taylorswift)
res29: winner: com.twitter.algebird.Max[TwitterUser] = Max(TwitterUser(katyperry,48013573))
```

# Min
```scala
scala> import com.twitter.algebird.Operators._
import com.twitter.algebird.Operators._

scala> Min(10) + Min(20) + Min(30)
res5: com.twitter.algebird.Min[Int] = Min(10)
```

# General

```scala
scala> import com.twitter.algebird.Operators._
import com.twitter.algebird.Operators._

scala> Map(1 -> 3, 2 -> 5, 3 -> 7, 5 -> 1) + Map(1 -> 1, 2 -> 1)
res0: scala.collection.immutable.Map[Int,Int] = Map(1 -> 4, 2 -> 6, 3 -> 7, 5 -> 1)

scala> Set(1,2,3) + Set(3,4,5)
res1: scala.collection.immutable.Set[Int] = Set(5, 1, 2, 3, 4)

scala> List(1,2,3) + List(3,4,5)
res2: List[Int] = List(1, 2, 3, 3, 4, 5)

scala> Map(1 -> 3, 2 -> 4, 3 -> 1) * Map(2 -> 2)
res3: scala.collection.immutable.Map[Int,Int] = Map(2 -> 8)

scala> Map(1 -> Set(2,3), 2 -> Set(1)) + Map(2 -> Set(2,3))
res4: scala.collection.immutable.Map[Int,scala.collection.immutable.Set[Int]] = Map(1 -> Set(2, 3), 2 -> Set(1, 2, 3))
```