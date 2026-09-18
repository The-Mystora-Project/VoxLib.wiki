# Caching and performance

VoxLib is a convenience library first. Its creation and combination APIs use Minecraft's built-in `VoxelShape` operations underneath, so using VoxLib does not make shape handling faster than vanilla by default. The library's cache helps in one specific situation: the same operation repeated with the same shape instances.

## The shape cache

Union and transformation results go through a Caffeine-backed cache with these bounds:

- At most 500 entries.
- Entries expire 10 minutes after last access.
- Keys use object identity (`===`), not shape content. Two shapes with identical geometry but different instances are different keys.

## Two-touch admission for unions

Binary unions (the `+` operator) use a two-touch policy:

1. The first union of a pair runs through vanilla directly, with no cache key allocated. The cost matches uncached vanilla work.
2. If the same pair of instances is unioned again, the result is admitted to the cache and later calls return it from there.

A small per-thread ring of the four most recent operand pairs makes short interleaved sequences (union a, union b, union a) hit without waiting for an exact back-to-back repeat.

This design means newly created shape instances should not be expected to hit the cache. `foo() + bar()`, where `foo` and `bar` construct fresh shapes, pays construction plus a fresh union every call.

## Transformations

`rotateLeft`, `rotateRight`, `flipHorizontal`, `flipVertical`, `flipZ`, and `rotate` keep a per-thread last-transformation record. The first call on a shape allocates a key immediately, so repeated "rotate this same shape" calls hit the fast path without a second distinct call pattern being needed. Repeated hits are effectively allocation-free.

## clearCache

`ShapeCache.clearCache()` drops all cached entries immediately. It also clears the calling thread's fast-path state and retires state on other threads through a generation counter when they next use it.

```kotlin
import com.github.mystery2099.voxlib.optimization.ShapeCache

ShapeCache.clearCache()
```

From Java, call `ShapeCache.INSTANCE.clearCache()`.

You normally never call this. It exists for tests and tools that need deterministic memory behavior.

## Multi-shape unions

`VoxelAssembly.union` with more than two shapes uses balanced, divide-and-conquer combination instead of folding left to right. For a fresh 32-shape union this measured about 5x faster than the vanilla-equivalent left fold in the project's benchmarks, because balanced combination produces cheaper intermediate shapes. Unions of up to 16 shapes also get a cache entry for the whole sequence.

## CommonShapes memoization

`CommonShapes` factories use fixed per-family slot arrays covering every valid parameter combination (321 slots across all families). Results are created lazily and retained for the class loader's lifetime. Repeated factory calls skip construction, validation, and lookup entirely.

## Best practices

1. For fixed block shapes, build once and store in a companion object or static field. This beats every cache because no per-query work happens at all.
2. Reuse shape instances across calls if you want cache hits. Instance identity is the key.
3. Store simplified results from [[Simplifying shapes]] as constants too; simplification is not cached.
4. Do not rely on the cache as a design crutch for hot paths. It is a bounded convenience, not a guarantee: other operations can evict entries, and the 10-minute expiry applies.

## Measured numbers

The project ships a JMH suite with acceptance gates, documented with methodology and scoped results in [docs/PERFORMANCE.md](https://github.com/Mystery2099/VoxLib/blob/main/docs/PERFORMANCE.md). Representative historical results from that suite:

| Workload | Result |
|---|---:|
| Repeated 8-box binary union | ~72x faster than recomputation |
| Repeated 32-box right rotation | ~1,809x faster than uncached |
| Repeated default table factory | 2.11 ns (memoization hit) |
| Fresh primitive cuboid | within 3% of vanilla-equivalent code |
| Fresh 8-box binary union | within the 10% cold-path gate |

First calls stay close to vanilla by design. The wins are on repetition. Measure with your own shapes and call patterns before choosing APIs for performance-sensitive paths; the committed benchmarks exist precisely because general speed claims do not hold.
