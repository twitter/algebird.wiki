HyperLogLog is an approximate data structure that approximately counts the number of distinct elements in a multiset. (See https://en.wikipedia.org/wiki/HyperLogLog)

In Algebird, the HLL abstract class can be used as an approximate multiset that can contain any type that can be hashed. (HLL does not take type parameters, so technically it can be used to contain objects of different types, as long as they can all be hashed.)

HLLs cannot be instantiated directly. Instead, you must create them using one of the following strategies:

## HyperLogLogMonoid
The `HyperLogLogMonoid` class is the simplest way to create HLLs. `HyperLogLogMonoid` is quite barebones, so, in most situations, it makes sense to use one of the other strategies mentioned below.

### Create a HyperLogLogMonoid
The HyperLogLogMonoid constructor takes an Int `bits`, which represents the number of bits of the hash function that the HLL uses. The more bits you use, the more space the HLLs will take up, and the more precise your estimates will be. For a better understanding of the space-to-accuracy trade-off, see [this table](https://github.com/twitter/algebird/blob/develop/algebird-core/src/main/scala/com/twitter/algebird/HyperLogLog.scala#L197) or use one of the other strategies mentioned below, which allow you to specify the desired error.

```scala
import com.twitter.scalding.HyperLogLogMonoid
val hllMonoid = new HyperLogLogMonoid(bits = 4)
```

### Create HLLs from your data
HyperLogLogMonoid has a `create` method which takes a hashed element (as a `Array[Byte]`) and returns an `HLL` which represents a set containing the given element.

We can create an HLL containing a list of elements by creating HLLs for each element using the `create` method, and combining the elements using the HyperLogLogMonoid's `sum` method.

```scala
import com.twitter.scalding.HyperLogLog.int2Bytes
val data = List(1, 1, 2, 2, 3, 3, 4, 4, 5, 5)

val hlls = data.map { hllMonoid.create(_) }
val combinedHLL = hllMonoid.sum(seqHll)
```

Note that we were able to call `hllMonoid.create` on an `Int` because we imported the implicit conversion `int2Bytes` that converts an `Int` into a `Array[Byte]`.

### Approximating set cardinality using an HLL

We can use the `sizeOf` to estimate the approximate number of distinct elements in the multiset.
```scala
val approxSizeOf: Approximate[Long] = hllMonoid.sizeOf(combinedHLL)
`