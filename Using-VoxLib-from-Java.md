# Using VoxLib from Java

VoxLib is written in Kotlin, but Java mods can use every core API. Kotlin compiles to normal JVM classes; the differences are in how extension functions, operators, and the DSL surface to Java.

## How Kotlin extensions become static methods

VoxLib defines its API as extension functions inside `object` singletons. From Java these are static methods on the object's class, with the receiver as the first parameter:

| Kotlin | Java |
|---|---|
| `shape.rotateLeft()` | `VoxelRotation.rotateLeft(shape)` |
| `shape.rotateRight()` | `VoxelRotation.rotateRight(shape)` |
| `shape.flip()` / `flipHorizontal()` | `VoxelRotation.flip(shape)` / `VoxelRotation.flipHorizontal(shape)` |
| `shape.flipVertical()` | `VoxelRotation.flipVertical(shape)` |
| `shape.flipZ()` | `VoxelRotation.flipZ(shape)` |
| `shape.rotate(t)` | `VoxelRotation.rotate(shape, t)` |
| `a + b` | `VoxelAssembly.plus(a, b)` |
| `shape.simplifyForOutline(8)` | `VoxelAssembly.simplifyForOutline(shape, 8)` |
| `shape.toBoundingBoxShape()` | `VoxelAssembly.toBoundingBoxShape(shape)` |
| `shape appendShapes { ... }` | not available (see DSL below) |

## Creating and combining shapes

```java
import com.github.mystery2099.voxlib.combination.VoxelAssembly;
import static com.github.mystery2099.voxlib.combination.VoxelAssembly.union;
import net.minecraft.world.phys.shapes.VoxelShape;

VoxelShape base = VoxelAssembly.createCuboidShape(0, 0, 0, 16, 1, 16);
VoxelShape post = VoxelAssembly.createCuboidShape(7, 1, 7, 9, 15, 9);
VoxelShape top  = VoxelAssembly.createCuboidShape(6, 15, 6, 10, 16, 10);

// Operator overload as a plain static method
VoxelShape table = VoxelAssembly.plus(VoxelAssembly.plus(base, post), top);

// Multi-shape union
VoxelShape combined = union(base, post, top);

// Any BooleanOp
VoxelShape overlap = VoxelAssembly.combine(BooleanOp.AND, shapeA, shapeB);
```

`createCuboidShape` takes `Number` parameters, so `int` and `double` literals autobox without extra code.

## CommonShapes

```java
import com.github.mystery2099.voxlib.shapes.CommonShapes;
import net.minecraft.core.Direction;

VoxelShape slab   = CommonShapes.createSlab(8);
VoxelShape pillar = CommonShapes.createPillar(6);
VoxelShape table  = CommonShapes.createTable();
VoxelShape chair  = CommonShapes.createChair();
VoxelShape stairs = CommonShapes.createStairs(Direction.NORTH);
VoxelShape fence  = CommonShapes.createFenceConnections(true, true, false, false);
```

Pass booleans positionally for `createFenceConnections`: `north, east, south, west`.

## The conditional assembly DSL

The `appendShapes { ... }` builder uses a Kotlin receiver lambda, which Java cannot express cleanly, and `VoxelShapeModifier`'s constructor is internal by design. From Java, write the conditionals yourself:

```java
VoxelShape seat = VoxelAssembly.createCuboidShape(2, 8, 2, 14, 10, 14);
VoxelShape legs = VoxelAssembly.createCuboidShape(3, 0, 3, 13, 8, 13);

VoxelShape chair = hasBackrest
    ? union(seat, legs, VoxelAssembly.createCuboidShape(3, 10, 12, 13, 16, 14))
    : union(seat, legs);
```

`union` with two to many shapes covers everything the DSL does, just without the infix syntax.

## Constants and defaults

```java
import com.github.mystery2099.voxlib.VoxLib;
import com.github.mystery2099.voxlib.optimization.ShapeCache;

String version = VoxLib.VERSION;   // e.g. "1.7.0+1.21.1"
ShapeCache.clearCache();          // rarely needed; see the caching page
```

Kotlin `object` constants surface as static fields, so `VoxLib.VERSION` reads the same in both languages.

## Nullability

VoxLib's public API does not accept or return nullable types, so no `@NotNull` annotations or null checks are needed on the Java side.

## What Java cannot do

- Operator overloading: call `plus` and friends explicitly.
- The `appendShapes` DSL and the `case` infix condition: use `union` with your own conditionals.
- Kotlin named arguments: use positional arguments and read the KDoc for parameter order.
