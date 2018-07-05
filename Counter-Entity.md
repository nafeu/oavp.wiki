Simple counter object. Useful for visualizing steady beats, metronomes, clocks, etc.

#### Options

|Name|Type|Default|Setter|Description|
|-|-|-|-|-|
| duration | float | `1` | `duration(float seconds)` | Time (in seconds) it takes for `value` to reach next count |
| easing | Easing | `Ani.LINEAR` | `easing(Easing easing)` | Easing function defined by object from the Ani library |
| limit | int | `0` | `limit(int limit)` | Set limit to count to |

#### Action

On `increment()`, increments `count` by `1` and simultaneously increments `value` by `1.0` at given `duration` and `easing`.

On `incrementIf(boolean trigger)`, increments `count` by `1` and simultaneously increments `value` by `1.0` at given `duration` and `easing` if `trigger` is `true`.

#### setupSketch()

```java
entities.addCounter("example");
```

#### updateSketch()

```java
entities.getCounter("example").incrementIf(analysis.isBeatOnset());
```

#### drawSketch()

```java
float value = entities.getCounter("example").getValue();
int count = entities.getCounter("example").getCount();
// Do something with 'value' or `count`
```

#### References
- [Analysis](https://github.com/nafeu/oavp/wiki/Analysis)
- [Ani Easing Cheatsheet](http://www.looksgood.de/libraries/Ani/Ani_Cheat_Sheet.pdf)

---

### More Examples:

#### Rotating Clock Square

```java
void setupSketch() {
  entities.addRhythm("clock")
    .start();

  entities.addCounter("spinner")
    .duration(0.5)
    .easing(Ani.QUAD_IN_OUT);
}

void updateSketch() {
  entities.getCounter("spinner").incrementIf(entities.onRhythm("clock"));
}

void drawSketch() {
  palette.reset(palette.flat.black, palette.flat.white, 2);

  float rotationAngle = 22.5;

  visualizers
    .create()
    .center().middle()
    .rotateClockwise(entities.getCounter("spinner").getValue() * rotationAngle)
    .draw.basicSquare(oavp.width(0.5))
    .done()
    .create()
    .center().middle()
    .rotateClockwise(entities.getCounter("spinner").getCount() * rotationAngle)
    .draw.basicSquare(oavp.width(0.5))
    .done();
}
```