Reference object for a `value` oscillating between `0.0` and `1.0` at a specified `duration` and `easing`.

#### Options

|Name|Type|Default|Setter|Description|
|-|-|-|-|-|
| duration | float | `1` | `duration(float seconds)` | Time (in seconds) it takes for `value` to move between `0` and `1` |
| easing | Easing | `Ani.LINEAR` | `easing(Easing easing)` | Easing function defined by object from the Ani library |

#### Action

On `start()`, initiates the oscillation of `value` between `0` and `1`.

#### setupSketch()

```java
entities.addOscillator("example")
  .start();
```

#### updateSketch()

```java
```

#### drawSketch()

```java
float value = entities.getOscillator("example").getValue();
// Draw something with the oscillating 'value'
```

#### References
- [Ani Easing Cheatsheet](http://www.looksgood.de/libraries/Ani/Ani_Cheat_Sheet.pdf)

---

### More Examples:

#### Oscillating Square Movement

```java
void setupSketch() {
  entities.addOscillator("example")
    .duration(2)
    .easing(Ani.QUAD_IN_OUT)
    .start();
}

void updateSketch() {

}

void drawSketch() {
  palette.reset(palette.flat.black, palette.flat.white, 2);

  visualizers
    .create()
    .left().middle()
    .moveRight(oavp.width(0.25))
    .moveRight(oavp.width(0.5) * entities.getOscillator("example").getValue())
    .draw.basicSquare(oavp.width(0.25))
    .done();
}
```