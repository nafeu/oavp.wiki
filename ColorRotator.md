Storage class for rotating or randomizing through a set of colors.

#### Options

|Name|Type|Default|Setter|Description|
|-|-|-|-|-|
| duration | float | `1` | `duration(float seconds)` | Time (in seconds) it takes for `value` to move from `0` to `1` |
| easing | Easing | `Ani.LINEAR` | `easing(Easing easing)` | Easing function defined by object from the Ani library |

#### Action

On `add(color value)`, adds a new color entry into storage.

On `rotate()`, changes to next color and moves `values` from `0` to `1` for interpolation between old and new colors.

On `rotateIf(boolean trigger)`, changes to next color and moves `values` from `0` to `1` for interpolation between old and new colors if `trigger` is `true`.

On `randomize()`, changes to random color and moves `values` from `0` to `1` for interpolation between old and new colors.

On `randomizeIf(boolean trigger)`, changes to random color and moves `values` from `0` to `1` for interpolation between old and new colors if `trigger` is `true`.

#### setupSketch()

```java
entities.addColorRotator("example")
  .add(palette.flat.red)
  .add(palette.flat.green)
  .add(palette.flat.blue);
```

#### updateSketch()

```java
entities.getColorRotator("example").rotateIf(analysis.isBeatOnset());
```

#### drawSketch()

```java
color value = entities.getColorRotator("example").getColor();
// Draw something associated with the color 'value'
```

#### References
- [Analysis](https://github.com/nafeu/oavp/wiki/Analysis)
- [Palette](https://github.com/nafeu/oavp/wiki/Palette)
- [Ani Easing Cheatsheet](http://www.looksgood.de/libraries/Ani/Ani_Cheat_Sheet.pdf)

---

### More Examples:

#### Rotating Background Color

```java
void setupSketch() {
  entities.addRhythm("clock")
    .start();

  entities.addColorRotator("example")
    .duration(0.5)
    .easing(Ani.QUAD_IN_OUT)
    .add(palette.flat.red)
    .add(palette.flat.green)
    .add(palette.flat.blue);
}

void updateSketch() {
  entities.getColorRotator("example").rotateIf(entities.onRhythm("clock"));
}

void drawSketch() {
  background(entities.getColorRotator("example").getColor());
}
```