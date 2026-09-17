# Rotating and flipping shapes

VoxLib provides six transformations on `VoxelShape`. All of them return new shapes and cache results, and none mutate the input.

## The transformations

| Function | Effect |
|---|---|
| `rotateLeft()` | 90 degrees counterclockwise around the Y axis |
| `rotateRight()` | 90 degrees clockwise around the Y axis |
| `flipHorizontal()` | 180 degrees around the Y axis |
| `flipVertical()` | 180 degrees around the X axis, top and bottom swap |
| `flipZ()` | 180 degrees around the Z axis, north and south faces swap |
| `rotate(transformation)` | Applies any `VoxelShapeTransformation` from the table above |

`flip()` exists as an alias for `flipHorizontal()`. It was the original name in 1.1.0 and remains available for compatibility; `flipHorizontal` is the clearer name since 180 degrees around Y is a horizontal turn, not a mirror. `rotate` uses `@JvmName("rotateWithTransformation")` on the JVM to avoid clashing with Java-side name mangling.

```kotlin
import com.github.mystery2099.voxlib.rotation.VoxelRotation.rotateLeft
import com.github.mystery2099.voxlib.rotation.VoxelRotation.rotateRight
import com.github.mystery2099.voxlib.rotation.VoxelRotation.flipHorizontal
import com.github.mystery2099.voxlib.rotation.VoxelRotation.flipVertical
import com.github.mystery2099.voxlib.rotation.VoxelRotation.flipZ
import com.github.mystery2099.voxlib.rotation.VoxelShapeTransformation

val eastFacing  = northFacing.rotateRight()
val southFacing = northFacing.flipHorizontal()
val westFacing  = northFacing.rotateLeft()
val upsideDown  = northFacing.flipVertical()
val mirrored    = northFacing.flipZ()
```

## Mapping rotations to Direction

A common pattern is one master shape for a north-facing block, with all other facings derived from it. Using a shape whose "front" points north (negative Z):

| Target facing | Derivation |
|---|---|
| `NORTH` | original shape |
| `EAST` | `rotateRight()` |
| `SOUTH` | `flipHorizontal()` |
| `WEST` | `rotateLeft()` |

```kotlin
fun shapeForDirection(base: VoxelShape, facing: Direction): VoxelShape = when (facing) {
    Direction.NORTH -> base
    Direction.EAST  -> base.rotateRight()
    Direction.SOUTH -> base.flipHorizontal()
    Direction.WEST  -> base.rotateLeft()
    else -> base
}
```

Check the direction convention you want: `rotateRight` turns the shape 90 degrees clockwise when viewed from above, so a north-pointing front ends up pointing east. If your shape's front faces a different axis, adjust the table to match. The [Debug tools](Debug-tools) overlays are the fastest way to confirm which way a rotation lands.

`flipVertical` and `flipZ` are useful for top/bottom and front/back variants, such as a shelf pointing the other way or a slab flipped upside down.

## Special cases

- An empty shape stays empty.
- `Shapes.block()` (the full cube) returns itself unchanged for every transformation.

Both checks skip the cache entirely.

## Caching

Transformations use a one-entry-per-thread fast path plus the shared bounded cache, so repeating the same transformation on the same shape instance is cheap after the first call. Newly created shape instances should not be expected to hit the cache; see [[Caching and performance]] for the details and limits.

## Java usage

Extension functions inside `VoxelRotation` compile to static methods with the receiver as the first parameter:

```java
import com.github.mystery2099.voxlib.rotation.VoxelRotation;
import com.github.mystery2099.voxlib.rotation.VoxelShapeTransformation;

VoxelShape eastFacing  = VoxelRotation.rotateRight(northFacing);
VoxelShape southFacing = VoxelRotation.flipHorizontal(northFacing);
VoxelShape transformed = VoxelRotation.rotate(northFacing, VoxelShapeTransformation.ROTATE_LEFT);
```
