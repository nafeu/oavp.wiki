Storage class for rotating or randomizing through a set of values.

#### Options

|Name|Type|Default|Setter|Description|
|-|-|-|-|-|
| duration | float | `1` | `duration(float seconds)` | Time (in seconds) it takes for `value` to rotate to new target |
| easing | Easing | `Ani.LINEAR` | `easing(Easing easing)` | Easing function defined by object from the Ani library |

#### Action

On `add(float x)`, `add(float x, float y)` and `add(float x, float y, float z)`, adds a new entry into storage.

On `addCombinations(float start, float end, int granularity)`, generates cartesian product into storage of the set of values starting at `start` and ending at `end` where `granularity` defines how many values are spread between them. (i.e. `addCombinations(0, 3, 2)` creates `{(0, 0), (0, 3), (3, 0), (3, 3)})`

On `rotate()`, rotates `x`, `y`, and `z` values to next in storage.

On `rotateIf(boolean trigger)`, rotates `x`, `y`, and `z` values to next in storage if `trigger` is true.

On `randomize()`, randomizes `x`, `y`, and `z` to some values in storage.

On `randomizeIf(boolean trigger)`, randomizes `x`, `y`, and `z` to some values in storage if `trigger` is true.

#### setupSketch()

```java
entities.addRotator("example")
  .add(0, 0)
  .add(0, 1)
  .add(1, 1)
  .add(1, 0);
```

#### updateSketch()

```java
entities.getRotator("example").rotateIf(analysis.isBeatOnset());
```

#### drawSketch()

```java
float x = entities.getRotator("example").getX();
float y = entities.getRotator("example").getY();
// Draw something associated with the x and y values
```

#### References
- [Analysis](https://github.com/nafeu/oavp/wiki/Analysis)
- [Ani Easing Cheatsheet](http://www.looksgood.de/libraries/Ani/Ani_Cheat_Sheet.pdf)

---

### More Examples:

#### Sliding Square Rotation

```java
void setupSketch() {
  entities.addRhythm("clock")
    .start();

  entities.addRotator("movement")
    .duration(0.5)
    .easing(Ani.QUAD_IN_OUT)
    .add(0, 0)
    .add(0, 1)
    .add(1, 1)
    .add(1, 0);
}

void updateSketch() {
  entities.getRotator("movement").rotateIf(entities.onRhythm("clock"));
}

void drawSketch() {
  palette.reset(palette.flat.black, palette.flat.white, 2);

  visualizers
    .create()
    .center().middle()
    .moveLeft(oavp.width(0.25))
    .moveUp(oavp.width(0.25))
    .moveRight(entities.getRotator("movement").getX() * oavp.width(0.5))
    .moveDown(entities.getRotator("movement").getY() * oavp.width(0.5))
    .draw.basicSquare(oavp.width(0.25))
    .done();
}
```